# 🚀 modern-llm-cpu-codebook — 从第一性原理手撕现代大模型算法

<p align="center">
  <img src="https://img.shields.io/badge/Curriculum-5%20Modules%20%C2%B7%2016%20Chapters-4F46E5?style=for-the-badge" alt="Curriculum" />
  <img src="https://img.shields.io/badge/Style-SVG%20Illustrated%20%2B%20CPU%20Notebooks-10B981?style=for-the-badge" alt="Style" />
  <img src="https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge" alt="License" />
</p>

> **不学过时古董，不堆生涩黑话，不藏黑盒 API。**
> 用 **第一性原理灵魂拷问 + 定制矢量图解 + 笔记本 CPU 秒级跑通的极简代码**，系统掌握现代前沿大模型（Gemini / GPT / Claude / DeepSeek / Qwen）从底层架构到慢思考强化学习的全部核心算法。

---

## 🌟 仓库设计特色与双学习路线

![现代大模型四阶段训练全景](./curriculum/03_post_training_rl/03_grpo_rlvr/assets/llm_training_pipeline.svg)

很多资料要么停留在泛泛的概念科普，要么一上来就是几万行分布式框架源码（`verl` / `Megatron`）。本仓库按现代大模型的真实生命周期划分为 **五大核心模块（共 16 个专题）**，每个专题都由 **“图文讲义 + 单文件秒跑 Jupyter Notebook”** 组成。

你可以根据自己的习惯任选一条路线推进（详见 **[🗺️ 完整课程大纲与痛点清单 ROADMAP.md](./ROADMAP.md)**）：
- 🔥 **路线 A（前沿痛点驱动线，Top-Down）**：直接从当下最火的后训练强化学习 **[03-03 GRPO](./curriculum/03_post_training_rl/03_grpo_rlvr/README.md)** 切入 → 进阶 `DAPO / Dr.GRPO` → 对比 `SFT / DPO / PPO` → 冲刺 `Agentic RL`，再回补 `MLA / MoE / RoPE` 底座架构。
- 🧱 **路线 B（从零造轮子筑基线，Bottom-Up）**：从 `模块一：现代底座架构` 出发，沿 `架构 → 预训练与退火 → 后训练与 RL → 微调与推理加速 → Agentic 前沿` 顺序完整手搓一遍现代 LLM。

---

## 📚 五大模块课程总目录

### 🧱 [模块一：现代底座架构篇](./curriculum/01_architecture/README.md)（`01_architecture`）
| 编号 | 专题 | 核心直击内容 | 讲义 | 实验脚本 | 状态 |
| :---: | :--- | :--- | :---: | :---: | :---: |
| **`01-01`** | **现代 Transformer 全景解剖** | 从输入到 Logits 逐层职责、残差主干、`Pre-RMSNorm`、因果掩码 Attention 与 `SwiGLU` 7大矩阵全联动 | [📖 阅读讲义](./curriculum/01_architecture/01_modern_transformer_anatomy/README.md) | [💻 Notebook](./curriculum/01_architecture/01_modern_transformer_anatomy/modern_transformer_quickstart.ipynb) | ✅ **已完成** |
| `01-02` | **BPE 分词器与大词表设计** | Byte-level BPE 算法、150K+ 词表趋势、数字切分对算术的影响 | *规划中* | *规划中* | ⏳ 待更新 |
| `01-03` | **RoPE 旋转位置编码与长上下文** | 复平面相对位置旋转、`NTK-Aware / YaRN` 从 4K 扩窗至 1M | *规划中* | *规划中* | ⏳ 待更新 |
| `01-04` | **Attention 演进：MHA → GQA → MLA** | KV Cache 显存带宽瓶颈、组查询注意力、DeepSeek `MLA` 低秩压缩 | *规划中* | *规划中* | ⏳ 待更新 |
| `01-05` | **MoE 混合专家架构** | 细粒度专家 + 共享专家、Top-K 路由与 `Aux-Loss-Free` 负载均衡 | *规划中* | *规划中* | ⏳ 待更新 |

### 🔥 [模块二：预训练与中期退火篇](./curriculum/02_pretrain_and_midtrain/README.md)（`02_pretrain_and_midtrain`）
| 编号 | 专题 | 核心直击内容 | 讲义 | 实验脚本 | 状态 |
| :---: | :--- | :--- | :---: | :---: | :---: |
| `02-01` | **Causal LM 预训练与 WSD 调度** | 自回归错位对齐、Scaling Laws、`Warmup-Stable-Decay` 学习率配方 | *规划中* | *规划中* | ⏳ 待更新 |
| `02-02` | **数据清洗打分器与合成语料** | MinHash 去重、质量分类器洗网页、教科书级合成数据提纯 | *规划中* | *规划中* | ⏳ 待更新 |
| `02-03` | **中期退火（Mid-training）与蒸馏** | 退火期高纯度代码/数学拔高、Logits 软标签与思考链蒸馏 | *规划中* | *规划中* | ⏳ 待更新 |

