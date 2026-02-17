# 🤖 Chinese LLM Router — OpenClaw Skill

Route your OpenClaw requests to 20+ Chinese AI models across 10 providers, with smart model selection and automatic fallback.

## 🧠 Supported Models

| Provider | Models |
|----------|--------|
| **DeepSeek** | V3.2, R1 (reasoning) |
| **Qwen** (Alibaba) | 3-Max, Thinking, Coder-Plus, Turbo |
| **GLM** (Zhipu AI) | 5, 4-Plus |
| **Kimi** (Moonshot) | K2.5, K2.5-Thinking |
| **Doubao** (ByteDance) | Seed 2.0 Pro/Lite/Mini |
| **MiniMax** | M2.5 |
| **Step** | 3.5 Flash |
| **Baichuan** | 4-Turbo |
| **Spark** (iFlytek) | v4.0 Ultra |
| **Hunyuan** (Tencent) | Turbo-S |

## 💰 Why Chinese Models?

- **Cost**: 10-50x cheaper than GPT-5 for comparable quality
- **Chinese language**: Native models handle Chinese text significantly better
- **Diversity**: Different models excel at different tasks
- **Speed**: Low latency from Asian servers

## ✨ Features

- Auto-selects the best model based on task type
- Fallback chain if primary model is down
- Cost estimation per request
- Works with any OpenClaw setup

## 🚀 Install

```bash
clawhub install @Xdd-xund/chinese-llm-router
```

## 📦 Structure

```
├── SKILL.md          # Skill definition & model configs
├── scripts/          # Router logic, model selection
└── references/       # Model comparison, pricing cheatsheet
```

## 🔗 Links

- [ClawHub](https://clawhub.ai/Xdd-xund/chinese-llm-router)
- [OpenClaw](https://openclaw.ai)

## 📄 License

MIT
