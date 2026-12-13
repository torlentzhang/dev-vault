---
type: concept
tags: [AI应用, agent]
aliases: [Agent Harness]
created: 2026-12-06
source: LangChain 官方博客《Deep Agents vs LangChain vs LangGraph》；LangChain Docs《Runtimes, frameworks, and harnesses》；pi.dev；opencode.ai；openclaw.ai；hermes-agent.org；DeepSeek Harness 官网
---

# Agent 开发分层选型

## 一句话定义

agent 开发工具按封装程度分三层：framework 给积木，runtime 给执行引擎，harness 给全套默认。越往上越开箱即用，越往下控制力越强；三层可组合，不是三选一。

## 用于解决什么问题

决定「在哪一层动手」：直接用现成 harness、用 runtime 自己编排，还是从 framework 造轮子。

## 要点

### 三层各管什么

```text
framework   抽象积木：模型接入、工具调用、记忆      LangChain、Vercel AI SDK、OpenAI Agents SDK
runtime      执行引擎：状态、持久化、中断恢复        LangGraph
harness      全套默认：系统提示、工具集、循环、子代理   实现对比见下表
```

### 选型怎么定

1. 权衡轴是用控制力换开箱即用：runtime 控制力最强、抽象最少；harness 相反，默认都替你决定好。
2. 三层可组合：常见路径是先拿 harness 验证可行性，遇到瓶颈下沉到 runtime，而不是一上来就在底层造轮子。
3. 需求越标准，越从顶层起步；工作流越定制，越往下沉。

### harness 各实现对比

「默认给什么」是各家的分野：给全套 = 开箱即用，给得越少，自己组装的余地越大（Deep Agents 与 Pi 是这条轴的两个极端）。

| 实现 | 场景 | 默认给什么 | 开放形态 | 特点 |
| --- | --- | --- | --- | --- |
| Claude Code | 编码 | 全套 | 产品 | harness 能力另抽成 Claude Agent SDK 开放 |
| opencode | 编码 | 全套 | 开源 | 任意模型，终端 / 桌面 / 手机 / SDK 多端 |
| Pi | 编码 | 最少 | 开源 | 子代理、计划模式全靠扩展实现 |
| OpenClaw | 个人助手 | 全套 | 开源 | 挂在 WhatsApp / Telegram 等消息渠道上工作 |
| Hermes | 个人助手 | 全套 | 开源 | 持久记忆、技能自演化，自托管 |
| Deep Agents | 通用 | 全套 | SDK | 规划、子代理、虚拟文件系统全内置 |
| Claude Agent SDK | 通用 | 骨架 | SDK | 工具和提示词自己装 |
| DeepSeek Harness | 通用 | 全部可插拔 | 开源 | 模型、工具、循环、编排都是插件 |

## 我的理解 / 类比

framework 是零件，runtime 是底盘，harness 是整车。开整车最快，改装要下底盘，造车才回零件厂。
