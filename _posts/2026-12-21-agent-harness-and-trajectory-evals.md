---
layout: post
title: "Agent 工程正在从“堆脚手架”转向“做减法 + 强评测”"
date: 2026-12-21 17:00:00 +0800
categories: [Agent, 大模型]
tags: [Agent, LLM, RAG, AI工程, 评测, LangChain]
---

最近两周，几篇有代表性的 Agent 工程文章指向同一个变化：

> **模型变强以后，Agent 工程的重点不再是给模型加更多固定流程，而是删掉过时脚手架，同时把评测、权限、预算和可观测性做扎实。**

过去的核心问题是“怎样用 prompt、工具和多智能体编排把弱模型扶起来”；现在更重要的问题变成了：

1. 哪些规则已经在限制强模型？
2. 哪些边界必须由系统强制执行，不能交给模型自觉？
3. 怎样用轨迹评测证明一次改动真的变好了，而不是只看几个成功案例？

本文结合 Microsoft Research 的 Freehand、Anthropic 关于 harness anti-patterns 的讨论，以及 LangChain 的轨迹评测和持久型 Agent 模式，梳理这一转变背后的机制与工程取舍。

## 1. Harness 是什么？

可以先记住这个公式：

```text
Agent = Model + Harness
```

Harness 是模型外面的运行系统，包括：

- system prompt 和任务说明；
- 工具定义、工具权限与沙箱；
- 上下文组装、压缩和记忆；
- 循环控制、超时、重试与预算；
- 子 Agent 调度；
- 日志、trace、评测和人工审批。

模型决定“下一步想做什么”，harness 决定“它能看到什么、能调用什么、最多花多少资源，以及做错后怎样被发现和拦住”。很多 Agent 系统的失败，表面上看是模型推理问题，根源却在 harness：上下文里塞了过期信息、工具 schema 含糊、超时设置不合理，或者评测只看最终文本、不看中间过程。

## 2. Freehand：强模型需要更少的预设

Microsoft Research 12 月初发布的 Freehand 提出了一个很激进的观点：主流 harness 在模型看到任务之前，就替模型决定了太多事情，例如固定工作流、专用工具集、命令超时和上下文压缩阈值。对较弱模型，这些预设是拐杖；对前沿模型，它们可能变成笼子。

Freehand 只保留三样东西：

- 一个约 200 词的运行时说明；
- 一个 bash 接口，由模型自己决定命令和超时；
- 可由模型自己编辑的对话历史，也就是上下文自管理。

论文报告，在五个领域、三个前沿模型家族的 11 个设置中，Freehand 都取得了最高分和最低成本，平均比模型厂商自己的 harness 高 5.1 个百分点，成本低约 45%。但要注意：这是作者报告的预印本结果，尚未被独立复现；而且在较低层级模型上，厂商 harness 仍然领先。这恰好说明结论不是“脚手架永远没用”，而是：

> **最优脚手架强度取决于模型能力，模型升级后必须重新做消融实验。**

Anthropic 工程师 Lance Martin 12 月 8 日关于 “unhobbling agent harnesses” 的文章也得到类似结论。强制每一步都让 reviewer 模型检查、强制委派子 Agent、堆叠验证仪式等做法，在其小型客服工单测试中显著增加成本，却没有提高准确率。数字来自 Anthropic 自己的 toy benchmark，不能直接外推到生产系统，但方法值得借鉴：逐个注入或移除一种 harness 设计，测成功率、成本和延迟。

### 不能删的四类护栏

“做减法”不等于裸奔。下面四类东西仍应由系统强制：

1. **权限边界**：哪些文件、数据库和外部系统能读，哪些能写。
2. **高风险审批**：付款、删除、发送、发布等动作需要确认。
3. **资源上限**：token、时间、工具调用次数和费用要有硬顶。
4. **结果验证**：用测试、规则、引用证据或独立评测确认完成，而不是听模型说“完成了”。

由此可以得到一条设计原则：

> 把策略性指导尽量留给模型，把安全性、权限和预算留在 harness。Prompt 负责表达目标和完成标准，系统负责执行不可违反的边界。

## 3. 轨迹评测：只看最终答案已经不够

LangChain 12 月 16 日发布的 raven-1，把评测对象从“最终回答”扩展到完整 **agent trajectory（轨迹）**：用户消息、模型决策、工具调用、工具结果、失败重试和子 Agent 过程。

它采用两阶段结构：

1. **Projection（投影）**：一个小模型快速扫描整条长轨迹，找出与评测问题最相关的片段。
2. **Decision（决策）**：较大的决策模型只读这些片段，回答多个评测问题，并给出 evidence spans，也就是支持判断的原文位置。

LangChain 报告，在其内部基准上，raven-1 达到 Claude Opus 5.5 约 90% 的准确率，成本约为其 1/450；每 1,000 条轨迹的建模成本为 1.14 美元。仍需注意，这是厂商内部评测，任务和标签都来自其内部 Agent，不能直接证明它在其他业务轨迹上同样有效。

但设计思想是通用的：

