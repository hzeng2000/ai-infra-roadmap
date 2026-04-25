# LLM Serving With vLLM

本章以 vLLM 为核心案例学习 LLM serving。目标不是横向比较所有推理框架，而是通过一个系统理解 serving 的关键指标、调度机制和 KV cache 管理问题。

建议时间：第 7-9 周。

## References

- [vLLM Documentation](https://docs.vllm.ai/)
- [vLLM metrics documentation](https://docs.vllm.ai/en/stable/design/metrics/)
- [vLLM blog: Easy, Fast, and Cheap LLM Serving with PagedAttention](https://vllm.ai/blog/vllm)
- [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180)

## Learning Goals

完成本章后，学生应能：

- 启动一个 vLLM OpenAI-compatible server。
- 使用脚本或 benchmark 工具发送并发请求。
- 解释 TTFT、TPOT/ITL、E2E latency、throughput、request rate、KV cache usage。
- 区分 prefill 和 decode 对系统资源的不同压力。
- 解释 continuous batching、PagedAttention 和 KV cache block 管理的基本思想。

本章的核心是把“模型侧推理过程”转化为“系统侧服务问题”。学生需要从用户请求、调度、GPU 执行、KV cache、metrics 五个角度理解一次 LLM serving。

## Key Metrics

必须理解以下指标：

- TTFT: time to first token，从请求进入系统到生成第一个 token 的时间。
- TPOT / ITL: time per output token 或 inter-token latency，流式生成中相邻输出 token 的间隔。
- E2E latency: 从请求开始到完整输出结束的总延迟。
- Throughput: 单位时间处理的 token 数或 request 数。
- Request rate: 每秒进入系统的请求数量。
- KV cache usage: KV cache block 的使用比例，常用于观察显存压力。

vLLM 的 metrics 文档中包含 `vllm:time_to_first_token_seconds`、`vllm:inter_token_latency_seconds`、`vllm:e2e_request_latency_seconds`、`vllm:request_prefill_time_seconds`、`vllm:request_decode_time_seconds` 和 `vllm:kv_cache_usage_perc` 等指标。

### Metric Interpretation

不要只记录数字，还要解释它们对应的用户体验和系统瓶颈：

| 指标 | 用户视角 | 系统视角 |
| --- | --- | --- |
| TTFT | 用户多久看到第一个字 | 排队、prefill、调度开销 |
| TPOT/ITL | 流式输出是否顺滑 | decode step 速度、KV cache 读取、batch 调度 |
| E2E latency | 完整回答要等多久 | TTFT + 所有 decode steps |
| Throughput | 系统总体处理能力 | GPU 利用率、batching 效率 |
| KV cache usage | 长上下文和并发是否接近上限 | cache block 分配、显存压力 |

典型 trade-off：

- 只追求 throughput 可能导致单个请求延迟变差。
- 降低 TTFT 可能需要牺牲 batch 效率。
- 提高并发会增加 KV cache 压力。
- 长 prompt 主要影响 prefill，长 output 会持续占用 decode 和 KV cache。

## Core Concepts

### Prefill and Decode

prefill 阶段处理完整 prompt，通常一次性计算 prompt 中所有 token 的 hidden states，并写入 KV cache。

decode 阶段逐 token 生成，每一步只输入新生成的 token，但需要读取历史 KV cache。随着 batch size 和 context length 增大，decode 阶段很容易受到 KV cache 读写、调度和显存容量影响。

### Continuous Batching

传统 batching 往往要求同一批请求一起开始、一起结束。LLM 请求长度差异很大，如果用静态 batch，很容易出现等待和资源浪费。

continuous batching 允许系统在 decode 过程中动态加入和移除请求，提高 GPU 利用率。

### PagedAttention

PagedAttention 将 KV cache 划分为 block，用类似操作系统分页的方式管理不同请求的 KV cache。它要解决的问题是：每个请求的 KV cache 大、长度动态变化，如果管理不当会造成显存碎片和浪费。

理解 PagedAttention 时要关注：

- logical token sequence 和 physical KV block 的映射。
- block 分配、释放和复用。
- 为什么它能让系统容纳更多并发请求。

### Chunked Prefill

长 prompt 的 prefill 可能占用较长时间并影响其他请求的 decode latency。chunked prefill 将长 prompt 拆成多个 chunk 调度，使系统能在 prefill 和 decode 之间更灵活地分配资源。

### Prefix Caching

prefix caching 用于复用相同 prompt 前缀对应的 KV cache。它常见于多轮对话、固定系统 prompt、RAG 模板和 agent 工作流。

理解点：

- 重复前缀如果已经计算过，可以减少后续请求的 prefill 开销。
- cache 复用需要判断两个请求的 token 前缀是否一致。
- 在多租户场景中，cache 复用也涉及隔离和隐私问题。

### Scheduler View

可以把 serving 系统理解为一个不断循环的调度器：

```text
receive requests
-> tokenize prompts
-> schedule prefill/decode tokens
-> allocate KV cache blocks
-> run model forward
-> stream tokens back
-> release or reuse KV cache blocks
```

vLLM 章节的所有实验都应该围绕这个循环分析。

## Workload Design

压测时至少设计三类 workload：

### Short Prompt, Short Output

用于观察系统基础开销：

```text
prompt length: 32-128 tokens
output length: 32-128 tokens
concurrency: 1, 4, 8, 16
```

### Long Prompt, Short Output

用于观察 prefill 压力：

```text
prompt length: 1024-4096 tokens
output length: 32-128 tokens
concurrency: 1, 4, 8
```

### Short Prompt, Long Output

用于观察 decode 和 KV cache 持续占用：

```text
prompt length: 32-128 tokens
output length: 512-1024 tokens
concurrency: 1, 4, 8
```

如果机器资源有限，可以减少模型大小和并发数，但不要只测一种 workload。

## Suggested Schedule

### Week 7: Start a vLLM Server

任务：

- 根据机器显存选择一个小模型，例如 0.5B、1.5B 或 7B 级别模型。
- 启动 vLLM OpenAI-compatible server。
- 使用 curl 或 Python client 发起请求。
- 访问 `/metrics` 并保存一份 metrics 输出。

验收：

- 记录启动命令、模型名、GPU 型号、显存占用和一次请求结果。

建议记录：

```text
Model:
GPU:
Driver:
CUDA:
vLLM version:
Command:
Max model length:
GPU memory utilization:
Port:
```

示例请求：

```bash
curl http://127.0.0.1:8000/v1/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MODEL_NAME",
    "prompt": "Explain KV cache in one paragraph.",
    "max_tokens": 64,
    "temperature": 0
  }'
```

必须确认：

- 服务能正常返回。
- 本地可以通过 SSH 端口转发访问远程服务。
- `/metrics` 可以访问并保存。

### Week 8: Benchmark and Metrics

任务：

- 使用固定 prompt 长度和输出长度做压测。
- 改变并发数或 request rate。
- 记录 TTFT、TPOT/ITL、E2E latency、throughput、KV cache usage。
- 观察请求变多时哪些指标先恶化。

验收：

- 一张指标表。
- 一段分析：瓶颈更像 prefill、decode、排队，还是 KV cache 容量。

建议表格字段：

```text
model,gpu,prompt_len,output_len,concurrency,request_rate,ttft_p50,ttft_p95,tpot_p50,tpot_p95,e2e_p50,e2e_p95,throughput_tokens_s,kv_cache_usage,notes
```

分析时至少回答：

- 并发从 1 增加到 8 时，TTFT 如何变化？
- output length 增加时，TPOT 是否明显变化？
- prompt length 增加时，TTFT 是否明显变化？
- KV cache usage 接近高位时，延迟有什么变化？
- 哪个指标最能说明当前 workload 的瓶颈？

### Week 9: Understand Scheduling and KV Cache

任务：

- 阅读 vLLM blog 和 PagedAttention 论文。
- 结合第 8 周实验解释 continuous batching 和 PagedAttention 的作用。
- 尝试改变 `max_num_seqs`、`max_model_len` 或 batch 相关参数，观察指标变化。

验收：

- 一份 `vllm-serving-report.md`。

建议深入任务：

- 读 vLLM blog 中 PagedAttention 的图和解释。
- 对照 PagedAttention 论文，写出 block table、logical block、physical block 的关系。
- 对比普通连续 KV cache 分配和 paged KV cache 分配的差异。
- 结合自己的实验说明为什么 request length variability 会影响 serving。

如果机器允许，可以尝试：

- 改变 `max_model_len`。
- 改变最大并发相关参数。
- 打开或关闭 prefix caching。
- 观察长 prompt workload 下 TTFT 和 cache usage 的变化。

## Minimal Experiment Protocol

为了让不同学生的结果可比较，建议固定实验协议：

1. 固定一个模型和一张 GPU。
2. 每组实验前重启 vLLM server。
3. 每个 workload 至少跑 3 次。
4. 记录 p50 和 p95，不只记录平均值。
5. 保存原始命令、原始输出和整理后的 CSV。
6. 报告里说明是否有其他用户共享 GPU。

实验不是为了追求最漂亮的数字，而是为了理解趋势。

## Analysis Guide

看到指标变化时，可以按以下顺序分析：

1. 请求是否排队？如果 waiting requests 上升，TTFT 可能变差。
2. prompt 是否变长？如果 prompt 变长，prefill time 可能变长。
3. output 是否变长？如果 output 变长，decode steps 更多，E2E latency 增大。
4. 并发是否变高？如果并发变高，throughput 可能上升，但 TPOT 或 TTFT 可能恶化。
5. KV cache 是否接近上限？如果 cache 压力高，系统可能无法接纳更多请求或出现调度退化。

写报告时要把“现象”和“机制”分开：

```text
现象：concurrency=16 时 TTFT p95 从 0.8s 上升到 4.2s。
机制假设：请求排队增加，prefill 无法及时被调度。
证据：waiting requests 和 request_prefill_time 上升。
下一步：固定 output length，单独改变 prompt length 验证。
```

## Final Report

报告建议包含：

- 实验环境：GPU、模型、vLLM 版本、启动参数。
- workload 设计：prompt 长度、输出长度、并发或 request rate。
- 指标记录：TTFT、TPOT/ITL、E2E latency、throughput、KV cache usage。
- 现象分析：随着负载增大，系统发生了什么。
- 机制解释：prefill/decode、continuous batching、PagedAttention 如何解释实验现象。

报告模板：

```markdown
# vLLM Serving Report

## 1. Environment

## 2. Serving Command

## 3. Workloads

## 4. Metrics

## 5. Results

## 6. Analysis

## 7. Connection to PagedAttention

## 8. Limitations

## 9. Next Questions
```

`Limitations` 不能省略。常见限制包括：机器共享、模型太小、请求数太少、没有真实 workload、没有控制随机性。

## Questions to Answer

学生应能回答：

- TTFT 和 TPOT 分别影响用户体验的哪一部分？
- 为什么长 prompt 会影响 prefill？
- 为什么长输出会持续占用 KV cache？
- 为什么 serving 系统不能只追求最高 throughput？
- PagedAttention 与普通连续显存分配的核心区别是什么？
- continuous batching 解决了静态 batching 的什么问题？
- prefix caching 对哪些 workload 有用？什么时候可能没收益？
- 如果 TTFT 变差，可能有哪些系统原因？
- 如果 TPOT 变差，可能有哪些系统原因？

## Common Misunderstandings

- 把 vLLM 理解成“更快的 Transformers”。vLLM 更重要的是 serving 调度和 KV cache 管理。
- 只看吞吐，不看延迟。真实服务需要同时考虑用户等待时间和系统总处理能力。
- 把 TTFT 和 TPOT 混在一起。TTFT 更受排队和 prefill 影响，TPOT 更贴近 decode 阶段体验。
- 只测一个 prompt。不同输入长度、输出长度和并发下，瓶颈可能完全不同。
- 忽略 tokenizer。prompt length 应尽量用 token 数描述，而不是只用字符数。

## Final Checkpoint

完成本章后，学生应提交以下可复现材料：

- 启动 vLLM server 的命令和环境记录。
- 通过端口转发从本地请求远程服务的命令记录。
- `/metrics` 输出片段。
- 一组最小 benchmark 的原始结果和整理后的表格。
- 对实验中 TTFT、TPOT 和 KV cache usage 变化的文字解释。
