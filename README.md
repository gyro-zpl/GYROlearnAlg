# 🚀 GYROlearnAlg — 从第一性原理手撕现代大模型算法

<p align="center">
  <img src="https://img.shields.io/badge/Focus-Modern%20LLM%20Algorithms-4F46E5?style=for-the-badge" alt="Focus" />
  <img src="https://img.shields.io/badge/Style-Illustrated%20%2B%20Runnable%20Notebooks-10B981?style=for-the-badge" alt="Style" />
  <img src="https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge" alt="License" />
</p>

> **不堆砌生涩黑话，不藏黑盒 API。**
> 用**直白推演 + 矢量图解 + 笔记本电脑 CPU 秒级跑通的极简代码**，把现代前沿大模型（Gemini / GPT / Claude / DeepSeek / Qwen）背后的核心算法一层层拆开揉碎。

---

## 🎯 为什么建这个仓库？

大模型技术迭代极快：从早年的“堆语料预训练 + 指令微调”，已经全面演进到 **合成数据精炼、中期退火（Mid-training）、可验证奖励强化学习（RLVR / GRPO）、MoE 混合专家与长思考 Agent 训练**。

很多教程要么停留在泛泛而谈的概念科普，要么一上来就是几万行的分布式框架源码（如 `verl` / `OpenRLHF` / `Megatron`），让人难以看清最核心的那几行数学与张量变换。

本仓库坚持三个原则：
1. **第一性原理追问**：保留最真实的“灵魂拷问”推导过程（为什么有负号？梯度怎么打回词表？为什么不会误杀好词？）。
2. **图文并茂直觉化**：核心流水线、函数曲线（如 Clip 限幅、KL 散度 U 型碗、时间轴锚点）全部配有高清矢量图解。
3. **极简可运行 Notebook**：每一章配套一个**单文件 Jupyter Notebook**，CPU 几秒钟即可跑通完整训练闭环，亲眼看见 Loss 与准确率的变化。

---

## 🗺️ 学习路线图与章节目录

![现代大模型训练全景](./chapters/01_grpo/assets/llm_training_pipeline.svg)

| 章节 | 主题 | 核心拆解内容 | 图文教程 | 实战脚本 | 状态 |
| :---: | :--- | :--- | :---: | :---: | :---: |
| **Ch.01** | **现代大模型训练全景与 GRPO 强化学习** | 现代 4 阶段训练流水线、为什么官方 Instruct 不用 LoRA、砍掉 Critic 的组相对优势、`logits -> gather -> backward` 张量全链路、`clip` 刹车与 `KL` 散度 U 型碗、正负梯度零和平衡 | [📖 阅读文档](./chapters/01_grpo/README.md) | [💻 Jupyter Notebook](./chapters/01_grpo/01_grpo_quickstart.ipynb) | ✅ 已完成 |
| **Ch.02** | **DPO / PPO / DAPO 家族演进对比** | 离线偏好对齐（DPO）vs 在线强化学习（PPO / GRPO）、长度偏置漏洞与 `Dr.GRPO` / `DAPO` 解耦裁剪（Clip-Higher） | *规划中* | *规划中* | ⏳ 待更新 |
| **Ch.03** | **Attention 演进：MHA → GQA → MLA & RoPE** | KV Cache 显存瓶颈、旋转位置编码（RoPE）长上下文外推、DeepSeek MLA 低秩压缩 | *规划中* | *规划中* | ⏳ 待更新 |
| **Ch.04** | **MoE（混合专家架构）核心机制** | Router 路由门控、Top-K 激活、负载均衡辅助损失（Aux-Loss-Free）与专家并行直觉 | *规划中* | *规划中* | ⏳ 待更新 |
| **Ch.05** | **LoRA / QLoRA 与高效微调边界** | 低秩分解数学原理、什么时候该用 LoRA vs 全参微调、多租户推理适配器挂载 | *规划中* | *规划中* | ⏳ 待更新 |
| **Ch.06** | **Agentic RL：多步工具调用与环境交互** | 多轮沙箱 Rollout、环境 Observation 掩码（Loss Masking）、SWE 代码修复强化学习 | *规划中* | *规划中* | ⏳ 待更新 |

---

## ⚡ 3 分钟快速开始

### 1. 克隆仓库

```bash
git clone https://github.com/gyro-zpl/GYROlearnAlg.git
cd GYROlearnAlg
```

### 2. 安装轻量依赖

本仓库脚本专为个人电脑（纯 CPU 即可秒跑）设计，无需昂贵显卡：

```bash
pip install -r requirements.txt
```

> 💡 **零依赖友好**：第一章的 Notebook 前半部分仅需 `numpy` 即可直接运行，后半部分包含完整 `PyTorch` 自回归 Transformer 强化学习实验。

### 3. 启动 Jupyter Notebook

```bash
jupyter notebook chapters/01_grpo/01_grpo_quickstart.ipynb
```
（也可以直接在 **VS Code / Cursor / Antigravity** 中打开 `.ipynb` 文件逐格运行。）

---

## 📂 仓库目录结构

```text
GYROlearnAlg/
├── README.md                                  # 项目总览与学习路线图
├── requirements.txt                           # 极简 Python 依赖清单
├── LICENSE                                    # MIT 开源许可证
└── chapters/
    └── 01_grpo/                               # 第一章：后训练与 GRPO 强化学习
        ├── README.md                          # 图文详解讲义 + 灵魂拷问 Q&A
        ├── 01_grpo_quickstart.ipynb           # 可一键跑通的交互式实验脚本
        └── assets/                            # 矢量原理图解 (SVG)
            ├── llm_training_pipeline.svg      # 现代大模型四阶段训练全景图
            ├── ppo_vs_grpo.svg                # PPO vs GRPO 与组内相对优势图解
            └── clip_and_kl_curves.svg         # Clip 刹车曲线、KL U型碗与时间轴图解
```

---

## 🤝 参与贡献与交流

欢迎提交 Issue 或 PR 一起补充你的“卡点追问”、图解或新的算法实验章节！如果这个仓库对你有帮助，欢迎点亮右上角的 ⭐ **Star**。
