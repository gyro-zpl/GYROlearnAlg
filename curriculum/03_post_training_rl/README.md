# 模块三：后训练与强化学习篇（`03_post_training_rl`）

[⬅️ 返回仓库首页](../../README.md) · [🗺️ 完整学习路线图](../../ROADMAP.md)

本模块是大模型从“续写底座”进化为“听懂指令、慢思考与自我纠错专家”的核心战场，按算法代际演进编排：

1. **`01_sft_and_loss_masking`** — 全参数 SFT（监督微调）、Chat Template 控制符与多轮对话 Prompt Loss Masking（*待更新*）
2. **`02_rlhf_ppo_vs_dpo`** — 人类偏好对齐演进：从 `Reward Model + PPO (GAE)` 到无奖励模型的离线 `DPO`（*待更新*）
3. ✅ **[`03_grpo_rlvr`](./03_grpo_rlvr/README.md)** — **可验证奖励强化学习（RLVR）与 `GRPO` 精解**（含 [可秒跑实验 Notebook](./03_grpo_rlvr/grpo_quickstart.ipynb)）
4. **`04_grpo_variants_dapo_drgrpo`** — GRPO 工业级进阶：长度作弊漏洞修复（`Dr.GRPO`）、解耦裁剪 `Clip-Higher` 与动态筛题（`DAPO`）（*待更新*）
