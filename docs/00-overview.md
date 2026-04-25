# Overview

本培养方案面向刚进入 AI Infra 方向的新生，周期约三个月。它采用“基础工具 + 两个核心实践 + 研究方向分流”的结构，避免把新生直接丢进大量框架、论文和系统名词里。

## Goals

三个月内重点建立以下能力：

- 能使用远程服务器完成日常实验和服务部署。
- 能读懂一个 LLaMA 2 PyTorch 实现，理解模型结构和推理过程。
- 能以 vLLM 为例理解 LLM serving 的核心性能问题。
- 能对若干 AI Infra 研究方向形成初步认识，并选择一个感兴趣的问题继续调研。

不要求在三个月内掌握所有训练框架、推理框架和硬件后端。重点是建立系统直觉，并形成可继续推进的学习路径。

## Audience

适合以下背景的学生：

- 有基本 Python 编程能力。
- 学过或正在学习深度学习基础。
- 对大模型系统、推理加速、算子优化或 agent 系统感兴趣。
- 需要尽快具备进组后读代码、跑实验、读论文和写技术总结的能力。

如果学生缺少 PyTorch 或 Transformer 基础，可以在第 3-6 周适当放慢节奏，把模型结构理解放在首位。

## Three-month Plan

| 时间 | 内容 | 验收方式 |
| --- | --- | --- |
| 第 1-2 周 | 远程开发、服务器基础、实验工程规范 | 能独立配置服务器并提交一份实验环境说明 |
| 第 3-6 周 | LLaMA 2 from scratch | 完成代码阅读笔记，解释 RMSNorm、RoPE、GQA、KV cache |
| 第 7-9 周 | vLLM serving | 跑通 vLLM 服务和压测，解释 TTFT、TPOT、throughput、KV cache usage |
| 第 10-12 周 | 研究方向调研 | 调研一个感兴趣的 AI Infra 方向，读 3-5 篇材料，形成方向报告或小项目计划 |

## Weekly Rhythm

建议每周采用固定节奏：

- 周初：确定本周要解决的 2-3 个问题。
- 周中：完成阅读和实验，把命令、日志、错误记录下来。
- 周末：整理 Markdown 笔记，补齐图表和结论。
- 每两周：整理一次阶段检查材料，重点写清楚自己真正理解了什么、哪里还卡住。

阶段检查材料不建议只写“我看了哪些材料”。更有价值的是：

- 一个自己画的数据流图。
- 一个可复现的命令。
- 一张实验指标表。
- 一个自己没想明白但已经定位到的问题。

## Week-by-week Checklist

### Week 1: Remote Access and Environment

目标是拿到服务器后能稳定使用：

- 配置 SSH key 和 `~/.ssh/config`。
- 练习本地端口转发和反向端口转发。
- 建立 Python 环境，记录 CUDA、driver、Python、PyTorch 版本。
- 学会用 `tmux` 保持长期任务。

产出：`foundations/server-setup.md`。

### Week 2: Experiment Hygiene

目标是让实验过程可复现：

- 建立最小实验仓库。
- 写 README、依赖文件、运行脚本和 `.gitignore`。
- 跑一个长任务并保存日志。
- 记录一次错误排查过程。

产出：`foundations/foundations-report.md`。

### Week 3: LLaMA Project Entry

目标是能跑通并读懂项目入口：

- clone 或 fork `hkproj/pytorch-llama`。
- 理清 tokenizer、model、sampler、inference 之间的调用关系。
- 记录一次 prompt 到输出 token 的路径。

产出：项目调用流程图。

### Week 4: Transformer Block

目标是理解 LLaMA block 内部结构：

- 阅读 embedding、RMSNorm、attention、SwiGLU、residual。
- 标注每个模块的输入输出 shape。
- 用自己的话解释一个 block 如何更新 hidden states。

产出：`llama2-from-scratch/model-notes.md`。

### Week 5: Attention and KV Cache

目标是理解后续 serving 的模型侧基础：

