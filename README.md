# 🎓 人工智能顶会低算力高质量精选论文自学库 (62篇精读版)

> **面向消费级显卡（RTX 4090 24GB）深度定制 · 覆盖 ICLR 2025, NeurIPS 2024/2025, ICML, ACL 2024/2025 顶会前沿突破**

本项目收录了近几年人工智能与大模型领域最具**“科研品味”**的 62 篇顶会获奖与高分论文，专为**算力受限（只有一张或几张消费级显卡）**的学者、研究生及算法工程师设计。每篇论文均配有独立深度解析报告，涵盖痛点直觉、算法拆解、4090 复现指引、创新切入点及大厂面试真题。

---

## 🌟 核心特色与赛道划分

- **100% 低算力/零算力可行**：所有论文均可在单张 RTX 4090 或 CPU / 免费 API 上完成核心实验与原型验证，拒绝万卡军备竞赛。
- **7 大黄金前沿赛道**：
  1. 🤖 **智能体与自主决策 (AI Agents - 2024下半年~2025/2026 前沿新范式)**：
     - 彻底超越 2022-2023 早期粗糙的 Prompt 包装（如已成常识的 ReAct、Reflexion），直击当前顶会核心科研前沿：
     - **推理期搜索与扩展**：*Agent Q* (MCTS + 节点级 DPO), *Scaling Test-time Compute for Agents*, *AgentTTS* (自适应算力调度)
     - **过程奖励与步进验证**：*ToolPRMBench / Tool-PRM* (细粒度参数校验与中间剪枝)
     - **人机工效与接口革命**：*SWE-agent* (Agent-Computer Interface, ACI 范式)
     - **脑启发图谱长程记忆**：*HippoRAG* (海马体索引与个性化 PageRank)
     - **端侧超轻量视觉动作基座**：*ShowUI* (2B 参数 VLA，UI 视觉 Token 剪枝), *OS-Atlas* (千万级多平台动作底座)
     - **环境交互强化学习与策略演化**：*AgentGym* (AgentEvol 多轮自进化), *Agent-Pro* (策略级信念自更新)
     - **安全对抗与动态评测**：*InjecAgent* (间接提示词注入攻防), *Agent-as-a-Judge* (沙盒探针动态裁判)
  2. ⚡ **推理加速与显存优化** (KV Cache 压缩、投机采样、FlashAttention、AWQ 量化、H2O、Medusa)
  3. 🔬 **机制可解释性与表示工程** (表示工程 RepE、归纳头回路、真理几何轴、模型外科手术 ROME/MEMIT)
  4. 🎯 **轻量微调、对齐与损失设计** (DPO、SimPO、QLoRA、ORPO、KTO、对比解码)
  5. 📊 **诊断科学、理论与评测真实性** (涌现假象证明、黑盒污染检测、多 Agent 辩论仲裁)
  6. 🛒 **搜广推与生成式推荐** (gSASRec 校准、数据再生、生成式语义检索 TIGER、LightGCN)
  7. 💡 **数据质量、小模型极限与架构巧思** (教科书哲学 Phi 系列、SmolLM、ViT 寄存器补丁、BitNet 1.58-bit)
- **7 维全景精读**：痛点起源 / 架构算法推导 / 实验结论 / 4090 动手步骤 / 课题改进方向 / 秋招面试真题。
- **全格式双模支持**：本地已下载 62 篇 PDF 原文；线上导航盘与报告直链 arXiv 在线 PDF。

---

## 📂 项目结构

```text
├── index.html          # 【入口】全景交互式导航大盘（支持赛道过滤、多维检索、中英对照）
├── reports/            # 62 份独立的 HTML 深度精读学习报告
├── pdfs/               # 62 篇完整的原版论文 PDF 原文（本地离线阅读）
└── README.md           # 项目介绍与导航指南
```

---

## 🚀 线上预览

- **GitHub Pages 在线访问地址**：[https://1xiaosongshu.github.io/paper-study/](https://1xiaosongshu.github.io/paper-study/)
- 支持手机、平板与 PC 自适应浏览，随时随地查阅前沿论文与面试复习。

---

## 📚 2026 顶会 A 类论文 · 1362 篇全量精读复核（新增子站）

在原有 62 篇精读版之外，新增 **2026 年四大顶会 + ACL 全部 A 类论文**的逐篇全文精读与算力复核：

- **入口（在线）**：[https://1xiaosongshu.github.io/paper-study/conf2026/](https://1xiaosongshu.github.io/paper-study/conf2026/)
- 覆盖 ICLR / ICML / NeurIPS / CVPR / ACL 2026 共 **1362 篇**，每篇含五节结构：核心 idea / 动机与思考方式复盘 / 我们能学到什么 / 一张 RTX 4090（24GB）落地设想 / 复核结论。
- 复核结论分布：A 维持 940 · A·单卡边界 52 · B-大算力 228 · B-闭源API 68 · B-交叉学科 49 · B-人类专家 25。
- 子站文件：`conf2026/index.html`（可筛选/搜索的离线汇总页）、`conf2026/index.csv`（索引表）、`conf2026/report.md`（汇总报告）。
- 本地完整笔记（1362 份 md）：见工作区项目 `AI顶会论文精选_2025-2026/notes/structured/`。
