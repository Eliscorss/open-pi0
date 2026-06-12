# openpi

> 本文是 [README.md](README.md) 的中文翻译版。

openpi 包含由 [Physical Intelligence 团队](https://www.physicalintelligence.company/)发布的机器人开源模型和软件包。

目前，这个仓库包含三类模型：

- [π₀ 模型](https://www.physicalintelligence.company/blog/pi0)，一种基于流匹配的视觉-语言-动作模型（VLA）。
- [π₀-FAST 模型](https://www.physicalintelligence.company/research/fast)，一种基于 FAST 动作分词器的自回归 VLA。
- [π₀.₅ 模型](https://www.physicalintelligence.company/blog/pi05)，π₀ 的升级版本，通过 [knowledge insulation](https://www.physicalintelligence.company/research/knowledge_insulation) 训练，具备更好的开放世界泛化能力。请注意，在本仓库中，我们目前仅支持用于 $\pi_{0.5}$ 训练和推理的流匹配头。

对于所有模型，我们都提供了在 1 万小时以上机器人数据上预训练的_基础模型_检查点，并提供示例，展示如何开箱即用地使用它们，或将它们微调到你自己的数据集上。

这是一个实验：$\pi_0$ 是为我们自己的机器人开发的，这些机器人不同于 [ALOHA](https://tonyzhaozh.github.io/aloha/) 和 [DROID](https://droid-dataset.github.io/) 等广泛使用的平台。虽然我们乐观地认为研究人员和实践者能够通过将 $\pi_0$ 适配到自己的平台上，开展富有创造力的新实验，但我们并不期待每一次尝试都能成功。也就是说：$\pi_0$ 可能适合你，也可能不适合你，但欢迎你试试看！

## 更新

- [2025 年 9 月] 我们在 openpi 中发布了 PyTorch 支持。
- [2025 年 9 月] 我们发布了 pi05，这是 pi0 的升级版本，具备更好的开放世界泛化能力。
- [2025 年 9 月] 我们为 DROID 训练添加了一个[改进的空闲过滤器](examples/droid/README_train.md#data-filtering)。
- [2025 年 6 月] 我们添加了使用 `openpi` 在完整 [DROID 数据集](https://droid-dataset.github.io/)上训练 VLA 的[说明](examples/droid/README_train.md)。这是用于训练 pi0-FAST-DROID 的训练流水线的近似开源实现。

## 要求

要运行本仓库中的模型，你需要一块至少满足以下规格的 NVIDIA GPU。这些估算基于单 GPU，但你也可以通过在训练配置中设置 `fsdp_devices`，使用多块 GPU 与模型并行来降低每块 GPU 的显存需求。另请注意，当前训练脚本尚不支持多节点训练。

| 模式 | 所需显存 | 示例 GPU |
| --- | --- | --- |
| 推理 | > 8 GB | RTX 4090 |
| 微调（LoRA） | > 22.5 GB | RTX 4090 |
| 微调（全量） | > 70 GB | A100 (80GB) / H100 |

本仓库已在 Ubuntu 22.04 上测试，目前不支持其他操作系统。

## 安装

克隆此仓库时，请确保更新子模块：

```bash
git clone --recurse-submodules git@github.com:Physical-Intelligence/openpi.git

# 或者，如果你已经克隆了仓库：
git submodule update --init --recursive
```

我们使用 [uv](https://docs.astral.sh/uv/) 管理 Python 依赖。请参阅 [uv 安装说明](https://docs.astral.sh/uv/getting-started/installation/)完成设置。安装 uv 后，运行以下命令来配置环境：

```bash
GIT_LFS_SKIP_SMUDGE=1 uv sync
GIT_LFS_SKIP_SMUDGE=1 uv pip install -e .
```

注意：需要设置 `GIT_LFS_SKIP_SMUDGE=1` 才能将 LeRobot 作为依赖拉取下来。

**Docker**：作为 uv 安装方式的替代方案，我们提供了使用 Docker 安装 openpi 的说明。如果你在系统环境配置上遇到问题，可以考虑使用 Docker 来简化安装。更多细节请参阅 [Docker Setup](docs/docker.md)。

## 模型检查点

### 基础模型

我们提供多个基础 VLA 模型检查点。这些检查点已经在 1 万小时以上的机器人数据上预训练，可用于微调。

| 模型 | 用途 | 描述 | 检查点路径 |
| --- | --- | --- | --- |
| $\pi_0$ | 微调 | 用于微调的基础 [π₀ 模型](https://www.physicalintelligence.company/blog/pi0) | `gs://openpi-assets/checkpoints/pi0_base` |
| $\pi_0$-FAST | 微调 | 用于微调的基础自回归 [π₀-FAST 模型](https://www.physicalintelligence.company/research/fast) | `gs://openpi-assets/checkpoints/pi0_fast_base` |
| $\pi_{0.5}$ | 微调 | 用于微调的基础 [π₀.₅ 模型](https://www.physicalintelligence.company/blog/pi05) | `gs://openpi-assets/checkpoints/pi05_base` |

### 已微调模型

我们还为多种机器人平台和任务提供了“专家”检查点。这些模型从上面的基础模型微调而来，目标是直接在对应机器人上运行。它们可能适用于你的具体机器人，也可能不适用。由于这些检查点是在相对较小的数据集上微调的，而这些数据集来自更容易获得的机器人，例如 ALOHA 和 DROID Franka 配置，因此它们未必能泛化到你的具体配置；不过在实践中，我们发现其中一些模型，尤其是 DROID 检查点，泛化范围相当广。

| 模型 | 用途 | 描述 | 检查点路径 |
| --- | --- | --- | --- |
| $\pi_0$-FAST-DROID | 推理 | 在 [DROID 数据集](https://droid-dataset.github.io/)上微调的 $\pi_0$-FAST 模型：可在 DROID 机器人平台的新场景中零样本执行多种简单桌面操作任务 | `gs://openpi-assets/checkpoints/pi0_fast_droid` |
| $\pi_0$-DROID | 微调 | 在 [DROID 数据集](https://droid-dataset.github.io/)上微调的 $\pi_0$ 模型：推理速度比 $\pi_0$-FAST-DROID 更快，但语言指令跟随能力可能较弱 | `gs://openpi-assets/checkpoints/pi0_droid` |
| $\pi_0$-ALOHA-towel | 推理 | 在内部 [ALOHA](https://tonyzhaozh.github.io/aloha/) 数据上微调的 $\pi_0$ 模型：可在 ALOHA 机器人平台上零样本折叠多种毛巾 | `gs://openpi-assets/checkpoints/pi0_aloha_towel` |
| $\pi_0$-ALOHA-tupperware | 推理 | 在内部 [ALOHA](https://tonyzhaozh.github.io/aloha/) 数据上微调的 $\pi_0$ 模型：可从保鲜盒中取出食物 | `gs://openpi-assets/checkpoints/pi0_aloha_tupperware` |
| $\pi_0$-ALOHA-pen-uncap | 推理 | 在公开 [ALOHA](https://dit-policy.github.io/) 数据上微调的 $\pi_0$ 模型：可拔开笔帽 | `gs://openpi-assets/checkpoints/pi0_aloha_pen_uncap` |
| $\pi_{0.5}$-LIBERO | 推理 | 为 [LIBERO](https://libero-project.github.io/datasets) 基准微调的 $\pi_{0.5}$ 模型：达到当前最佳性能（参见 [LIBERO README](examples/libero/README.md)） | `gs://openpi-assets/checkpoints/pi05_libero` |
| $\pi_{0.5}$-DROID | 推理 / 微调 | 在 [DROID 数据集](https://droid-dataset.github.io/)上通过 [knowledge insulation](https://www.physicalintelligence.company/research/knowledge_insulation) 微调的 $\pi_{0.5}$ 模型：推理速度快，语言跟随能力好 | `gs://openpi-assets/checkpoints/pi05_droid` |

默认情况下，检查点会在需要时自动从 `gs://openpi-assets` 下载，并缓存到 `~/.cache/openpi`。你可以通过设置 `OPENPI_DATA_HOME` 环境变量来覆盖下载路径。

## 运行预训练模型推理

我们的预训练模型检查点可以用几行代码运行（这里以 $\pi_0$-FAST-DROID 模型为例）：

```python
from openpi.training import config as _config
from openpi.policies import policy_config
from openpi.shared import download

config = _config.get_config("pi05_droid")
checkpoint_dir = download.maybe_download("gs://openpi-assets/checkpoints/pi05_droid")

# 创建训练好的策略。
policy = policy_config.create_trained_policy(config, checkpoint_dir)

# 在一个虚拟示例上运行推理。
example = {
    "observation/exterior_image_1_left": ...,
    "observation/wrist_image_left": ...,
    ...
    "prompt": "pick up the fork"
}
action_chunk = policy.infer(example)["actions"]
```

你也可以在[示例 notebook](examples/inference.ipynb) 中试用。

我们提供了详细的分步示例，用于在 [DROID](examples/droid/README.md) 和 [ALOHA](examples/aloha_real/README.md) 机器人上运行预训练检查点推理。

**远程推理**：我们提供了用于**远程**运行模型推理的[示例和代码](docs/remote_inference.md)：模型可以运行在另一台服务器上，并通过 websocket 连接将动作流式传输给机器人。这样可以方便地在机器人外部使用更强大的 GPU，并将机器人环境与策略环境分离。

**不使用机器人测试推理**：我们提供了一个用于不依赖机器人测试推理的[脚本](examples/simple_client/README.md)。该脚本会生成随机观测，并使用模型运行推理。更多细节请参阅[这里](examples/simple_client/README.md)。

## 在自己的数据上微调基础模型

我们将以在 [LIBERO 数据集](https://libero-project.github.io/datasets)上微调 $\pi_{0.5}$ 模型为贯穿示例，说明如何在你自己的数据上微调基础模型。我们会解释三个步骤：

1. 将你的数据转换为 LeRobot 数据集（我们使用它进行训练）
2. 定义训练配置并运行训练
3. 启动策略服务器并运行推理

### 1. 将你的数据转换为 LeRobot 数据集

我们在 [`examples/libero/convert_libero_data_to_lerobot.py`](examples/libero/convert_libero_data_to_lerobot.py) 中提供了一个最小示例脚本，用于将 LIBERO 数据转换为 LeRobot 数据集。你可以很容易地修改它来转换自己的数据！你可以从[这里](https://huggingface.co/datasets/openvla/modified_libero_rlds)下载原始 LIBERO 数据集，并运行：

```bash
uv run examples/libero/convert_libero_data_to_lerobot.py --data_dir /path/to/your/libero/data
```

**注意：** 如果你只是想在 LIBERO 上微调，可以跳过这一步，因为我们的 LIBERO 微调配置指向的是已经预转换好的 LIBERO 数据集。这一步只是一个示例，你可以将其改造用于自己的数据。

### 2. 定义训练配置并运行训练

要在自己的数据上微调基础模型，你需要定义数据处理和训练配置。下面我们提供了带有详细注释的 LIBERO 示例配置，你可以根据自己的数据集进行修改：

- [`LiberoInputs` 和 `LiberoOutputs`](src/openpi/policies/libero_policy.py)：定义从 LIBERO 环境到模型、以及从模型回到环境的数据映射。训练和推理都会使用。
- [`LeRobotLiberoDataConfig`](src/openpi/training/config.py)：定义如何处理来自 LeRobot 数据集的原始 LIBERO 数据以用于训练。
- [`TrainConfig`](src/openpi/training/config.py)：定义微调超参数、数据配置和权重加载器。

我们提供了在 LIBERO 数据上微调 [π₀](src/openpi/training/config.py)、[π₀-FAST](src/openpi/training/config.py) 和 [π₀.₅](src/openpi/training/config.py) 的示例配置。

在运行训练之前，我们需要计算训练数据的归一化统计量。使用你的训练配置名称运行下面的脚本：

```bash
uv run scripts/compute_norm_stats.py --config-name pi05_libero
```

现在可以使用以下命令启动训练（`--overwrite` 标志用于在你用相同配置重新运行微调时覆盖已有检查点）：

```bash
XLA_PYTHON_CLIENT_MEM_FRACTION=0.9 uv run scripts/train.py pi05_libero --exp-name=my_experiment --overwrite
```

该命令会将训练进度记录到控制台，并将检查点保存到 `checkpoints` 目录。你也可以在 Weights & Biases 仪表盘上监控训练进度。为了最大限度利用 GPU 显存，请在运行训练前设置 `XLA_PYTHON_CLIENT_MEM_FRACTION=0.9`，这会让 JAX 最多使用 90% 的 GPU 显存（默认值为 75%）。

**注意：** 我们提供了从预训练中_重新加载_状态 / 动作归一化统计量的功能。如果你要在一个已经出现在我们预训练混合数据中的机器人上微调新任务，这可能会很有帮助。关于如何重新加载归一化统计量，更多细节请参阅 [norm_stats.md](docs/norm_stats.md) 文件。

### 3. 启动策略服务器并运行推理

训练完成后，我们可以启动一个策略服务器，然后从 LIBERO 评估脚本中查询它来运行推理。启动模型服务器很简单（此示例使用迭代 20,000 的检查点，请按需修改）：

```bash
uv run scripts/serve_policy.py policy:checkpoint --policy.config=pi05_libero --policy.dir=checkpoints/pi05_libero/my_experiment/20000
```

这会启动一个监听 8000 端口的服务器，并等待接收发送给它的观测。随后我们可以运行一个评估脚本（或机器人运行时）来查询该服务器。

对于运行 LIBERO 评估，我们特别提供并推荐使用 Docker 化工作流，它会同时处理策略服务器和评估脚本。更多细节请参阅 [LIBERO README](examples/libero/README.md)。

如果你想在自己的机器人运行时中嵌入策略服务器调用，我们在[远程推理文档](docs/remote_inference.md)中提供了一个最小示例。

### 更多示例

我们在以下 README 中提供了更多示例，说明如何在 ALOHA 平台上使用我们的模型进行微调和推理：

- [ALOHA Simulator](examples/aloha_sim)
- [ALOHA Real](examples/aloha_real)
- [UR5](examples/ur5)

## PyTorch 支持

openpi 现在除了原始 JAX 版本外，还提供了 π₀ 和 π₀.₅ 模型的 PyTorch 实现！PyTorch 实现已经在 LIBERO 基准上验证（包括推理和微调）。目前有一些功能暂不支持（未来可能会变化）：

- π₀-FAST 模型
- 混合精度训练
- FSDP（全分片数据并行）训练
- LoRA（低秩适配）训练
- 训练期间使用 EMA（指数移动平均）权重

### 设置

1. 确保已安装所有依赖的最新版本：`uv sync`

2. 再次确认已安装 transformers 4.53.2：`uv pip show transformers`

3. 应用 transformers 库补丁：

   ```bash
   cp -r ./src/openpi/models_pytorch/transformers_replace/* .venv/lib/python3.11/site-packages/transformers/
   ```

这会用必要的模型改动覆盖 transformers 库中的若干文件：1）支持 AdaRMS，2）正确控制激活值精度，3）允许在不更新 KV cache 的情况下使用 KV cache。

**警告**：在默认 uv 链接模式（hardlink）下，这会永久影响 uv 缓存中的 transformers 库，也就是说这些改动会在重新安装 transformers 后仍然存在，甚至可能传播到其他使用 transformers 的项目。要完全撤销此操作，必须运行 `uv cache clean transformers`。

### 将 JAX 模型转换为 PyTorch

要将 JAX 模型检查点转换为 PyTorch 格式：

```bash
uv run examples/convert_jax_model_to_pytorch.py \
    --checkpoint_dir /path/to/jax/checkpoint \
    --config_name <config name> \
    --output_path /path/to/converted/pytorch/checkpoint
```

### 使用 PyTorch 运行推理

PyTorch 实现使用与 JAX 版本相同的 API，你只需要将检查点路径改为转换后的 PyTorch 模型路径：

```python
from openpi.training import config as _config
from openpi.policies import policy_config
from openpi.shared import download

config = _config.get_config("pi05_droid")
checkpoint_dir = "/path/to/converted/pytorch/checkpoint"

# 创建训练好的策略（会自动检测 PyTorch 格式）
policy = policy_config.create_trained_policy(config, checkpoint_dir)

# 运行推理（API 与 JAX 相同）
action_chunk = policy.infer(example)["actions"]
```

### 使用 PyTorch 的策略服务器

策略服务器可以以完全相同的方式使用 PyTorch 模型，只需指向转换后的检查点目录：

```bash
uv run scripts/serve_policy.py policy:checkpoint \
    --policy.config=pi05_droid \
    --policy.dir=/path/to/converted/pytorch/checkpoint
```

### 使用 PyTorch 微调

要在 PyTorch 中微调模型：

1. 将 JAX 基础模型转换为 PyTorch 格式：

   ```bash
   uv run examples/convert_jax_model_to_pytorch.py \
       --config_name <config name> \
       --checkpoint_dir /path/to/jax/base/model \
       --output_path /path/to/pytorch/base/model
   ```

2. 在配置中使用 `pytorch_weight_path` 指定转换后的 PyTorch 模型路径。

3. 使用以下模式之一启动训练：

```bash
# 单 GPU 训练：
uv run scripts/train_pytorch.py <config_name> --exp_name <run_name> --save_interval <interval>

# 示例：
uv run scripts/train_pytorch.py debug --exp_name pytorch_test
uv run scripts/train_pytorch.py debug --exp_name pytorch_test --resume  # 从最新检查点恢复

# 多 GPU 训练（单节点）：
uv run torchrun --standalone --nnodes=1 --nproc_per_node=<num_gpus> scripts/train_pytorch.py <config_name> --exp_name <run_name>

# 示例：
uv run torchrun --standalone --nnodes=1 --nproc_per_node=2 scripts/train_pytorch.py pi0_aloha_sim --exp_name pytorch_ddp_test
uv run torchrun --standalone --nnodes=1 --nproc_per_node=2 scripts/train_pytorch.py pi0_aloha_sim --exp_name pytorch_ddp_test --resume

# 多节点训练：
uv run torchrun \
    --nnodes=<num_nodes> \
    --nproc_per_node=<gpus_per_node> \
    --node_rank=<rank_of_node> \
    --master_addr=<master_ip> \
    --master_port=<port> \
    scripts/train_pytorch.py <config_name> --exp_name=<run_name> --save_interval <interval>
```

### 精度设置

JAX 和 PyTorch 实现按如下方式处理精度：

**JAX：**

1. 推理：大多数权重和计算使用 bfloat16，少数计算为了稳定性使用 float32。
2. 训练：默认使用混合精度：权重和梯度使用 float32，（大多数）激活值和计算使用 bfloat16。你可以在配置中将 `dtype` 设置为 float32，切换到全 float32 训练。

**PyTorch：**

1. 推理：与 JAX 保持一致，大多数权重和计算使用 bfloat16，少数权重为了稳定性转换为 float32。
2. 训练：支持全 bfloat16（默认）或全 float32。你可以通过在配置中设置 `pytorch_training_precision` 来更改。bfloat16 使用更少显存，但与 float32 相比会表现出更高的 loss。暂不支持混合精度。

使用 torch.compile 时，JAX 和 PyTorch 的推理速度相当。

## 故障排查

我们会在这里收集常见问题及其解决方法。如果你遇到问题，请先查看这里。如果找不到解决方案，请在仓库中提交 issue（指南见[这里](CONTRIBUTING.md)）。

| 问题 | 解决方法 |
| --- | --- |
| `uv sync` 因依赖冲突失败 | 尝试删除虚拟环境目录（`rm -rf .venv`），然后再次运行 `uv sync`。如果问题仍然存在，请确认你安装的是最新版 `uv`（`uv self update`）。 |
| 训练耗尽 GPU 显存 | 确保在运行训练前设置 `XLA_PYTHON_CLIENT_MEM_FRACTION=0.9`（或更高），以允许 JAX 使用更多 GPU 显存。你也可以使用 `--fsdp-devices <n>`，其中 `<n>` 是你的 GPU 数量，以启用[全分片数据并行](https://engineering.fb.com/2021/07/15/open-source/fsdp/)，它会用更慢的训练速度换取更低的显存使用量（具体变慢多少取决于你的配置）。如果仍然显存不足，可以考虑禁用 EMA。 |
| 策略服务器连接错误 | 检查服务器是否正在运行并监听预期端口。确认客户端和服务器之间的网络连接与防火墙设置。 |
| 训练时缺少 norm stats 错误 | 在开始训练前，使用你的配置名称运行 `scripts/compute_norm_stats.py`。 |
| 数据集下载失败 | 检查你的互联网连接。对于 HuggingFace 数据集，请确保你已登录（`huggingface-cli login`）。 |
| CUDA/GPU 错误 | 确认 NVIDIA 驱动已正确安装。对于 Docker，请确保已安装 nvidia-container-toolkit。检查 GPU 兼容性。你不需要在系统层面安装 CUDA 库，它们会通过 uv 安装。如果遇到 CUDA 问题，你甚至可以尝试_卸载_系统 CUDA 库，因为系统库有时会造成冲突。 |
| 运行示例时出现导入错误 | 确保已使用 `uv sync` 安装所有依赖。某些示例可能在各自 README 中列出了额外要求。 |
| 动作维度不匹配 | 确认你的数据处理变换与机器人预期的输入/输出维度一致。检查策略类中的动作空间定义。 |
| 训练 loss 发散 | 检查你的数据集 `norm_stats.json` 中的 `q01`、`q99` 和 `std` 值。某些很少使用的维度可能会出现非常小的 `q01`、`q99` 或 `std` 值，导致归一化后的状态和动作数值巨大。你可以手动调整 norm stats 作为临时解决方案。 |
