# 模块一：现代底座架构篇（`01_architecture`）

[⬅️ 返回仓库首页](../../README.md) · [🗺️ 完整学习路线图](../../ROADMAP.md)

本模块聚焦 **现代主流 Decoder-only / MoE 大模型底座** 相较于 2017 原版 Transformer 的五大核心演进：

1. **`01_tokenizer_and_embedding`** — Byte-level BPE 分词原理、150K+ 大词表趋势与数字切分策略（*待更新*）
2. **`02_modern_block_norm_ffn`** — 为什么全员转向 Pre-Norm `RMSNorm` + `SwiGLU` 门控前馈网络（*待更新*）
3. **`03_rope_and_long_context`** — 旋转位置编码（`RoPE`）复平面直觉与 `NTK / YaRN` 长上下文扩窗（*待更新*）
4. **`04_attention_mha_gqa_mla`** — KV Cache 显存墙突破：从 `MHA` → `GQA` → DeepSeek `MLA` 低秩联合压缩（*待更新*）
5. **`05_moe_architecture`** — 混合专家架构（`MoE`）：细粒度专家、共享专家与 `Aux-Loss-Free` 动态负载均衡（*待更新*）