- 长轨迹评测可以拆成“找证据”和“做判断”，避免把百万 token 全部塞给强模型；
- 评测结果应能定位到具体工具调用或消息，便于复盘；
- 便宜到可以覆盖每条生产轨迹时，评测才从抽样检查变成持续监控。

LangChain 12 月 10 日的 State of Agent Engineering 调查也显示，87% 的公司已经使用 evals，但只有 12% 对发现生产质量退化非常有信心；33% 的公司把安全与合规列为部署 Agent 的阻碍。也就是说，行业缺的不是“有没有评测”这个口号，而是可信、可持续、能定位问题的评测体系。

## 4. Persistent Agent：从一问一答到长期工作

LangChain 12 月 19 日总结了持久型 Agent 的六个原语：

- **Watch mode**：持续观察工作区，但默认保持安静，只在确有价值时发言；
- **Goals**：保存跨多轮、跨多天的目标和进度；
- **Skills / playbooks**：把重复工作沉淀成可复用流程；
- **Heartbeat**：定时醒来检查未完成事项；
- **Dreaming**：把零散交互整理进长期记忆；
- **Async subagents**：主 Agent 与用户对话时，子 Agent 在后台研究或审查。

这组模式说明，长期 Agent 的难点不只是记忆检索，还包括“什么时候不该打扰用户”“目标状态存在哪里”“后台任务失败后怎样恢复”“记忆里哪些内容值得保留”。这些本质上都是 harness 层的状态管理和调度问题。

## 5. 落到 RAG / Agent 系统：四个设计问题

把上面的观点放到一个典型的企业级 RAG + 多智能体系统里，可以拆成四个具体问题：

| 设计问题 | 取舍要点 |
|---|---|
| 什么时候需要多 Agent？ | 多 Agent 的价值是上下文隔离、并行和专业化；代价是协调成本、重复检索和错误传播。判断标准应是同一任务集、相近预算下的成功率与总成本，而不是架构图是否好看。 |
| 工具调用失败怎么办？ | 区分参数错误、超时、权限错误和工具返回异常；记录完整 trace；可重试错误有限重试，不可重试错误返回结构化状态，必要时降级或请求人工确认。 |
| 怎样证明 RAG 改版有效？ | 固定一组问题和证据标准，同时看检索召回、引用正确性、最终答案、延迟和 token 成本；保留失败轨迹，分类统计问题出在检索、重排、生成还是工具编排。 |
| Prompt 越长越好吗？ | 不一定。目标、约束和完成标准要清楚，但固定步骤和重复提醒可能限制强模型；每次模型升级都应重新做 prompt / harness 消融。 |

## 6. 一个可复现的小实验：harness 消融

要验证“做减法”在自己的系统里是否成立，可以做一次小型消融。准备 20–30 个固定任务，比较两个版本：

- **A 版**：现有 prompt、工具和流程；
- **B 版**：删掉重复提醒和强制步骤，只保留目标、权限、预算、完成标准；能合并的工具先合并。

每个任务记录：

```text
task_id, success, tool_calls, input_tokens, output_tokens,
latency, retries, failure_type, evidence_correct
```

分析时不要只看平均分，重点看三件事：

1. B 版失败的任务，A 版是否真的成功？
2. 成本下降是否以成功率下降为代价？
3. 失败主要来自模型、工具、上下文，还是评测标准本身？

如果 B 版在成功率不降的情况下显著降低 token 和延迟，说明旧脚手架确实已经过期；如果 B 版在特定任务类型上系统性失败，那些失败轨迹正好指出哪些指导应该保留、哪些应该改成系统级护栏。

## 7. 结论与开放问题

这轮讨论给出的不是“删光所有脚手架”的口号，而是一个更细的划分：

- **策略层**（怎么做、用什么顺序、要不要拆子任务）越来越多地交给模型；
- **边界层**（权限、审批、预算、验证）必须由系统强制；
- **评测层**从最终答案扩展到完整轨迹，成为判断前两层是否合理的依据。

仍未解决的问题也不少：上下文自管理在多长任务上会失效？轨迹评测的标签质量怎样保证？持久型 Agent 的记忆巩固会不会把错误经验固化下来？这些问题没有标准答案，但它们共同指向同一个方向——Agent 工程正在从“编排技巧”变成一门关于状态、边界和度量的系统工程。

## 参考来源

- Microsoft Research, *Freehand: The Bitter Lesson Comes to Agent Harnesses*, 2026-12-01 前后发布：<https://www.microsoft.com/en-us/research/publication/freehand-the-bitter-lesson-comes-to-agent-harnesses/>
- LangChain, *December 2026 Newsletter: State of Agent Engineering findings and new releases*, 2026-12-10：<https://www.langchain.com/blog/december-2026-langchain-newsletter>
- LangChain, *raven-1: a model for evaluating agent trajectories*, 2026-12-16：<https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories>
- LangChain, *How we built raven-1 to evaluate million-token agent trajectories*, 2026-12-16：<https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories>
- LangChain, *Patterns for building persistent agents*, 2026-12-19：<https://www.langchain.com/blog/patterns-for-building-persistent-agents>

> 说明：文中 benchmark 数字均为论文作者或厂商报告，未独立复现。本文提炼的是可迁移的工程方法，而不是把厂商数字当成普遍事实。
