---
title: "Windows 终于能跑 macOS 应用了"
date: 2026-12-10 05:01:31
tags: [GitHub, 技术分享]
---

## 一句话说清 WSM 是什么

WSM（Windows Subsystem for macOS）是一个开源项目，做的事情很直接：让你在 Windows 桌面上运行 macOS 应用，而且每个 Mac 应用会以自己的独立窗口出现，和 Windows 原生应用并排摆着，任务栏、开始菜单、桌面快捷方式全部打通。

它的设计灵感来自 WSL（Windows Subsystem for Linux），但目标是 macOS 生态。你不需要买一台 Mac，也不需要装虚拟机再远程桌面，WSM 在后台维护一个 macOS 运行时，把 Mac 应用的窗口"投射"到你的 Windows 桌面上。目前支持 Windows x64 和 Windows on ARM64，运行时基于 macOS Tahoe。

## 用起来像什么体验

装好 WSM 之后，打开 Mac 的 .dmg 安装文件，或者通过 WSM 自带的 App Library 添加应用，Mac 应用就会像普通 Windows 程序一样出现在任务栏和开始菜单里。

几个很实用的细节：

- **独立窗口、可自由缩放**：每个 Mac 应用有自己的窗口，边缘可以拖拽调整大小，全屏用 F11 或 Alt+Enter，Esc 退出。应用的 File、Edit、View 菜单在鼠标悬停时弹出，操作逻辑和 Mac 上完全一致。
- **共享剪贴板**：Mac 应用里复制的内容，直接在 Windows 的记事本里粘贴，反之亦然。
- **Windows 驱动器访问**：Mac 应用可以直接读写 C 盘、D 盘里的文件，不用来回拖文件。
- **空闲自动暂停**：后台运行时检测到没人在用就自动挂起，释放资源；重新打开应用时再唤醒。

目前社区里已经有 Xcode、iOS Simulator、Safari、GarageBand、Logic Pro 等应用跑起来的截图和视频，开发 iOS 应用的用户尤其兴奋——不用再为了 Xcode 单独维护一台 Mac 了。

## 技术亮点：不只是套个虚拟机

WSM 的核心是用 C++ 实现的，它管理一个虚拟化的 macOS 运行时，而不是简单地给你一个远程桌面链接。应用画面以约 60 fps 的帧率流式传输到 Windows 桌面，输入到画面的响应延迟在开发测试中约 30 ms，日常操作基本感觉不到"隔了一层"。

v0.2.6 版本还加入了 AMD 显卡和 Windows-on-ARM 的支持路径，iOS Simulator 也从实验性功能升级为正式支持。对于想跑 iOS 模拟器的开发者，官方建议 PC 至少

---

![关注公众号](/images/footer.png)

