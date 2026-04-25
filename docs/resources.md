# Resources

本页汇总培养方案中用到的核心材料。后续可以继续补充相关论文、代码库和实验模板。

阅读材料分为三类：

- Required：建议所有学生完成。
- Recommended：根据卡点或兴趣选择。
- Optional：进入具体方向后再看。

## Foundations

Required:

- [The Missing Semester of Your CS Education](https://missing.csail.mit.edu/)
- [Pro Git Book](https://git-scm.com/book/en/v2)

Recommended:

- [Python Packaging User Guide](https://packaging.python.org/)
- [uv Documentation](https://docs.astral.sh/uv/)
- [Docker Documentation](https://docs.docker.com/)

## LLaMA and Transformer Basics

Required:

- [Coding LLaMA 2 from scratch in PyTorch](https://www.youtube.com/watch?v=oM4VmoabDAI)
- [hkproj/pytorch-llama](https://github.com/hkproj/pytorch-llama)
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)

Recommended:

- [RoFormer: Enhanced Transformer with Rotary Position Embedding](https://arxiv.org/abs/2104.09864)
- [GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints](https://arxiv.org/abs/2305.13245)

## vLLM and LLM Serving

Required:

- [vLLM Documentation](https://docs.vllm.ai/)
- [vLLM metrics documentation](https://docs.vllm.ai/en/stable/design/metrics/)
- [vLLM blog: Easy, Fast, and Cheap LLM Serving with PagedAttention](https://vllm.ai/blog/vllm)
- [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180)

Recommended:

- [vLLM OpenAI-Compatible Server](https://docs.vllm.ai/en/stable/serving/openai_compatible_server/)
- [vLLM Benchmark Suites](https://docs.vllm.ai/en/stable/performance/benchmarks.html)
- [vLLM Prefix Caching](https://docs.vllm.ai/en/latest/design/prefix_caching/)

## Research Directions

### Speculative Decoding

Required:

- [Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192)
- [Accelerating Large Language Model Decoding with Speculative Sampling](https://arxiv.org/abs/2302.01318)

Recommended:

- [Medusa](https://arxiv.org/abs/2401.10774)
- [EAGLE](https://arxiv.org/abs/2401.15077)
- [Speculative Streaming](https://arxiv.org/abs/2402.11131)

### KV Cache Optimization

Required:

- [PagedAttention](https://arxiv.org/abs/2309.06180)
- [H2O](https://arxiv.org/abs/2306.14048)

Recommended:

- [Scissorhands](https://arxiv.org/abs/2305.17118)
- [StreamingLLM](https://arxiv.org/abs/2309.17453)
- [KIVI](https://arxiv.org/abs/2402.02750)

### Operator / Kernel Optimization

Required:

- [FlashAttention](https://arxiv.org/abs/2205.14135)
- [FlashAttention-2](https://arxiv.org/abs/2307.08691)

Recommended:

- [Triton Tutorials](https://triton-lang.org/main/getting-started/tutorials/index.html)
- [NVIDIA CUTLASS](https://github.com/NVIDIA/cutlass)
- [Ascend C Operator Development](https://www.hiascend.com/document/detail/en/canncommercial/800/opdevg/)

### Agent Systems

Required:

- [ReAct](https://arxiv.org/abs/2210.03629)
- [Toolformer](https://arxiv.org/abs/2302.04761)

Recommended:

- [Reflexion](https://arxiv.org/abs/2303.11366)
- [AutoGen](https://arxiv.org/abs/2308.08155)
- [SWE-agent](https://arxiv.org/abs/2405.15793)

## Report Templates

建议学生把所有笔记放在同一个学习仓库中，并保持以下文件：

```text
foundations/foundations-report.md
llama2-from-scratch/reading-report.md
vllm-serving/serving-report.md
research-direction/problem-definition.md
research-direction/paper-notes.md
research-direction/project-proposal.md
```

## Minimal Tooling

建议掌握：

- Shell: `ssh`, `scp`, `rsync`, `tmux`, `curl`, `tail`, `less`, `df`, `du`, `ss`
- Git: `status`, `diff`, `add`, `commit`, `log`, `remote`, `push`
- Python: virtual environment, dependency file, logging, argparse
- GPU: `nvidia-smi`, PyTorch CUDA check
- Serving: HTTP request, OpenAI-compatible API, `/metrics`, CSV logging

## Reading Order

如果学生不知道从哪里开始，按这个顺序：

1. Missing Semester 中 shell、SSH、Git 相关章节。
2. `hkproj/pytorch-llama` 视频和代码。
3. GQA 论文中和 grouped-query attention 相关的部分。
4. vLLM blog。
5. vLLM metrics 文档。
6. PagedAttention 论文。
7. 研究方向中自己最感兴趣的 3-5 篇材料。
