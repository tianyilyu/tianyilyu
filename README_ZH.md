[English](README.md) | [简体中文](README_ZH.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Tianyi Lyu（吕天一）— 大模型预训练数据 · 训练动力学 · Agent 工具 — 香港 · HKU MDASC" width="840">
</picture>

英文名 Alex，香港大学数据科学硕士在读，本科读的是金融科技，后来一路写进了大模型预训练数据和系统里。比起堆指标，我更在意大规模训练里什么真正经得起验证，平时也顺手造些能省掉重复劳动的小工具。

### 开源项目

- **[antigravity-codex-deck](https://github.com/tianyilyu/antigravity-codex-deck)** — 起因很简单：想让 Gemini 专注架构规划和最终验收，让 Codex 在侧边栏真刀真枪改多文件、跑测试，同时绕开 180 秒 MCP 超时限制。做成了零 Node 依赖的 MCP App，支持三档推理预算锁与多路中继切换。
- **[cv-attest](https://github.com/tianyilyu/cv-attest)** — 因为手工填各家网申表单实在枯燥，而放任大模型自由发挥改简历又太危险。这个 CLI 把所有字段死死锚定在带 SHA-256 校验的个人事实源上，配合 Playwright 解析表单、人工确认闸门和回读存证，让每次提交都有据可查。

### 技术报告与经历

参与开源模型 [*InfiX-V1: New Progressive Training Paradigm towards Cost-Efficient Frontier Intelligence*](https://arxiv.org/abs/2611.41324)（209B/A14B MoE · 13.36T tokens · [模型权重](https://huggingface.co/InfiX-ai/InfiX-V1-base)），主要负责预训练语料治理与训练诊断部分。

- **InfiX.ai** · 2026.05–2026.11 — 预训练全链路数据（多模态 OCR 与去重、数学语料治理、基于执行验证的代码合成）与 Megatron-LM 逐文档离线梯度扫描。
- **小红书 · hi-lab** · 2026.02–2026.05 — 面向 343B MoE 的 SGLang 流水线并行与双路径 FP8 量化、确定性推理验证，以及预训练数据与评测血缘追踪。
- **腾讯 · TEG** · 2025.08–2026.02 — 面向云上运维的 `stdio` MCP 服务与基于 `tRPC-Go` 的 ReAct 故障诊断智能体。

### 找到我

[个人主页](https://tianyilyu.github.io) · [LinkedIn](https://www.linkedin.com/in/tianyi-lyu-32abb82a0) · [邮箱](mailto:Alextianyi2004@outlook.com)
