# Foundations

本章只覆盖后续学习所需的最低必要基础。目标不是系统学习 Linux、Git 或 Docker，而是让新生能独立使用服务器、维护实验环境，并把实验过程记录清楚。

建议时间：第 1-2 周。

## Learning Goals

完成本章后，学生应能：

- 使用 SSH 连接远程服务器，并通过 `~/.ssh/config` 管理多台机器。
- 使用端口转发访问远程服务。
- 在远程服务器上管理 Python 环境、长期任务、日志和 GPU 资源。
- 用 Git 和 README 记录实验，使他人能够复现实验过程。

## Remote Development

必须掌握：

- SSH 登录：`ssh user@host`
- 公私钥：`ssh-keygen`、`~/.ssh/id_ed25519`、`~/.ssh/authorized_keys`
- SSH config：为不同服务器配置别名、用户名、端口和密钥
- 本地端口转发：把远程服务映射到本地访问
- 反向端口转发：在需要时把本地服务暴露给远端机器
- 文件传输：`scp`、`rsync`

示例 `~/.ssh/config`：

```sshconfig
Host lab-gpu
    HostName 10.0.0.10
    User your_name
    Port 22
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 60
```

端口转发示例：

```bash
ssh -L 8000:127.0.0.1:8000 lab-gpu
```

这条命令用于在本地浏览器访问远程机器上的 `127.0.0.1:8000` 服务。

反向端口转发示例：

```bash
ssh -R 9000:127.0.0.1:8000 lab-gpu
```

这条命令用于让远程机器通过 `127.0.0.1:9000` 访问本地的 `127.0.0.1:8000` 服务。

安全要求：

- 不要把私钥上传到服务器。
- 不要把 token、密码、私钥写入 Git 仓库。
- 不要在多人共享服务器上随意修改全局环境。

### SSH Practice

建议按以下顺序练习：

1. 使用密码登录服务器。
2. 在本地生成 SSH key。
3. 把公钥加入远程服务器的 `~/.ssh/authorized_keys`。
4. 用 `~/.ssh/config` 配置服务器别名。
5. 关闭终端后重新连接，确认免密登录生效。
6. 配置 `ServerAliveInterval`，避免长时间空闲断连。

排查顺序：

- `ssh -v lab-gpu` 查看认证过程。
- 确认本地私钥权限为 `600`。
- 确认远程 `~/.ssh` 权限为 `700`，`authorized_keys` 权限为 `600`。
- 确认 config 中 `HostName`、`User`、`Port`、`IdentityFile` 正确。

### Port Forwarding Practice

本地端口转发常用于访问远程 Jupyter、FastAPI、vLLM server 或 Grafana：

```bash
ssh -L 18000:127.0.0.1:8000 lab-gpu
```

如果远程服务监听 `0.0.0.0:8000`，仍然建议转发到远程的 `127.0.0.1:8000`。这样服务不需要暴露到公网，安全性更好。

反向端口转发常用于远程机器无法直接访问本地服务的情况：

```bash
ssh -R 19000:127.0.0.1:8000 lab-gpu
```

检查方法：

- 本地执行 `python -m http.server 8000`。
- 建立反向转发。
- 在远程机器上执行 `curl 127.0.0.1:19000`。

### File Transfer Practice

小文件可以用 `scp`：

```bash
scp local.txt lab-gpu:/tmp/local.txt
scp lab-gpu:/tmp/remote.txt .
```

实验目录和断点续传建议用 `rsync`：

```bash
rsync -avP ./scripts/ lab-gpu:~/exp/scripts/
rsync -avP lab-gpu:~/exp/logs/ ./logs/
```

不要用聊天软件或手动复制粘贴传实验文件。实验文件的来源和同步方式应该能被记录下来。

## Server Basics

必须掌握：

- 换源和包管理：`apt`、`pip`、`conda` 或 `uv`
- 长期任务：`tmux`、`nohup`
- 进程查看：`ps`、`top`、`htop`
- 端口查看：`ss -lntp`
- 磁盘查看：`df -h`、`du -sh`
- GPU 查看：`nvidia-smi`
- 日志查看：`tail -f`、`less`

推荐习惯：

- 每个实验使用独立环境。
- 运行长任务前确认输出目录、日志路径和 checkpoint 路径。
- 在共享服务器上先看 GPU、磁盘和端口占用，再启动任务。
- 出问题时先保存命令、日志和环境信息，再开始修改。

### Environment Setup

推荐优先使用 `uv` 或 conda 管理 Python 环境。无论选择哪种方式，都要记录：

- Python 版本。
- CUDA driver 版本。
- PyTorch 版本。
- 关键 Python 依赖版本。
- 安装命令。

最小记录示例：

```bash
python --version
python -c "import torch; print(torch.__version__); print(torch.version.cuda)"
nvidia-smi
pip freeze > requirements-freeze.txt
```

如果使用 `uv`，建议理解 `pyproject.toml` 和 lockfile 的作用：

```bash
uv init
uv add torch transformers
uv run python scripts/check_env.py
```

如果使用 conda：

```bash
conda create -n ai-infra python=3.11
conda activate ai-infra
pip install torch transformers
```

不要在没有记录的情况下反复 `pip install`。环境问题一旦无法复现，后续实验结果也很难解释。

### Long-running Jobs

`tmux` 是共享服务器上的基本技能：

```bash
tmux new -s llama
python train_or_infer.py 2>&1 | tee logs/run-001.log
```

常用操作：

- `Ctrl-b d`：detach。
- `tmux ls`：查看 session。
- `tmux attach -t llama`：重新进入。
- `tmux kill-session -t llama`：结束 session。

`nohup` 适合简单后台任务：

```bash
nohup python script.py > logs/run.log 2>&1 &
```

