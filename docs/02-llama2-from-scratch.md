# LLaMA 2 From Scratch

本章以一个实际 PyTorch 项目为核心实践，目标是从代码层面理解 LLaMA 类 decoder-only Transformer 的结构和推理过程。

建议时间：第 3-6 周。

## Core Reference

- Video: [Coding LLaMA 2 from scratch in PyTorch - KV Cache, Grouped Query Attention, Rotary PE, RMSNorm](https://www.youtube.com/watch?v=oM4VmoabDAI)
- Repo: [hkproj/pytorch-llama](https://github.com/hkproj/pytorch-llama)

该 repo 的目标是用 PyTorch 从零实现 LLaMA 2。学习时不应只跟着视频跑通代码，而是要把核心模块的输入输出 shape、推理数据流和工程组织方式记录下来。

## Learning Goals

完成本章后，学生应能解释：

- LLaMA 2 的 decoder block 由哪些模块组成。
- RMSNorm 与 LayerNorm 的差异。
- RoPE 如何注入位置信息。
- MHA、MQA、GQA 的差异，以及 GQA 为什么影响 KV cache 大小。
- KV cache 在 autoregressive decoding 中如何避免重复计算。
- prefill 和 decode 在模型侧分别做了什么。

本章不是要求学生重新训练 LLaMA 2，也不是要求把每个实现细节都背下来。重点是能从代码中追踪一次推理请求，并把模型结构和后续 serving 系统联系起来。

## What to Read First

建议先按以下顺序阅读：

1. `README.md`：确认项目目标、运行方式和权重准备方式。
2. `inference.py`：找到推理入口、tokenizer、模型加载、采样循环。
3. `model.py`：阅读模型结构。
4. attention 相关代码：重点看 Q/K/V projection、RoPE、GQA、KV cache。
5. 采样逻辑：理解 logits 如何变成下一个 token。

阅读代码时每一段都要回答三个问题：

- 输入是什么 shape？
- 输出是什么 shape？
- 这一步为什么需要存在？

## Minimal Background

如果学生对 Transformer 不熟，可以先补以下概念：

- token embedding：把 token id 映射为 hidden vector。
- causal attention：当前位置只能看见历史 token。
- residual connection：保留上一层信息并稳定训练。
- normalization：控制 hidden states 的尺度。
- feed-forward network：逐 token 的非线性变换。
- autoregressive generation：一次生成一个 token，并把新 token 追加到上下文。

只要能读懂推理路径即可，不需要在本章深入训练目标、优化器和大规模预训练细节。

## Shape Conventions

建议统一使用以下符号记笔记：

```text
B: batch size
T: current sequence length
D: hidden size
H: number of query heads
H_kv: number of key/value heads
d_h: head dimension
L: number of layers
```

典型 shape：

```text
input_ids:        [B, T]
hidden_states:   [B, T, D]
q:               [B, T, H, d_h]
k, v:            [B, T, H_kv, d_h]
attention score: [B, H, T, T]       # prefill
kv cache:        [L, B, T, H_kv, d_h]  # 逻辑理解，实际实现可能不同
```

KV cache 显存估算可以先用近似公式：

```text
bytes ~= 2 * L * B * T * H_kv * d_h * bytes_per_element
```

其中 `2` 表示 K 和 V。这个公式会在 vLLM 章节继续使用。

## Suggested Schedule

### Week 3: Run and Read the Project

任务：

- clone 或 fork `hkproj/pytorch-llama`。
- 配置 Python 环境并记录依赖版本。
- 阅读 `README.md`、`inference.py` 和 `model.py`。
- 画出项目入口：输入 prompt 如何进入 tokenizer、model、sampler。

验收：

- 一份环境配置记录。
- 一张项目调用流程图或文字说明。

建议笔记结构：

```text
## Environment

- Machine:
- GPU:
- Python:
- PyTorch:
- Command:

## Entry Flow

prompt -> tokenizer -> input_ids -> model -> logits -> sampler -> next token

## Open Questions

- KV cache 在代码里在哪里初始化和更新？
- RoPE 的 position index 从哪里传入？
- GQA 中 KV heads 如何被 repeat 或 broadcast 到 query heads？
```

不要只写“代码运行成功”。必须说明输入 prompt 在代码里经过了哪些函数。

### Week 4: Understand the Transformer Block

重点模块：

- embedding
- RMSNorm
- self-attention
- feed-forward / SwiGLU
- residual connection

任务：

- 给每个模块标注输入输出 shape。
- 解释一次 forward pass 中 hidden states 如何变化。

验收：

- 一份 `model.py` 代码阅读笔记。

建议为每个模块写一张表：

| 模块 | 输入 shape | 输出 shape | 作用 |
| --- | --- | --- | --- |
| embedding | `[B, T]` | `[B, T, D]` | token id 到 hidden vector |
| RMSNorm | `[B, T, D]` | `[B, T, D]` | 归一化 hidden states 尺度 |
| attention | `[B, T, D]` | `[B, T, D]` | 聚合历史上下文 |
| FFN/SwiGLU | `[B, T, D]` | `[B, T, D]` | 逐 token 非线性变换 |

重点理解 residual path：

```text
x -> norm -> attention -> add
  -> norm -> feed-forward -> add
```

如果学生能用自己的话解释“每层都在保持 shape 不变的情况下更新 token 表示”，就已经抓住了 decoder block 的主线。

### Week 5: Understand Attention, RoPE, GQA, and KV Cache

重点问题：

- RoPE 在 Q、K 上如何应用。
- Query heads 和 KV heads 数量为什么可以不同。
- KV cache 的 shape 如何随 batch size、sequence length、num kv heads、head dim 变化。
- decode 阶段为什么每步只输入新 token，但仍能关注历史上下文。

推荐补充阅读：

- [GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints](https://arxiv.org/abs/2305.13245)

验收：

- 写清楚一次 token decode 的数据流。
- 写出 KV cache 显存量与 sequence length 的关系。

建议重点画两张图：

```text
Prefill:
prompt tokens [B, T] -> all Q/K/V -> attention over T positions -> fill KV cache

Decode:
new token [B, 1] -> new Q/K/V -> append K/V to cache -> Q attends to cached K/V -> next token
```

GQA 需要特别关注：

```text
MHA: H query heads, H key heads, H value heads
MQA: H query heads, 1 key head, 1 value head
GQA: H query heads, H_kv key heads, H_kv value heads, where 1 < H_kv < H
```

理解点：

- Q heads 多，模型表达能力更强。
- KV heads 少，KV cache 更小。
- decode 阶段会频繁读取 KV cache，因此 KV heads 数量直接影响显存和带宽压力。

RoPE 需要关注：

- 它不是给 hidden states 加一个位置向量。
- 它在 Q/K 上做旋转，使 attention score 具有相对位置信息。
- decode 时新 token 的 position 必须和 cache 中历史 token 对齐。

## Instrumentation Exercises

为了避免只停留在文字理解，建议做 2-3 个小实验：

### Exercise 1: Print Shapes

在关键模块临时打印 shape：

```python
print("input_ids", input_ids.shape)
print("hidden_states", x.shape)
print("q", xq.shape)
print("k", xk.shape)
print("v", xv.shape)
```

要求：

- 记录 prefill 阶段的 shape。
- 记录 decode 阶段单 token 输入时的 shape。
- 解释为什么两者不同。

### Exercise 2: Disable KV Cache Conceptually

不一定真的改出高质量代码，但要能解释：

- 如果每步都把完整上下文重新送入模型，会重复计算哪些 K/V？
- 复杂度和显存访问有什么变化？
- 为什么长上下文生成时 KV cache 变得重要？

### Exercise 3: Compare GQA and MHA Cache Size

假设：

```text
L = 32
B = 1
T = 4096
H = 32
H_kv = 8
d_h = 128
dtype = fp16
```

分别估算 MHA 和 GQA 的 KV cache 大小，并说明差异来自哪里。

## Reading Report Template

`llama2-reading-report.md` 建议使用以下结构：

```markdown
# LLaMA 2 From Scratch Reading Report

## 1. Environment

## 2. Project Entry

## 3. Model Architecture

## 4. Transformer Block

## 5. Attention, RoPE, and GQA

## 6. KV Cache

## 7. Prefill vs Decode

## 8. Connection to Serving Systems

## 9. Open Questions
```

第 8 节很重要。学生需要明确写出：为什么理解 KV cache 后，才能理解 vLLM 的 PagedAttention、cache block、TTFT 和 TPOT。

### Week 6: Final Report

完成一份 LLaMA 2 from scratch 阅读报告，建议包含：

- 项目结构。
- 模型结构图。
- 核心模块说明。
- 一次 prefill 的数据流。
- 一次 decode 的数据流。
- KV cache 的作用和限制。
- 自己仍然不理解的问题。

## Questions to Answer

学生应能回答以下问题：

- 为什么 decoder-only LLM 生成文本必须逐 token 解码？
- 如果没有 KV cache，每生成一个 token 会重复计算什么？
- GQA 相比 MHA 节省了哪部分显存？
- RoPE 和绝对位置 embedding 的区别是什么？
- 为什么 prefill 通常更像大矩阵计算，而 decode 更容易受 memory bandwidth 和调度影响？
- KV cache 的大小和 batch size、sequence length、layer 数、KV head 数有什么关系？
- 为什么 serving 系统里不同请求的 sequence length 会造成调度和显存管理问题？

## Common Misunderstandings

- 把 KV cache 理解成“缓存最终输出 token”。它缓存的是每层 attention 的 K/V states。
- 认为 prefill 和 decode 只是输入长度不同。实际上它们对计算、访存和调度的压力也不同。
- 只看公式不看 shape。AI Infra 里很多性能问题最终都落到 shape、layout 和内存访问。
- 认为 GQA 只是模型结构细节。对 serving 来说，GQA 直接影响 KV cache 显存占用。
- 以为能跑通代码就等于理解代码。验收时必须能解释数据流。

## Deliverable

提交 `llama2-reading-report.md`，并在报告中说明：

- LLaMA 2 推理时的数据流。
- RMSNorm、RoPE、GQA、KV cache 各自解决什么问题。
- 这部分知识如何连接到后续 vLLM serving。

建议总结结构：

1. 项目入口和推理流程。
2. decoder block 结构。
3. attention、RoPE、GQA、KV cache。
4. prefill/decode 和 serving 的联系。
5. 自己仍然不理解的问题。

验收标准：

- 报告中能画出一次 decode 的数据流。
- 能写出 KV cache 近似显存公式。
- 能解释 GQA 为什么减少 KV cache。
- 能指出至少一个后续 vLLM 章节要继续研究的问题。
