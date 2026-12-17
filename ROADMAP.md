# 🗺️ GYROlearnAlg 完整课程大纲与学习路线规划（2026 现代版）

[⬅️ 返回仓库首页](./README.md)

> **核心取舍原则：不学过时古董，直击当代工业界真正在用的技术栈。**
> 跳过 RNN / LSTM / Encoder-Decoder 旧式正余弦位置编码等已退出现代旗舰主线的历史包袱，直接围绕 **当代主流 Decoder-only / MoE / 慢思考 Agent 大模型（DeepSeek / Qwen / Gemini / Claude / GPT）** 的真实生命周期，拆解为 **5 大核心模块、16 个可秒级跑通的专题章节**。

---

## 🧭 两条推荐通关路线（按你的背景自由选择）

```mermaid
flowchart TD
    subgraph TrackA["🔥 路线 A：前沿痛点驱动线（Top-Down，推荐已有深度学习基础）"]
        A1["03-03 GRPO 与可验证强化学习 ✅"] --> A2["03-04 DAPO / Dr.GRPO 工业级进阶"]
        A2 --> A3["03-01~02 SFT 掩码 + PPO vs DPO"]
        A3 --> A4["05-01~02 多轮 Agentic RL 与 Test-Time Scaling"]
        A4 --> A5["01-03~05 回补现代底座：RoPE / GQA & MLA / MoE"]
    end

    subgraph TrackB["🧱 路线 B：从零造轮子筑基线（Bottom-Up，完整手搓现代迷你 LLM）"]
        B1["模块一 01_architecture<br/>从 Tokenizer 到 MLA + MoE 底座"] --> B2["模块二 02_pretrain_and_midtrain<br/>预训练、合成数据与中期退火蒸馏"]
        B2 --> B3["模块三 03_post_training_rl<br/>SFT → DPO/PPO → GRPO → DAPO"]
        B3 --> B4["模块四 04_peft_and_inference<br/>LoRA/QLoRA 微调与 KV Cache/投机解码"]
        B4 --> B5["模块五 05_agentic_and_frontier<br/>多轮工具沙箱 RL 与 PRM 过程奖励"]
    end
```

---

## 📚 五大模块 · 16 专题细化清单

### 模块一：现代底座架构篇（`curriculum/01_architecture`）
**目标**：看懂为什么 2026 年的开源大模型源码（Llama / Qwen / DeepSeek）和 2017 年原版《Attention Is All You Need》长得几乎不一样了。

| 编号 | 专题目录 | 核心拆解痛点（灵魂拷问） | 配套微型 Notebook 实验设计 |
| :---: | :--- | :--- | :--- |
| **01-01** | `01_modern_transformer_anatomy` ✅ | **【已完成】** 为什么砍掉 Encoder？每一层到底是啥职责？残差连接、`Pre-RMSNorm`、因果下三角 Attention ($\sqrt{d_k}$) 与 `SwiGLU` 7 个矩阵怎么配合？ | [modern_transformer_quickstart.ipynb](./curriculum/01_architecture/01_modern_transformer_anatomy/modern_transformer_quickstart.ipynb)：80 行手搓现代迷你 Llama/Qwen，测 $\sqrt{d_k}$ 消融与注意力热力图 |
| **01-02** | `02_tokenizer_and_bpe` | Byte-level BPE 怎么切词？为什么现代词表从 32K 扩到了 150K+？数字怎么切才不毁算术能力？ | 50 行手写一个迷你 BPE 分词器，可视化中英文与代码 Token 压缩率对比 |
| **01-03** | `03_rope_and_long_context` | **旋转位置编码（RoPE）** 怎么用复数旋转表达“相对距离”？`NTK-Aware` / `YaRN` 怎么把 4K 窗口扩到 128K~1M？ | 复平面可视化 RoPE 注意力衰减曲线，实验直接外推崩溃 vs NTK 插值修复 |
| **01-04** | `04_attention_mha_gqa_mla` | 为什么长文本推理慢在 **KV Cache 显存带宽** 而不是算力？从 `MHA` → `GQA` → **DeepSeek `MLA` 低秩联合压缩** 省在哪？ | 手写 MHA / GQA / MLA 张量前向并精确测算 KV Cache 压缩比与无损矩阵吸收 |
| **01-05** | `05_moe_architecture` | **MoE 混合专家** 怎么做到“总参数 600B、每次只激活 37B”？如果所有 Token 都挤向同一个专家（路由坍塌）怎么办？ | 手搓细粒度专家 + 共享专家（Shared Expert）+ **Aux-Loss-Free 动态偏置负载均衡** |

---

### 模块二：预训练与中期退火篇（`curriculum/02_pretrain_and_midtrain`）
**目标**：揭秘工业界很少写在模型结构图里、却决定底座智商上限 70% 的数据配比、学习率调度与退火蒸馏配方。

