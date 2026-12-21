---
title: "稳定内核上生产复盘"
date: 2026-12-22 05:02:42
tags: [GitHub, 技术分享]
---

## 痛点：一个具体的麻烦

我们团队维护两百多台生产机，跑 6.1 LTS 内核。每个月 stable 树合入几十个补丁，我得挑出跟我们的硬件和配置相关的，backport 过去，重新编译，在测试机跑回归，再灰度推到生产。

最要命的是"挑"这一步。没有现成工具帮你判断哪个补丁该进你的树，全靠读 cover letter、翻 lore.kernel.org、跟硬件同事确认。一次完整的 backport + 构建 + 部署，顺利的话两天，不顺的话一星期。手动 `git cherry-pick` 经常因为 context 不对而 fail，然后你手动解冲突，再来一遍。

## 之前我们是怎么做的

1. 从 kernel.org 下 stable tarball，或者 `git fetch` 最新的 stable tag。
2. 把要 backport 的 commit 逐个 `git cherry-pick` 到维护分支，冲突了就看 diff 手动解。
3. 跑内部回归脚本（启动、网络、存储、热插拔），人工盯日志。
4. 打 deb/rpm 包，推三台灰度机，跑四十八小时。
5. 全量推剩余机器，分批重启，盯监控面板。

笨就笨在：第 1 步和第 2 步之间没有规范，每个人挑补丁的标准不一样；第 3 步挂了还得人肉排查是哪个子系统的问题。

## 为什么最后选了这个项目

对比过两个替代：

**方案 A：直接用发行版内核包。** 省了编译，但版本太旧，他们不 backport 所有 stable 补丁，跟我们的驱动对不上，节奏卡着。

**方案 B：自己开一棵 git 仓库，从 kernel.org 拉源码。** 能控制版本，但等于把上游的 backport 规范、patch 应用流程全丢了。上次新同事来，光搞清"哪些补丁该进 stable 树"就花了两天翻 mailing list。

最后选了 torvalds/linux，核心原因：它把 `Documentation/process/stable-kernel-rules.rst`、`backporting.rst`、`applying-patches.rst` 这些"怎么干"的文档直接放在仓库里，跟代码同源。clone 下来就能查，不用去别的站点拼。

## 关键步骤

1. **Checkout 对应 stable tag。** `git clone torvalds/linux && git checkout v6.1.y`。为什么：stable 规则要求你基于特定 LTS 版本维护，不基于 mainline。

2. **通读 backporting 文档。** `backporting.rst` 里列了哪些类型的 commit 必须 backport、哪些可以跳。为什么：把"凭感觉挑补丁"变成对着 checklist 走，减少漏判。

---

![关注公众号](/images/footer.png)

