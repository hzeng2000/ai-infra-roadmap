# AI Infra Roadmap

面向 AI Infra 方向新生的三个月培养方案与学习路线。

这份方案的目标不是覆盖所有 AI Infra 话题，而是让新生先建立三种能力：

- 能独立使用远程服务器，维护可复现实验环境。
- 能从代码层面理解 LLaMA 类大模型的核心结构。
- 能以 vLLM 为例理解 LLM 推理服务的关键性能问题。

三个月结束后，学生应能对 AI Infra 的若干研究方向形成初步认识。推测解码、KV cache 优化、算子优化和 LLM 驱动的 agent 系统只是目前较熟悉的示例方向，新生也可以选择其他任何感兴趣的 AI Infra 方向继续深入。

## Structure

- [00 Overview](docs/00-overview.md)
- [01 Foundations](docs/01-foundations.md)
- [02 LLaMA 2 From Scratch](docs/02-llama2-from-scratch.md)
- [03 LLM Serving With vLLM](docs/03-llm-serving-with-vllm.md)
- [04 Research Directions](docs/04-research-directions.md)
- [Resources](docs/resources.md)

## Schedule

| 时间 | 主题 | 主要产出 |
| --- | --- | --- |
| 第 1-2 周 | Foundations | 配好服务器、远程开发环境和实验记录规范 |
| 第 3-6 周 | LLaMA 2 from scratch | 代码阅读笔记和一次 token decode 数据流说明 |
| 第 7-9 周 | vLLM serving | vLLM 部署、压测记录和 serving 分析报告 |
| 第 10-12 周 | Research directions | 调研一个感兴趣的 AI Infra 方向，完成论文阅读和小项目计划 |

## Workload

建议每周投入 8-12 小时：

- 2-3 小时阅读文档、代码或论文。
- 3-5 小时动手配置、跑实验、改脚本。
- 2-3 小时整理笔记、画图、写报告。
- 1 小时整理问题清单，并在需要时向导师或高年级同学确认。

这份路线默认学生会边学边写，不建议把所有阅读和实验都堆到最后。每周都应该留下可检查的产出，例如命令记录、代码阅读笔记、实验表格或问题列表。

## Expected Outcome

完成本培养方案后，学生不一定已经能独立做完整研究题目，但应该能：

- 清楚解释 Transformer decoder 推理时的主要数据流。
- 解释 TTFT、TPOT/ITL、throughput、KV cache usage 等 serving 指标。
- 阅读一篇 AI Infra 系统论文，并复述它解决的问题、方法和实验设计。
- 提交一个方向的阅读总结和一个可执行的小项目计划。

## Milestones

建议用以下里程碑检查学习进度：

| 时间点 | 检查问题 |
| --- | --- |
| 第 2 周末 | 是否能独立登录服务器、启动远程服务、保留日志并复现实验环境？ |
| 第 4 周末 | 是否能写清楚 LLaMA 2 的一个 decoder block 如何处理 hidden states？ |
| 第 6 周末 | 是否能画出 prefill/decode 数据流，并解释 KV cache 的 shape 和显存开销？ |
| 第 8 周末 | 是否能跑通 vLLM 压测，并记录 TTFT、TPOT、throughput 和 KV cache usage？ |
| 第 9 周末 | 是否能用实验现象解释 batching、prefill/decode 和 PagedAttention？ |
| 第 12 周末 | 是否能完成一份方向调研报告，并提出一个可执行的小项目计划？ |

## Suggested Repository Layout

学生可以为自己的学习过程建立一个独立仓库或目录：

```text
ai-infra-onboarding-notes/
  README.md
  foundations/
    server-setup.md
    ssh-config-example
  llama2-from-scratch/
    reading-report.md
    shape-notes.md
  vllm-serving/
    commands.md
    benchmark-results.csv
    serving-report.md
  research-direction/
    paper-notes.md
    project-proposal.md
```

不要求格式完全一致，但必须做到：命令可复现、环境可追踪、结果可解释。