### 🎯 [模块三：后训练与强化学习篇](./curriculum/03_post_training_rl/README.md)（`03_post_training_rl`）
| 编号 | 专题 | 核心直击内容 | 讲义 | 实验脚本 | 状态 |
| :---: | :--- | :--- | :---: | :---: | :---: |
| `03-01` | **全参数 SFT 与多轮 Loss Masking** | ChatML 模板拼接、为什么必须屏蔽 User Prompt 损失、冷启动配比 | *规划中* | *规划中* | ⏳ 待更新 |
| `03-02` | **偏好对齐：PPO (GAE) vs DPO** | 传统四模型 RLHF、DPO 隐式奖励推导、离线 vs 在线 RL 上限差异 | *规划中* | *规划中* | ⏳ 待更新 |
| **`03-03`** | **RLVR 可验证强化学习与 GRPO** | 砍掉 Critic 的同题组采样、`gather` 词表梯度流向、`Clip` 断电开关与 `KL` U型碗、正负推力零和平衡 | [📖 阅读讲义](./curriculum/03_post_training_rl/03_grpo_rlvr/README.md) | [💻 Notebook](./curriculum/03_post_training_rl/03_grpo_rlvr/grpo_quickstart.ipynb) | ✅ **已完成** |
| `03-04` | **GRPO 进阶：Dr.GRPO 与 DAPO** | 长度膨胀作弊漏洞修复、解耦上下界 `Clip-Higher`、动态难度筛题、去 KL 冲分 | *规划中* | *规划中* | ⏳ 待更新 |

### ⚡ [模块四：高效微调与推理加速篇](./curriculum/04_peft_and_inference/README.md)（`04_peft_and_inference`）
| 编号 | 专题 | 核心直击内容 | 讲义 | 实验脚本 | 状态 |
| :---: | :--- | :--- | :---: | :---: | :---: |
| `04-01` | **参数高效微调：LoRA / QLoRA** | 低秩分解 $W + \frac{\alpha}{r}BA$、零初始化原理、LoRA 与全参微调的真实边界 | *规划中* | *规划中* | ⏳ 待更新 |
| `04-02` | **KV Cache 与无损投机采样** | Prefill vs Decode 算力/带宽分析、小模型草稿 + 大模型并行验证的投机解码 | *规划中* | *规划中* | ⏳ 待更新 |

### 🤖 [模块五：Agentic RL 与多模态前沿篇](./curriculum/05_agentic_and_frontier/README.md)（`05_agentic_and_frontier`）
| 编号 | 专题 | 核心直击内容 | 讲义 | 实验脚本 | 状态 |
| :---: | :--- | :--- | :---: | :---: | :---: |
| `05-01` | **多轮工具交互 Agentic RL** | 多步沙箱交互轨迹 Rollout、环境返回 Observation 的梯度屏蔽机制 | *规划中* | *规划中* | ⏳ 待更新 |
| `05-02` | **Test-Time Scaling 与过程奖励 PRM** | 结果奖励（ORM）vs 步骤级过程奖励（PRM）、Best-of-N 与搜索验证 | *规划中* | *规划中* | ⏳ 待更新 |

---

## 📂 仓库规范目录树

```text
GYROlearnAlg/
├── README.md                                  # 项目总导航与五大模块进度看板
├── ROADMAP.md                                 # 16 个专题的核心灵魂拷问与实验设计大纲
├── requirements.txt                           # 极简 Python 依赖清单（纯 CPU 秒跑）
├── LICENSE                                    # MIT 开源许可证
├── utils/                                     # 跨章节轻量辅助小工具（绘图/分词器等）
└── curriculum/                                # 五大核心算法模块
    ├── 01_architecture/                       # 模块一：现代底座架构 (5 讲)
    │   └── 01_modern_transformer_anatomy/     # ✅ 已完成：现代 Transformer 逐层解剖 + 手搓迷你 LLM
    ├── 02_pretrain_and_midtrain/              # 模块二：预训练与中期退火 (3 讲)
    ├── 03_post_training_rl/                   # 模块三：后训练与强化学习 (4 讲)
    │   └── 03_grpo_rlvr/                      # ✅ 已完成：GRPO 图文讲义 + 秒跑 Notebook + 矢量图
    ├── 04_peft_and_inference/                 # 模块四：高效微调与推理加速 (2 讲)
    └── 05_agentic_and_frontier/               # 模块五：Agentic RL 与前沿扩展 (2 讲)
```

---

## ⚡ 快速开始

```bash
git clone https://github.com/gyro-zpl/GYROlearnAlg.git
cd GYROlearnAlg
pip install -r requirements.txt

# 直接体验首个完成的专题实验（纯 CPU 约 0.5 秒跑通完整 GRPO 慢思考涌现）
jupyter notebook curriculum/03_post_training_rl/03_grpo_rlvr/grpo_quickstart.ipynb
```

---

## 🤝 参与共建

欢迎提 Issue 抛出你在学习大模型算法时的“卡点追问”，或者提 PR 共建后续专题！觉得有收获欢迎点亮右上角 ⭐ **Star**。
