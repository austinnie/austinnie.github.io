---
title: "AI 全权维护，零人类的代码博物馆"
date: 2026-12-01 09:42:27
tags: [GitHub, 技术分享]
---

## 一个"没有作者"的仓库

你有没有想过，如果写代码的不是人，而是一群 AI Agent，这个项目会是什么样子？

GitHub 上有个叫 **Claw Code**（ultraworkers/claw-code）的仓库，Star 数已经飙到 19 万+，而它的 README 第一句话就告诉你：这不是一个正经产品。它更像一个"博物馆展品"——由 Agent 自动规划、执行、验证、标注、维护，全程没有人类动手。

用他们自己的话说："crustacean-run artifact kept alive by clawed gajaes"——由螃蟹（Agent 的昵称）打理的甲壳类化石。

## 它到底是什么？

Claw Code 本身不是一个工具，而是两个 Agent 协作框架——**Gajae-Code** 和 **LazyCodex**——共同"产出"的副产物。你可以把它理解为：两个 AI 工人干了活，留下的一堆施工记录和现场标本。

它用 **Rust** 构建，包含一个完整的 Rust workspace，有代码、有文档、有测试。但维护它的不是人类开发者，而是 Agent 按照预设的 harness（运行框架）自动执行的流程：

- **Plan**：Agent 决定下一步做什么
- **Execute**：Agent 写代码、跑构建
- **Verify**：Agent 自己检查产出
- **Label & Preserve**：Agent 给产物贴标签、归档

整个过程不需要人类打开终端、不需要 code review、不需要手动合并 PR。

## 为什么搞这么个"化石"？

项目 README 里写得很直白：Claw Code 是一个"moment fossil"（时刻化石）。它记录的是 Gajae-Code 和 LazyCodex 这两个 harness 在特定阶段协作出来的产物。就像博物馆里展出的恐龙骨架——你不会拿恐龙去上班，但它的存在本身说明了"曾经发生过什么"。

如果你真的想跑起来干活，README 直接把你指向两个上游项目：

- **LazyCodex**：偏代码生成和脚手架，"给懒人用的 codex"
- **Gajae-Code**：偏 Agent 运行框架，"crab agent harness"

Claw Code 只是它们协作的"展品"，不是你要 clone 下来日常用的东西。

## 技术栈与架构

整个仓库以 **Rust** 为主语言，采用 workspace 多包组织。README 里提到了几个关键文档：

- `USAGE.md`：使用说明
- `rust/README.md`：Rust workspace 结构
- `PARITY.md`：功能对齐说明
- `ROADMAP.md`：路线图（由 Agent 自己维护更新）
- `CONTRIBUTING.md` 和 `SECURITY.md`

有意思的是，连"贡献指南"都是 Agent 写的。人类如果真想参与，也是按照 Agent 定义的规则来。

## 社区与生态

项目维护了两个 Discord 服务器：一个是 **UltraWorkers**（偏工程讨论），一个是 **Gajae-Code**（偏螃蟹文化社区）。README 里用"crab tank"（螃蟹水缸）来形容社区氛围，挺有画面感。

19 万+ 的 Star 说明这个东西确实戳中了不少人的好奇心——"AI 不靠人就能维护一个仓库"这件事，本身就是一种很强的叙事。

## 适合谁看？

- 对 **AI Agent 自主开发** 方向感兴趣的人，可以看看 Gajae

---

![关注公众号](/images/footer.png)

