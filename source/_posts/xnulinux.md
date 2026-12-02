---
title: "arm64 Linux跑macOS桌面，我用 xn..."
date: 2026-12-03 05:01:53
tags: [GitHub, 技术分享]
---

## 痛点

最近在测一款 macOS App 的边缘情况，服务端同学扔给我一台 NVIDIA DGX Spark——Ubuntu 24.04 LTS aarch64，4核CPU、8 GiB RAM。我的诉求是在这台 ARM 机上**直接在宿主机 OS 里跑起 macOS 桌面环境**，开 Safari、挂 Finder，顺便连 SSH 上去看进程状态。

传统的思路我熟：装 QEMU 或者 UTM，拉个 macOS 镜像，分配资源，跑起来。但问题是这台机器本身资源就紧，还要跑别的 daemon；更重要的是，hypervisor 那一层 CPU 和内存的拷贝 overhead 让性能掉得厉害，调试起来卡得不行。**3~5 分钟的虚拟机冷启动 + 反复的重启调试，每次改点代码都要重新来过，效率很低**。我想找一个更轻的路子。

## 之前我们是怎么做的

1. 准备一台 ARM64 Linux 主机，确认 KVM/hypervisor 可用。
2. 在宿主机上安装 UTM 或 QEMU，配好桥接网络。
3. 下载 macOS DMG / BaseSystem，创建 vdisk，挂载进虚拟机。
4. 给虚拟机分配至少 4 核 CPU 和 8 GiB 以上内存，开启 GPU 直通（如果有的话）。
5. 启动虚拟机，进入 macOS 安装流程，再手动开 Safari/Finder 跑测试。

整套下来光是"能跑起来"这一步就得折腾两三个小时，而且一旦宿主机重启、磁盘崩了、镜像版本不匹配，又要重来一遍。**这种笨拙感在持续迭代的时候特别磨人**。

## 为什么最后选了这个项目

其实我之前也考虑过另外两条路：

- **方案 A：继续用 UTM/QEMU，但换更小的配置**。优点是稳定，社区成熟；缺点是 hypervisor 那层永远在，4 核 8G 的机器分一半出去本身就捉襟见肘，而且 macOS 在内核层面还是被隔离开的，没法真正做到"和 Linux 进程共享同一组 CPU"。
- **方案 B：直接找一台 Intel Mac 当服务器**。这是最省事的，但成本极高——买 Mac mini / Mac Studio 不便宜，而且 ARM Mac 上的 Xcode 工具链有时候反而不如 x86 机顺手。

xnulinux 的 README 里说得很直白：**直接把 XNU 作为 loadable kernel module（.ko）插在 Ubuntu 内核里，通过 `fki.ko` 借宿主的 CPU、内存、文件、网络和 GPU**。也就是说，macOS 进程和 Linux 进程在同一块物理 CPU 上并行跑，没有 hypervisor 中间层。对于这种"只有一台 ARM 机、还想跑 macOS 桌面"的场景来说，这是一个非常干净的答案。

虽然我没有亲手把它跑通，但从 README 的描述来看，这恰好覆盖了我的痛点。

## 关键步骤

按 README 的描述，大致流程如下：

1. **准备 stock Ubuntu 内核环境**（不需要改内核）。README 明确写了"With a stock Ubuntu kernel, `insmod xnu.ko` boots…"，所以不需要自己编译定制内核，直接用发行版的就好。这是第一步，因为后续的 `.ko` 要和宿主的内核符号表对齐。

2. **加载 XNU 内核模块**：`insmod xnu.ko`。这一步是核心——把从 Apple 公开源码编译出来的 XNU 作为一个内核模块塞进正在跑的 Linux kernel 里。README 里贴出的架构图显示，XNU 通过 `linux64 host calls` 和宿主的 `fki.ko` 通信。

