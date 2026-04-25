# Research Directions

本章介绍目前较熟悉的四个 AI Infra 研究方向。四个方向并列，没有统一优先级，也不限定学生的选题范围。新生可以从这些方向开始了解，也可以选择其他任何感兴趣的 AI Infra 方向继续深入。

建议时间：第 10-12 周。

## How to Choose

选择方向时可以先问自己：

- 对模型生成过程和解码算法是否感兴趣？
- 对 KV cache、显存管理和 serving 性能是否感兴趣？
- 对底层硬件、算子、访存和并行优化是否感兴趣？
- 对 agent loop、工具调用、自动化工作流和系统可靠性是否感兴趣？

建议每位学生最终选择一个方向，读 3-5 篇材料，并形成一个小项目计划。

每个方向都按以下模板学习：

- 方向简介
- 核心问题
- 前置知识
- 推荐阅读
- 动手任务
- 适合的学生

## Three-week Process

第 10-12 周不是要求学生立刻做出新方法，而是完成从“感兴趣”到“能提出可执行问题”的转变。

### Week 10: Problem Definition

目标：

- 选一个感兴趣的 AI Infra 方向，可以来自本章四个示例，也可以是其他方向。
- 读 1-2 篇入门材料。
- 写清楚这个方向解决什么系统问题。

产出：`problem-definition.md`。

建议回答：

- 这个方向的输入和输出是什么？
- 它优化的指标是什么？
- 它和 LLM 推理、训练、部署或 agent 系统有什么关系？
- 当前系统为什么做得不够好？

### Week 11: Paper Comparison

目标：

- 阅读 2-3 篇核心论文或技术报告。
- 对比它们的假设、方法、实验和局限。
- 找出一个可以复现的小点。

产出：`paper-notes.md`。

建议表格：

| Paper | Problem | Method | Baseline | Metrics | Limitation |
| --- | --- | --- | --- | --- | --- |

### Week 12: Project Proposal

目标：

- 提出一个 2-4 周内可开始的小项目。
- 明确 baseline、workload、metrics、资源和风险。
- 提交一份项目计划。

产出：`project-proposal.md`。

项目计划至少包含：

- 问题定义。
- 为什么值得做。
- 最小 baseline。
- 实验输入和评价指标。
- 需要的模型、数据、机器和代码库。
- 第一周要完成的具体任务。

## Paper Reading Method

AI Infra 论文阅读时不要只看模型效果，要重点看系统假设和实验设置。

建议按以下顺序读：

1. Abstract：确认论文解决的问题。
2. Introduction：找出作者声称的瓶颈。
3. Background：补齐系统上下文。
4. Method：画出数据流或系统结构。
5. Evaluation：看 workload、baseline、metrics、硬件环境。
6. Limitations：自己补充论文没说清楚的限制。

每篇论文至少回答：

- 它优化的核心指标是什么？
- 它依赖什么假设？
- 它和已有系统相比改了哪个环节？
- 它的实验 workload 是否接近真实场景？
- 如果要复现，最小可复现部分是什么？

## Project Proposal Template

```markdown
# Project Proposal

## 1. Direction

## 2. Problem

## 3. Motivation

## 4. Baseline

## 5. Proposed Experiment

## 6. Metrics

## 7. Resources

## 8. Risks

## 9. First-week Plan
```

好的 proposal 不需要一开始就有复杂方法，但必须能让别人判断：这个题是否可跑、是否可测、是否能在现有资源下推进。

## Speculative Decoding

### Direction

推测解码用于加速 autoregressive decoding。基本思想是使用 draft model、额外 decoding heads 或其他机制一次提出多个候选 token，再由 target model 并行验证，从而减少大模型逐 token forward 的次数。

### Core Questions

- 为什么 LLM decode 是串行瓶颈？
- draft model 的速度、质量和 acceptance rate 如何影响最终 speedup？
- 推测解码如何保证输出分布不变或尽量保持质量？
- 在真实 serving 系统中，推测解码什么时候有效，什么时候收益不明显？

### Prerequisites

- 理解 LLaMA decode 数据流。
- 理解 KV cache。
- 理解 TTFT、TPOT 和 throughput。

### Recommended Reading