| 编号 | 专题目录 | 核心拆解痛点（灵魂拷问） | 配套微型 Notebook 实验设计 |
| :---: | :--- | :--- | :--- |
| **02-01** | `01_causal_lm_and_scaling` | `Next-Token Prediction` 错位对齐到底怎么算？为什么现代预训练爱用 **WSD（Warmup-Stable-Decay）** 替代余弦退火？ | 在微型语料上跑通完整自回归预训练循环，对比 Cosine 与 WSD 学习率曲线 |
| **02-02** | `02_data_filtering_and_synthetic` | 网页语料怎么洗？MinHash 去重与小模型质量打分器怎么筛掉垃圾数据？合成“教科书语料”为什么能提纯知识密度？ | 实现 MinHash 近重复文档去重 + 对比“混杂噪声语料 vs 提纯合成语料”收敛速度 |
| **02-03** | `03_midtraining_and_distillation` | **中期退火（Mid-training）** 为什么能在最后 5% 算力里让代码/数学能力暴涨？旗舰模型怎么蒸馏带飞 `Flash/Mini` 小模型？ | 模拟 WSD 退火期切入高纯度推理集 + 对比硬标签 SFT 与软标签 Logits KL 蒸馏 |

---

### 模块三：后训练与强化学习篇（`curriculum/03_post_training_rl`）
**目标**：彻底吃透大模型如何从“只会续写的底座”变成“听懂指令、对齐人类偏好、自主慢思考纠错的推理专家”。

| 编号 | 专题目录 | 核心拆解痛点（灵魂拷问） | 配套微型 Notebook 实验设计 |
| :---: | :--- | :--- | :--- |
| **03-01** | `01_sft_and_loss_masking` | ChatML 对话模板里的 `<\|im_start\|>` 怎么拼接？为什么多轮对话 SFT **必须把 User Prompt 部分的 Loss Mask 掉**？ | 手写多轮对话 `labels = -100` 损失掩码构造器，对比不加 Mask 导致的“自问自答”退化 |
| **03-02** | `02_rlhf_ppo_vs_dpo` | 传统 `RLHF (RM + PPO)` 的四个模型怎么配合？**`DPO`** 怎么用一行数学代换把奖励模型和强化学习采样全省掉？为啥说离线 DPO 上限不如在线 RL？ | 在同一偏好数据集上手搓 `DPO Loss` 与 `PPO (含 GAE 优势估计)` 对照实验 |
| **03-03** | `03_grpo_rlvr` ✅ | **【已完成】** `GRPO` 怎么砍掉 Critic？同题 8 答正负梯度怎么相消？`Clip` 断电开关与 `KL` U 型碗怎么配合？8 次全错为何零梯度？ | [grpo_quickstart.ipynb](./curriculum/03_post_training_rl/03_grpo_rlvr/grpo_quickstart.ipynb)：零人工答案 80 步涌现 `<think>` 格式与 100% 算术正确率 |
| **03-04** | `04_grpo_variants_dapo_drgrpo` | 为什么原版 GRPO 会诱发“错题写巨长废话逃避惩罚”？**`Dr.GRPO`** 和字节 **`DAPO`**（`Clip-Higher` 解耦上下界、动态筛题、去 KL）改了哪几行代码？ | 复现原版 GRPO 的长度膨胀 Bug，并亲手用 `Dr.GRPO / DAPO` 三行改动将其根治 |

---

### 模块四：高效微调与推理加速篇（`curriculum/04_peft_and_inference`）
**目标**：掌握单张消费级显卡怎么改大模型、以及线上推理引擎（`vLLM` / `SGLang`）怎么把吞吐压榨到极致。

| 编号 | 专题目录 | 核心拆解痛点（灵魂拷问） | 配套微型 Notebook 实验设计 |
| :---: | :--- | :--- | :--- |
| **04-01** | `01_lora_qlora_peft` | **`LoRA`** $W + \frac{\alpha}{r}BA$ 为什么矩阵 `A` 随机初始化、`B` 必须全 0 初始化？`LoRA` 和全参数微调的真实记忆/推理边界在哪？ | 20 行给任意 `nn.Linear` 注入可拔插 LoRA 层，对比秩 `r` 与 `alpha` 缩放影响 |
| **04-02** | `02_kv_cache_and_decoding` | `Prefill` 和 `Decode` 两阶段谁卡算力、谁卡显存带宽？**投机采样（Speculative Decoding）** 怎么用小模型打草稿实现 **2~3 倍严格无损加速**？ | 手写带/不带 KV Cache 的生成测速对比 + 实现完整的拒绝采样无损投机解码算法 |

---

### 模块五：Agentic RL 与多模态前沿篇（`curriculum/05_agentic_and_frontier`）
**目标**：站在 2026 最前沿——当模型不仅输出文字，还要在多轮循环中调搜索、写代码跑终端、自我验证时，算法怎么变？

| 编号 | 专题目录 | 核心拆解痛点（灵魂拷问） | 配套微型 Notebook 实验设计 |
| :---: | :--- | :--- | :--- |
| **05-01** | `01_multi_turn_agentic_rl` | 模型在多轮 `Thought → Tool Call → Env Observation → Thought` 交互中做 GRPO 时，**环境返回的 Observation Token 为什么要屏蔽梯度**？ | 搭建一个“多步猜数字/计算器工具沙箱”，用多轮 Agentic GRPO 教会模型主动调工具解题 |
| **05-02** | `02_test_time_scaling_prm` | 推理时多花算力（Test-Time Scaling）怎么换更高智商？结果奖励（ORM）与 **过程奖励模型（PRM）** + 树搜索怎么结合？ | 对比 Majority Voting（多数投票）、Best-of-N 与步骤级 PRM 引导搜索的准确率收益曲线 |
