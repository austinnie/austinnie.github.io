---
title: "一条命令，本地跑起大模型"
date: 2026-12-21 05:05:29
tags: [GitHub, 技术分享]
---

## 大模型不用求云了

过去想跑一个 DeepSeek 或者 Qwen，要么掏钱买 GPU 服务器，要么注册一堆云厂商账号。Ollama 把这件事简化到了极致：一条命令装好，一条命令就能跟模型对话。

GitHub 上近 19 万 Star 不是白来的。它本质上是一个"本地大模型运行器"——你下载模型文件，它在你的机器上把模型跑起来，全程不联网，数据不出门。隐私敏感的项目、没有稳定网络的场景、或者就是不想被按 token 收费的开发者，都是它的核心用户。

## 能跑哪些模型？

Ollama 支持的模型阵容相当豪华：DeepSeek、Qwen、GLM、Gemma、Mistral、MiniMax、gpt-oss、Kimi、Muse，以及 LLaMA 系列，基本覆盖了当下主流开源大模型。你不需要自己折腾量化、写推理代码，`ollama run deepseek` 一句就够了。从几 B 的小模型到几十 B 的大模型，都能跑。

## 装起来有多简单？

macOS 和 Linux 用户一条 curl 管道就搞定，Windows 用户跑一行 PowerShell 脚本。也支持 Docker 部署，方便容器化环境。装完打开终端敲 `ollama`，它会直接提示你选一个模型跑起来，或者接入你现有的 Agent 和应用程序。

## 不止能聊天

这是 Ollama 最近非常亮眼的地方。它不只是个"跑模型的工具"，更是一个"AI 入口"：

- **写代码**：`ollama launch claude` 直接接上 Claude Code，`ollama launch codex` 接 Codex，Copilot CLI、OpenCode、DeepSeek Harness 也都能联动。
- **个人助手**：`

---

![关注公众号](/images/footer.png)