- 理解 RoPE、GQA、KV cache。
- 写出 KV cache 显存估算公式。
- 对比 prefill 和 decode 的计算模式。

产出：`llama2-from-scratch/kv-cache-notes.md`。

### Week 6: LLaMA Report

目标是把模型理解整理成可提交材料：

- 完成 LLaMA 2 from scratch 阅读报告。
- 整理一份 1-2 页摘要，概括模型结构和仍未解决的问题。
- 列出连接 vLLM serving 的问题，例如 KV cache 为什么需要系统级管理。

产出：`llama2-from-scratch/reading-report.md`。

### Week 7: vLLM Server

目标是跑通 LLM serving：

- 安装 vLLM。
- 启动 OpenAI-compatible server。
- 用 curl 或 Python client 发请求。
- 保存 `/metrics` 输出。

产出：`vllm-serving/server-setup.md`。

### Week 8: Benchmark

目标是把 serving 性能量化：

- 固定模型，设计不同输入长度、输出长度、并发数。
- 记录 TTFT、TPOT/ITL、E2E latency、throughput。
- 观察系统从空载到高负载的变化。

产出：`vllm-serving/benchmark-results.csv` 和指标分析。

### Week 9: Mechanism

目标是把实验现象和系统机制连起来：

- 阅读 vLLM blog 和 PagedAttention 论文。
- 解释 continuous batching、PagedAttention、chunked prefill。
- 分析哪个 workload 更容易受到 prefill、decode 或 KV cache 限制。

产出：`vllm-serving/serving-report.md`。

### Week 10: Direction Survey

目标是选择一个感兴趣的 AI Infra 方向：

- 可以从推测解码、KV cache 优化、算子优化、agent 系统开始。
- 也可以选择其他方向，例如分布式训练、量化、评测系统、数据系统。
- 读 1-2 篇入门材料，写出方向问题定义。

产出：`research-direction/problem-definition.md`。

### Week 11: Paper Reading

目标是建立方向内的论文脉络：

- 阅读 2-3 篇核心论文或技术报告。
- 对比它们的假设、方法、指标和实验设置。
- 找出一个可以复现或小规模验证的点。

产出：`research-direction/paper-notes.md`。

### Week 12: Project Proposal

目标是形成下一阶段可执行计划：

- 明确问题、baseline、数据或 workload、实验指标。
- 估计需要的 GPU、模型、代码库和时间。
- 提交一份项目计划。

产出：`research-direction/project-proposal.md`。

## Suggested Deliverables

三个月结束时，建议每位学生提交：

- 一份 Markdown 学习报告，记录基础环境、模型阅读、serving 实验和方向调研。
- 一个可复现实验目录，包含运行命令、依赖、配置和关键日志。
- 一份方向总结或项目计划，说明自己选择的研究方向、已读材料、可做问题和下一步计划。

## How to Use This Roadmap

每章都分为学习目标、核心内容、动手任务和验收标准。学生不需要把每个链接都看完，但必须完成每章的动手任务。

导师或高年级同学可以根据组内资源调整模型、服务器和具体论文，但建议保留两条主线：

- 先通过 LLaMA 2 from scratch 理解模型内部。
- 再通过 vLLM 理解推理服务系统。

## Evaluation Rubric

评价时重点看理解和复现能力，不看材料堆砌数量。

| 维度 | 合格标准 | 较好标准 |
| --- | --- | --- |
| 基础环境 | 能配置服务器并跑通任务 | 能记录环境、日志和错误排查过程 |
| 模型理解 | 能说明 LLaMA block 主要模块 | 能解释 prefill/decode、GQA 和 KV cache 的关系 |
| Serving 实验 | 能启动 vLLM 并发请求 | 能设计 workload，分析 TTFT、TPOT 和 throughput 变化 |
| 论文阅读 | 能复述论文目标和方法 | 能指出假设、实验设计和可能的局限 |
| 研究计划 | 能提出方向兴趣 | 能定义 baseline、指标、资源需求和风险 |
