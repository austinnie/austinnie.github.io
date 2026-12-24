---
title: "用 Omega 把长期多智能体任务跑通"
date: 2026-12-25 05:03:08
tags: [GitHub, 技术分享]
---

## 痛点：一个具体的麻烦

先说清楚：我遇到的具体业务任务这里不展开了，重点不在"做什么事"，而在"用什么姿势跑"。

结构上的麻烦是：任务不是"问一句答一句"，它要跑几个小时甚至好几天，中间崩了得接着来；不只是一个 agent 干活，是规划、执行、校验几个角色得协调。我试了一圈现有的框架，发现它们基本是"发 prompt → 拿 response → 结束"，撑不住跨小时、跨天、多角色协作这种场景。自己写协调层吧，光心跳检测、状态持久化、agent 间通信就够磨一周，团队就几个人全职写 infra 的，根本兜不住。

## 之前我们是怎么做的

老实说，之前很土：

1. 用 LangChain Agent 跑单步，每一步 if-else 判断下一步干嘛，逻辑全堆在一个大函数里。
2. 持久化就是往本地写 JSON，崩了手动重启，"接上"全靠人肉看文件写到哪了。
3. 多 agent 协作 = 开三个进程，消息队列甚至文件轮询传状态。
4. 定时任务用 cron 调 API，agent 本身没有"醒着"的概念，不触发不动。
5. 改一个 agent 行为，prompt 拼接、工具注册、后处理得改三四处，改完还得回归。

跑一次完整流程要人盯，一晚上搞不定第二天从头来。

## 为什么最后选了这个项目

对比过两个方向：

**方向 A：继续单 agent 框架 + 自己写调度层。** 好处是团队熟，不用学新范式。但"长期运行"这四个字全自己扛——崩溃恢复、状态机、多 agent 预算共享，全是裸写，维护成本随 agent 数量涨。

**方向 B：future-agi/omega。** TypeScript 写的，定位就是"长期运行、主动、多智能体团队"，原生带 durable workflow、tenant lease、agent 间协作、记忆系统。Python 端通过零依赖的 `omega-client` 包调它，不用把整个项目迁到 Node。代价是：得学一套新概念（goal 分解、track、specialist 角色），Node 22.18+ 的门槛对纯 Python 团队不友好。

取舍：我们栈里本来有 TS 服务，接受"核心 TS + Python 当客户端"，那 omega 把调度、持久化、多 agent 协调这些最耗时的脏活封装了，省的就是方向 A 里最痛苦的那部分。

## 关键步骤

1. **装环境。** `npm install`（Node ≥ 22.18），或直接用它的 docker-compose 起服务。Python 端 `pip install omega-client`。
2. **定义 goal 和角色。** 按文档，给一个 objective + budget + guardrails，框架自动拆成并行 track、分给 specialist。伪代码：`defineTeam({ goal, budget, roles: ['planner','executor','verifier'] })`。
3. **接工具。** 文档提到 400 个 OSS connector 加 MCP router，按需挑，不用逐个写适配。
4. **配触发和持久化。** 设 webhook / 定时 / 事件源让 agent "醒着"；durable workflow 保证崩了恢复。这步基本是配置

---

![关注公众号](/images/footer.png)

