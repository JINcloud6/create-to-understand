# Create to Understand

> What I cannot create, I do not understand.

这个仓库用来从零手搓复现经典 AI 模型与智能体范式。目标不是追求工业级性能，也不是复刻完整论文工程，而是通过亲手实现核心机制，真正理解模型为什么这样设计、张量如何流动、训练目标在优化什么，以及一个看似复杂的系统可以怎样被拆成可解释的小部件。

目前计划覆盖的方向包括：

- Transformer：注意力机制、位置编码、Encoder/Decoder、语言建模与序列到序列任务。
- ViT：图像切块、Patch Embedding、CLS Token、Transformer Encoder 在视觉任务中的使用。
- CLIP：图文双塔编码器、对比学习、相似度矩阵、零样本分类。
- ReAct：Reasoning + Acting 的简易智能体循环、工具调用、观察反馈与轨迹记录。

## Why

很多模型论文读起来像魔法，真正实现一遍之后才会发现：所谓架构，往往是一些朴素模块以很克制的方式组合起来。

这个仓库的宗旨是：

1. 用尽量少的代码复现核心思想。
2. 每个模型都保留清晰的数据流和注释。
3. 优先理解机制，再考虑性能优化。
4. 用小数据、小任务、小实验验证实现是否真的工作。

## Repository Layout

推荐的文件组织如下：

```text
create-to-understand/
├── README.md
├── pyproject.toml
├── requirements.txt
├── .gitignore
├── docs/
│   ├── notes/
│   │   ├── transformer.md
│   │   ├── vit.md
│   │   ├── clip.md
│   │   └── react.md
│   └── reading-list.md
├── src/
│   └── ctu/
│       ├── __init__.py
│       ├── common/
│       │   ├── data.py
│       │   ├── layers.py
│       │   ├── losses.py
│       │   ├── metrics.py
│       │   └── utils.py
│       ├── transformer/
│       │   ├── model.py
│       │   ├── attention.py
│       │   ├── tokenizer.py
│       │   ├── train.py
│       │   └── README.md
│       ├── vit/
│       │   ├── model.py
│       │   ├── patches.py
│       │   ├── train.py
│       │   └── README.md
│       ├── clip/
│       │   ├── model.py
│       │   ├── text_encoder.py
│       │   ├── image_encoder.py
│       │   ├── train.py
│       │   └── README.md
│       └── react/
│           ├── agent.py
│           ├── tools.py
│           ├── prompts.py
│           ├── run.py
│           └── README.md
├── examples/
│   ├── transformer_toy_lm.py
│   ├── vit_mnist.py
│   ├── clip_toy_retrieval.py
│   └── react_calculator_agent.py
├── tests/
│   ├── test_attention.py
│   ├── test_vit_shapes.py
│   ├── test_clip_loss.py
│   └── test_react_loop.py
├── notebooks/
│   ├── transformer_shapes.ipynb
│   ├── vit_patches.ipynb
│   └── clip_similarity.ipynb
└── scripts/
    ├── format.sh
    └── run_tests.sh
```

### Organization Principles

- `src/ctu/common/` 放跨模型复用的基础组件，例如通用层、loss、数据工具和随机种子设置。
- `src/ctu/<model>/` 每个经典模型一个独立目录，目录内部保持最小闭环：模型定义、训练入口、必要工具和局部说明。
- `examples/` 放可以一键运行的小实验，帮助快速验证模型是否能跑通。
- `tests/` 优先测试形状、mask、loss、工具调用循环等容易悄悄出错的核心逻辑。
- `docs/notes/` 记录推导、读论文笔记、踩坑和实现取舍。
- `notebooks/` 用来做可视化和探索，不承担核心实现。

## Suggested Milestones

### 1. Transformer

- 实现 Scaled Dot-Product Attention。
- 实现 Multi-Head Attention。
- 实现 Positional Encoding。
- 实现 Encoder Block 和 Decoder Block。
- 在 toy corpus 上训练一个小语言模型。

### 2. Vision Transformer

- 实现 image to patches。
- 实现 patch embedding。
- 加入 learnable position embedding 和 CLS token。
- 在 MNIST/CIFAR-10 上训练一个极小版本。

### 3. CLIP

- 实现简化文本编码器。
- 实现简化图像编码器。
- 实现图文对比学习损失。
- 构造 toy image-text pairs 验证检索能力。

### 4. ReAct

- 实现 Thought / Action / Observation 循环。
- 实现简单工具，例如 calculator、search stub、memory。
- 保存 agent trajectory，便于复盘每一步推理。
- 用几个确定性任务验证 agent 是否能正确调用工具。

## Development Style

这个仓库的代码会尽量遵循以下风格：

- 先写能解释清楚的版本，再考虑抽象和优化。
- 模型文件中保留关键 shape 注释。
- 每个模块尽量可以单独运行或通过 example 验证。
- 避免过度封装，让读代码的人能直接看见核心机制。
- 对论文原始设计和当前简化实现的差异做明确记录。

## Quick Start

```bash
git clone https://github.com/<your-name>/create-to-understand.git
cd create-to-understand
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

运行某个小实验：

```bash
python examples/transformer_toy_lm.py
```

运行测试：

```bash
pytest
```

## Model Notes Template

每个模型目录下的 `README.md` 建议保持同一种结构：

```text
# Model Name

## Core Idea
这个模型解决什么问题，最关键的设计是什么。

## Paper to Code
论文概念如何映射到代码模块。

## Tensor Shapes
关键张量的形状变化。

## Minimal Experiment
如何运行一个最小实验。

## What I Learned
实现过程中真正理解到的东西。
```

## References

- Vaswani et al., Attention Is All You Need
- Dosovitskiy et al., An Image is Worth 16x16 Words
- Radford et al., Learning Transferable Visual Models From Natural Language Supervision
- Yao et al., ReAct: Synergizing Reasoning and Acting in Language Models

## License

MIT License
