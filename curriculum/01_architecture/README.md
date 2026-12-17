# 模块一：现代底座架构篇（`01_architecture`）

[⬅️ 返回仓库首页](../../README.md) · [🗺️ 完整学习路线图](../../ROADMAP.md)

本模块先用一讲带你从头到尾打通整座 **现代 Decoder-only Transformer 大厦** 的每一层职责，再逐个深挖当代旗舰底座的四大核心专项升级：

1. ✅ **[`01_modern_transformer_anatomy`](./01_modern_transformer_anatomy/README.md)** — **现代 Transformer 端到端全景解剖：每一层是啥、干什么用（Pre-RMSNorm / 因果 Attention / SwiGLU / 残差高速路）**（含 [手搓迷你现代 LLM 实验 Notebook](./01_modern_transformer_anatomy/modern_transformer_quickstart.ipynb)）
2. **`02_tokenizer_and_bpe`** — Byte-level BPE 分词底层算法、150K+ 大词表趋势与数字切分策略（*待更新*）
3. **`03_rope_and_long_context`** — 旋转位置编码（`RoPE`）复平面数学原理与 `NTK / YaRN` 百万长上下文扩窗（*待更新*）
4. **`04_attention_mha_gqa_mla`** — KV Cache 显存墙突破：从 `MHA` → `GQA` → DeepSeek `MLA` 低秩联合压缩（*待更新*）
5. **`05_moe_architecture`** — 混合专家架构（`MoE`）：细粒度专家、共享专家与 `Aux-Loss-Free` 动态负载均衡（*待更新*）
