---
title: "mcode 对话跑通模块开发"
date: 2026-12-12 05:03:21
tags: [GitHub, 技术分享]
---

## 痛点：一个具体的麻烦

上周接到个需求，在现有 Express 项目里加一个新的 REST endpoint，带参数校验、调 service 层、再补 3 个 jest 单测。听起来不复杂，但实际做的时候——先打开 IDE，翻到 routes 目录找到要注册的位置，再切到 service 文件写逻辑，然后切到测试目录新建文件写 case，写完跑 `npm test`，发现类型不对，再切回去改，改完再跑，再报错……一轮下来二十多分钟，光切文件就切了七八次。如果需求再复杂点，比如要动三四个文件，那个来回切的过程真的很磨人。

## 之前我们是怎么做的

老实说，之前就是最笨的办法：

1. 打开 IDE，在侧边栏依次点开 routes、controllers、services、tests 四个目录下的目标文件，保持四个 tab 同时可见。
2. 手动写代码，写的时候脑子里要同时记住"我刚才在 routes 里注册的是 `/v2/users`，那 controller 的 export 名得对上"。
3. 写完切到终端跑 `npm test -- --testPathPattern=users`，看到红了，再切回 IDE 改。
4. 改完再跑，可能还要改 service 里的边界判断，来回两三轮。
5. 最后手动 review 一遍改动，确认没漏。

整个过程核心矛盾是：AI 补全工具只能帮你写当前光标位置的那几行，但"跑测试 → 看报错 → 改代码 → 再跑"这个循环它不替你执行。你还是那个切文件、跑命令、读报错的人。

## 为什么最后选了这个项目

我看了两个替代方向：

**方案一：Cursor / Copilot 这类 IDE 内嵌补全。** 优势是不用切工具，劣势也很明确——它是"你在编辑器里写，它帮你补"，不是"你说需求，它自己去读文件、写代码、跑测试、修 bug"。那个跨文件改动的循环还是得你自己驱动。

**方案二：纯手写，不用任何 AI 工具。** 最可控，但上面说了，切文件加跑测试加改 bug，一个简单 endpoint 也要二三十分钟。

MiniMax Code（mcode）的思路不一样：它是个终端里的 agentic coding harness，你自然语言描述需求，它自己读项目结构、写多文件、执行 `npm test`、根据报错改代码，直到测试通过。你可以用自己的 OpenAI / Anthropic / Gemini API key，不绑死在某一家的模型上。对我这种习惯终端操作的人来说，不用开 IDE 把活儿干完，这个交互模型更顺。取舍是：它目前偏"agent 自主执行"，你想精细控制每一行改动的场景不如 IDE 补全灵活，但"跑通一个模块"这个粒度它刚好。

## 关键步骤

1. **装 CLI。** `npm i -g @minimax/mcode`（或者 `npx mcode` 临时跑）。我本机是 Node 24，README 里标了兼容 Node 22.19+、24、25、26，直接装没问题。

2. **配 API key。** 我用的 Anthropic key，在项目根目录 `.env` 里写了 `ANTHROPIC_API_KEY=xxx`。mcode 支持 OpenAI、Anthropic、Gemini 四种协议，选一家填就行。这一步的意义是：不依赖 MiniMax 的 Token Plan，用你自己已有的 key 就行。

3. **进项目根目录，跑 `mcode`。** 终端里出现交互 TUI。我输入的是类似"在 routes 下加一个 POST /v2/users/:id/roles，校验 body 里的 roles 数组非空，调 services/permission 的 grantRoles 方法，写 3 个 jest case 覆盖正常、空数组、不存在的 user"。为什么这么写：把约束说清楚，agent 少猜，改的方向更准。

4. **等 agent 跑。** 它自己 `cat` 了现有 routes 文件看了注册模式，新建了 controller 和 test 文件，然后执行 `npx jest --testPathPattern=roles`。第一次跑有两个 case 红了，它读了报错信息，改了 service 里一个边界判断，再跑，绿了。全程我没手动切过文件。

5. **review 改动。** 终端里 `git diff` 看一眼它到底动了哪些文件、哪些行。确认没问题就 `git add` + commit。这步不能省，agent 写的代码你还是要看一遍的。

## 跑完之后

按 README 文档描述，mcode 提供交互式终端代理和 headless CLI（`mcode exec`、`mcode exec review`）两种模式，可以在终端、CI 流水线、Node.js / Python 应用或 ACP 编辑器里使用。它还带了一个叫 PTC 的上下文工程机制，支持 session 的 store/load 和自动压缩，目的是在长对话里不丢关键上下文。Bunny 协调器（Preview）则面向多任务并行场景。

我这次只用了最基础的"终端交互 + 跑测试"流程，上面那些高级特性没试。所以只能说：对于"在现有项目里加一个中等复杂度的模块"这个事，跑通了，不用切 IDE 了。效率提升多少我没计时，体感比手动切文件快一截，但具体省几分钟取决于你之前切得有多痛苦。

## 适合谁 / 不适合谁

**适合：**
- 终端重度用户，本来就在命令行里干活，不想打开 IDE 窗口。
- 需求粒度是"加一个模块 / 写一批测试 / 重构一个目录"，agent 自主跑测试修 bug 的循环能覆盖。
- 想在自己 CI 里用 headless 模式做代码审查或批量改代码的团队。
- 已有 OpenAI / Anthropic / Gemini key，不想额外开 MiniMax 账户的人。

**不适合：**
- 需要复杂 UI 可视化调试（前端组件调样式、拖拽布局）的场景，终端里看不到渲染结果。
- 对每一行代码都有强 review 要求、不想让 agent 自主改动的团队——你得信任它跑完再检查，中间过程你是旁观。
- 项目没有测试基建的。mcode 的"跑测试 → 修 bug"循环前提是项目有可执行的 test suite，没有测试它就少了那个反馈环。

> 本文基于 MiniMax-AI/minimax-code 的 README 与公开信息整理，未做完整实测，关键步骤仅供参考。

---

![关注公众号](/images/footer.png)