但新生更推荐先用 `tmux`，因为它更容易观察和调试。

### Debugging Checklist

遇到任务失败时，先记录而不是立刻乱改：

```bash
pwd
git status --short
which python
python --version
nvidia-smi
df -h
du -sh .
tail -n 100 logs/run.log
```

常见问题：

- `CUDA out of memory`：先记录模型、batch size、sequence length、GPU 型号和当前显存占用。
- `Address already in use`：用 `ss -lntp` 找占用端口的进程。
- `No space left on device`：用 `df -h` 和 `du -sh` 定位磁盘或目录。
- `ModuleNotFoundError`：确认当前 Python 环境和安装命令。
- 任务突然断开：确认是否在 `tmux` 内运行，检查日志是否完整。

### Shared Server Etiquette

多人共用机器时需要遵守：

- 不默认占满所有 GPU。
- 长任务开始前确认预计运行时间和输出目录。
- 不随意杀别人的进程。
- 不把大模型权重重复下载到多个目录。
- 不在根目录、home 顶层或公共目录里堆无说明的大文件。
- 任务结束后清理临时文件和不用的 checkpoint。

## Experiment Hygiene

后续项目都应遵守最低实验规范：

```text
project/
  README.md
  requirements.txt 或 pyproject.toml
  configs/
  scripts/
  outputs/
  logs/
  notes/
```

README 至少包含：

- 项目目标
- 环境配置
- 数据或模型权重来源
- 运行命令
- 关键结果
- 已知问题

Git 使用要求：

- 每完成一个小阶段提交一次 commit。
- commit message 描述具体变化。
- 不提交模型权重、数据集、日志大文件和密钥。
- 使用 `.gitignore` 排除 `outputs/`、`logs/`、`checkpoints/` 等目录。

推荐 `.gitignore`：

```gitignore
__pycache__/
.venv/
.env
*.log
outputs/
logs/
checkpoints/
data/
models/
*.pt
*.pth
*.safetensors
```

实验记录建议至少包含：

```text
Date:
Machine:
GPU:
Git commit:
Command:
Config:
Input:
Output:
Metrics:
Notes:
```

配置文件建议放在 `configs/`，不要把所有参数都散落在命令行里。即便只是简单实验，也要能回答：

- 这次实验用的模型是什么？
- 输入长度和输出长度是多少？
- batch size 或并发数是多少？
- 使用了哪张 GPU？
- 结果文件在哪里？
- 如果重跑，命令是什么？

## Two-week Schedule

### Week 1: Remote Development

第 1 周目标是让学生能稳定使用远程机器。

建议任务：

1. 配置 SSH key 和 `~/.ssh/config`。
2. 分别完成本地端口转发和反向端口转发。
3. 用 `rsync` 同步一个目录。
4. 在 `tmux` 中启动一个 HTTP server，并从本地访问。
5. 整理 `server-setup.md`。

`server-setup.md` 建议包含：

- 服务器别名，不要写真实公网 IP 或敏感信息。
- SSH config 示例，敏感字段用占位符。
- Python 环境创建命令。
- 端口转发命令。
- 遇到的问题和解决方式。

### Week 2: Reproducible Experiments

第 2 周目标是建立可复现实验习惯。

建议任务：

1. 创建一个最小实验项目。
2. 写一个 `scripts/check_env.py`，输出 Python、PyTorch、CUDA 和 GPU 信息。
3. 写一个 `scripts/smoke_test.py`，执行一个小 tensor 计算或模型加载。
4. 使用 `tmux` 跑脚本，把日志保存到 `logs/`。
5. 提交至少 3 个 Git commit。

最小 `check_env.py` 应能输出：

```python
import platform

print("python:", platform.python_version())

try:
    import torch

    print("torch:", torch.__version__)
    print("cuda:", torch.version.cuda)
    print("cuda available:", torch.cuda.is_available())
    if torch.cuda.is_available():
        print("gpu:", torch.cuda.get_device_name(0))
except ImportError:
    print("torch: not installed")
```

## Review Questions

学生应能回答：

- SSH 公钥和私钥分别放在哪里？为什么私钥不能上传？
- `ssh -L` 和 `ssh -R` 分别解决什么问题？
- 为什么长任务要放在 `tmux` 里？
- 如何判断一个任务是端口冲突、显存不足还是磁盘满？
- 为什么实验必须记录 Git commit、环境版本和运行命令？

## Common Failure Cases

以下问题如果在第 1-2 周没有解决，后面会反复拖慢进度：

- 只会在当前终端里跑任务，断开连接后任务丢失。
- 能跑出结果，但不知道当时用的环境和命令。
- 把权重、日志、大数据文件提交到 Git。
- 每次换机器都重新摸索 SSH 和 Python 环境。
- 出错后只截图，不保存完整日志和命令。

## Tasks

1. 配置一台远程服务器的 SSH 免密登录和 `~/.ssh/config`。
2. 使用 `tmux` 启动一个长期运行的 Python 脚本，并把日志写入文件。
3. 用端口转发访问远程机器上的一个 HTTP 服务。
4. 创建一个最小实验仓库，包含 README、依赖文件、运行脚本和 `.gitignore`。

## Checkpoint

完成本章后，学生应提交一份 `foundations-report.md`，记录：

- 服务器连接方式。
- Python 环境配置方式。
- 端口转发实验截图或命令记录。
- 一次长任务运行日志。
- 实验仓库结构说明。

验收标准：

- 另一位同学能根据报告复现环境检查脚本。
- 报告不包含密码、token、私钥或真实敏感地址。
- Git 仓库没有提交大文件、日志目录和模型权重。
- 报告中包含一次端口转发访问远程服务的命令记录和结果说明。