- [Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192)
- [Accelerating Large Language Model Decoding with Speculative Sampling](https://arxiv.org/abs/2302.01318)
- [Medusa: Simple LLM Inference Acceleration Framework with Multiple Decoding Heads](https://arxiv.org/abs/2401.10774)
- [EAGLE: Speculative Sampling Requires Rethinking Feature Uncertainty](https://arxiv.org/abs/2401.15077)
- [Speculative Streaming: Fast LLM Inference without Auxiliary Models](https://arxiv.org/abs/2402.11131)

阅读顺序建议：

1. 先读 speculative decoding / speculative sampling 的基础论文，理解 draft-then-verify。
2. 再读 Medusa 或 EAGLE，理解不用普通 draft model 时如何设计候选 token。
3. 最后关注系统集成问题：acceptance rate、batching、KV cache、serving latency 如何一起变化。

### Metrics

重点指标：

- acceptance rate。
- tokens per target model step。
- speedup。
- TTFT 和 TPOT。
- 输出质量或任务准确率。

不要只报告 speedup。推测解码的收益高度依赖 workload、draft model、采样参数和服务调度。

### Task

实现或复现一个最小推测解码实验，记录：

- draft model 和 target model。
- acceptance rate。
- 平均每步接受 token 数。
- latency 和 throughput 变化。
- 输出质量是否出现明显变化。

可选项目：

- 对比不同 draft model 大小的 speedup。
- 对比 greedy decoding 和 sampling 下的 acceptance rate。
- 分析长 prompt、短 output 场景下推测解码是否有收益。
- 研究 speculative decoding 和 continuous batching 是否互相影响。

### Suitable For

适合对解码算法、模型行为和推理加速都感兴趣的学生。

## KV Cache Optimization

### Direction

KV cache 是 LLM serving 中最重要的状态之一。它随 batch size 和 sequence length 增长，占用大量显存，并直接影响可并发请求数、长上下文能力和 decode 性能。

### Core Questions

- KV cache 的显存占用如何计算？
- 哪些 token 的 KV 更重要？
- eviction、compression、quantization、offloading 分别适合什么场景？
- KV cache 优化如何影响准确率、延迟和吞吐？

### Prerequisites

- 理解 attention 和 KV cache shape。
- 理解 vLLM PagedAttention。
- 能做基本 serving benchmark。

### Recommended Reading

- [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180)
- [H2O: Heavy-Hitter Oracle for Efficient Generative Inference of Large Language Models](https://arxiv.org/abs/2306.14048)
- [Scissorhands: Exploiting the Persistence of Importance Hypothesis for LLM KV Cache Compression at Test Time](https://arxiv.org/abs/2305.17118)
- [Efficient Streaming Language Models with Attention Sinks](https://arxiv.org/abs/2309.17453)
- [KIVI: A Tuning-Free Asymmetric 2bit Quantization for KV Cache](https://arxiv.org/abs/2402.02750)

阅读顺序建议：

1. 先读 PagedAttention，理解 serving 系统为什么需要管理 KV cache。
2. 再读 H2O、Scissorhands、StreamingLLM，理解 token 重要性、eviction 和长上下文。
3. 再读 KIVI，理解 KV cache quantization 如何从精度和显存之间做 trade-off。

### Metrics

重点指标：

- KV cache memory usage。
- 可支持的最大并发或最大上下文长度。
- TTFT、TPOT、E2E latency。
- 长上下文任务准确率或 perplexity。
- cache hit、eviction、compression ratio。

### Task

设计一个 KV cache 观测实验：

- 改变 prompt length、output length 和并发数。
- 记录显存占用、KV cache usage、TTFT、TPOT。
- 分析哪类 workload 更容易受到 KV cache 限制。

可选项目：

- 对比不同 `max_model_len` 下的并发能力。
- 在固定显存下分析 prompt length 和 output length 对吞吐的影响。
- 复现一种简单 eviction 策略，并观察输出质量变化。
- 对 KV cache 做低 bit 量化的最小实验。

### Suitable For

适合对显存管理、长上下文、serving 系统和性能分析感兴趣的学生。

## Operator / Kernel Optimization

### Direction

算子优化关注一个具体计算为什么慢，以及如何针对硬件特点优化。目前涉及的后端包括 GPU、RISC-V 和华为 NPU。新生不需要同时掌握所有后端，可以先从一个简单算子和一个后端开始。

### Core Questions

- 一个算子的瓶颈是计算、访存、同步，还是调度？
- 如何理解 roofline、带宽、FLOPS、occupancy、memory coalescing？
- 同一个算子在 GPU、RISC-V、NPU 上的优化关注点有什么不同？
- PyTorch baseline、Triton/CUDA kernel、硬件专用实现之间如何对比？

### Prerequisites

- 熟悉 PyTorch tensor 操作。
- 理解 attention、RMSNorm、RoPE、matmul 等基础算子。
- 能写简单 benchmark，记录 latency 和吞吐。

### Recommended Reading

- [FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness](https://arxiv.org/abs/2205.14135)
- [FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning](https://arxiv.org/abs/2307.08691)
- [Triton Tutorials](https://triton-lang.org/main/getting-started/tutorials/index.html)
- [NVIDIA CUTLASS](https://github.com/NVIDIA/cutlass)
- [Ascend C Operator Development](https://www.hiascend.com/document/detail/en/canncommercial/800/opdevg/)

阅读顺序建议：

1. 先读 FlashAttention，理解 IO-aware attention 的问题定义。
2. 再读 FlashAttention-2，理解 parallelism 和 work partitioning 为什么影响性能。
3. 再选择一个后端教程，例如 Triton、CUDA、Ascend C 或 RISC-V 相关资料。

### Metrics

重点指标：

- latency。
- throughput。
- memory bandwidth。
- achieved FLOPS。
- speedup over PyTorch baseline。
- correctness error，例如 max absolute error 或 relative error。

### Task

选择一个简单算子，例如 RMSNorm、RoPE、softmax 或小型 matmul：

- 写 PyTorch baseline。
- 记录不同输入规模下的 latency。
- 阅读一个优化实现，分析它减少了什么开销。
- 如果条件允许，尝试写一个 Triton、CUDA、Ascend C 或 RISC-V 版本。

建议从 RMSNorm 或 RoPE 开始，而不是一上来写完整 attention。原因是：

- 输入输出 shape 简单。
- correctness 容易比较。
- benchmark 容易写。
- 可以集中理解访存、并行和数据 layout。

可选项目：

- PyTorch baseline vs Triton RMSNorm。
- 不同 block size 下 RoPE kernel 性能对比。
- 在 RISC-V 上实现一个 int8 dot product microbenchmark。
- 阅读 Ascend C 算子样例，整理 NPU 算子开发流程。

### Suitable For

适合对底层系统、硬件、编译器、并行计算和性能优化感兴趣的学生。

## LLM-driven Agent Systems

### Direction

LLM-driven agent systems 把 LLM 作为系统组件，用它完成规划、工具调用、代码生成、环境交互和自动化工作流。这个方向关注的不只是模型能力，还包括工具接口、状态管理、错误恢复、评测和系统可靠性。

### Core Questions

- agent loop 如何组织 observation、reasoning、action 和 feedback？
- 工具调用失败、幻觉、上下文过长和任务分解错误如何处理？
- 如何评测 agent 系统是否真的完成任务？
- agent 系统中的 sandbox、权限和日志如何设计？

### Prerequisites

- 能调用 LLM API 或本地模型服务。
- 理解 prompt、tool calling、structured output。
- 有基本工程能力，能写可复现 demo。

### Recommended Reading

- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761)
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)
- [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155)
- [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793)

阅读顺序建议：

1. 先读 ReAct，理解 reasoning 和 acting 如何交替。
2. 再读 Toolformer，理解模型如何学习使用工具。
3. 再读 Reflexion 或 AutoGen，理解反馈、多 agent 和对话式协作。
4. 如果对代码智能体感兴趣，再读 SWE-agent。

### Metrics

重点指标：

- task success rate。
- tool call success rate。
- number of tool calls。
- cost 或 token usage。
- failure recovery rate。
- human intervention count。
- trace completeness。

### Task

实现一个最小 agent demo：

- agent 可以调用至少两个工具，例如 shell、文件读写、检索或 HTTP 请求。
- 所有 tool calls 都要有结构化日志。
- 记录至少 5 个失败案例，并分析失败原因。
- 给出一个简单评测标准，例如任务完成率、调用次数、错误恢复次数。

可选项目：

- 构建一个能读写文件并运行测试的 coding agent demo。
- 给 agent 增加 sandbox 和权限控制。
- 设计一个小型 benchmark，例如 20 个文件操作或命令行任务。
- 分析失败 trace，给出 prompt、tool schema 或状态管理改进。

### Suitable For

适合对 LLM 应用系统、自动化工具、代码智能体和工程可靠性感兴趣的学生。

## Final Direction Report

第 12 周结束时，学生应提交一份方向报告，包含：

- 选择的方向，可以来自本章示例，也可以是其他 AI Infra 方向。
- 已读材料和每篇材料解决的问题。
- 一个可执行的小项目计划。
- 需要的机器、模型、数据和代码基础。
- 预计风险和下一步安排。

## Report Rubric

方向报告建议包含：

1. 方向背景和问题定义。
2. 核心论文或系统的对比。
3. 自己设计的小项目。
4. 资源需求、风险和下一步。

评价重点：

- 是否说明清楚问题，而不是只列论文标题。
- 是否说明 baseline 和 metrics。
- 是否能解释为什么这个问题属于 AI Infra。
- 是否知道自己下一周具体要做什么。