3. **准备 macOS system disk**（由 Apple 官方 installer 制作）。模块加载后，需要一个合法的 macOS 安装介质让 XNU 去 boot。README 提到从 macOS 27 的官方 installer 拿来的 system disk 可以直接驱动到桌面，包括 loginwindow、WindowServer、Dock、Finder、Safari 和 Chrome。

4. **配置 `fki.ko` 的硬件映射**。README 里的表格描述了设备通道：disk 是一个 Linux 侧的文件、display 是一个 framebuffer、keyboard/pointer 是输入设备、network 是一条 Linux 接口、GPU bridge 可选。这些配置决定了 XNU 拿到什么样的外设——这一步决定了你能不能看到桌面、能不能上网。

5. **启动并完成 loginwindow 流程**。按文档说法，启动后会直接进入桌面，不是命令行。左图显示的是一个 Terminal 里跑 `sw_vers`，右图是从那个 macOS 内部 SSH 回宿主 Ubuntu，证明"one system, two userspaces"是真的。

整个过程的核心就在于前两步：**不用改内核、一条命令加载 XNU**。后面都是围绕系统盘和硬件映射的细节调整。

## 跑完之后

按 README 的描述，跑通之后的效果大概是这样的：

- **一条 `insmod xnu.ko` 就能 boot 出完整 macOS 27 桌面**，从 loginwindow → WindowServer → Dock → Finder → Safari，全部在原生的 arm64 Linux 内核上跑。
- **macOS 进程和 Linux 进程可以并行占用同一组 CPU**，没有 hypervisor 转发开销。README 配图里写着"One system, two userspaces"，左边是 hosted macOS 里的 Terminal（跑 `sw_vers` 能看到 Darwin kernel 和 launchd），右边是从里面 SSH 回宿主 Ubuntu，两层 userspace 同时在线。
- **GPU bridge 打开时可以用 Safari 浏览网页**（Wikipedia 的 XNU 词条、kernel.org、GitHub 都能打开）。
- **stress 跑 30 分钟保持稳定**，截图里写着"The hosted desktop at the end of a 30-minute stress run, rendered on the CPU (no GPU bridge)"。
- **在裸机的 DGX Spark 上实测过**：Ubuntu 24.04.5 LTS aarch64，Linux `7.0.0-1025-nvidia`，分配 4 CPUs + 8 GiB RAM，跑的是 macOS Golden Gate 27.2。About This Mac 里能看到"Chip: Unknown、7.80 GB memory、macOS Golden Gate 27.2"，`sysctl machdep.cpu` 也给出了 ARM processor 的信息。

不过需要强调的是：**以上数字和现象全部来自 README 文档描述，我自己并没有完整复现这套流程**。真实机器的表现可能因硬件型号、固件版本、内核补丁而有差异，建议动手前先对着文档核对一下自己的环境。

## 适合谁 / 不适合谁

**适合：**
- 手边只有 ARM64 Linux 机器、又需要跑 macOS GUI 应用的开发者（比如 iOS/macOS app 的持续集成调试、UI 自动化脚本）。
- 想在不额外买 Mac 的情况下体验 macOS 桌面，且能接受一定折腾成本的技术人员。
- 对内核/系统编程有兴趣，想研究"如何让两个 userspace 共享同一套硬件"的人。

**不适合：**
- 想要开箱即用、完全不用折腾环境的用户。这个项目本质上是把 XNU 塞进 Linux 内核的实验性做法，稳定性、兼容性、长期维护都不如一台正经 Mac。
- 需要高性能 GPU 渲染的场景（README 自己也承认 30 分钟 stress run 是 CPU 渲染，没走 GPU 加速）。
- 对稳定性要求极高的生产环境。毕竟这是一个学术/极客性质的项目，不是面向商用的解决方案。

> 本文基于 AFK-surf/xnulinux 的 README 与公开信息整理，未做完整实测，关键步骤仅供参考。

---

![关注公众号](/images/footer.png)

