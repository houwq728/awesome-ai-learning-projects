# Awesome AI Learning Projects

一份面向入门到进阶的 AI 学习项目清单，重点收集 GitHub 上相对热门、适合阅读源码和动手复现的开源项目。

## LLM

| 项目 | 学习重点 |
|---|---|
| [LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | 从 tokenizer、attention 到 GPT 预训练和微调 |
| [MiniMind](https://github.com/jingyaogong/minimind) | 中文小 LLM，从 0 训练 64M 参数模型，覆盖预训练和 SFT |
| [nanoGPT](https://github.com/karpathy/nanoGPT) | GPT 训练循环、小模型训练、文本生成和微调 |
| [minGPT](https://github.com/karpathy/minGPT) | 教学版 GPT 架构实现，更适合先读源码理解 Transformer |
| [llm-course](https://github.com/mlabonne/llm-course) | LLM 学习路线、微调、量化、RAG 和 notebook 实验 |

## VLM

| 项目 | 学习重点 |
|---|---|
| [pytorch-paligemma](https://github.com/hkproj/pytorch-paligemma) | 从零写 PaliGemma 风格 VLM，理解视觉编码器和语言模型连接方式 |
| [OpenAI-CLIP](https://github.com/moein-shariatnia/OpenAI-CLIP) | 简洁 CLIP 实现，学习图文对比学习和 image-text embedding |
| [train-CLIP](https://github.com/Zasder3/train-CLIP) | 从零训练 CLIP，理解数据、loss、训练流程 |

## Diffusion

| 项目 | 学习重点 |
|---|---|
| [denoising-diffusion-pytorch](https://github.com/lucidrains/denoising-diffusion-pytorch) | DDPM PyTorch 实现，学习噪声预测、采样和 U-Net 结构 |
| [minDiffusion](https://github.com/cloneofsimo/minDiffusion) | 极简 DDPM，适合第一遍理解加噪、去噪和采样过程 |
| [tiny-diffusion](https://github.com/tanelp/tiny-diffusion) | 2D toy diffusion，用最小场景理解扩散模型本质 |

## RL / Alignment

| 项目 | 学习重点 |
|---|---|
| [reasoning-from-scratch](https://github.com/rasbt/reasoning-from-scratch) | 从零实现 reasoning LLM，学习现代推理训练思路 |
| [GRPO-Zero](https://github.com/policy-gradient/GRPO-Zero) | 从零实现 DeepSeek-R1 风格 GRPO |
| [hands-on-modern-rl](https://github.com/walkinglabs/hands-on-modern-rl) | 现代 RL、LLM alignment、RLVR、agentic RL 学习课程 |
| [HALOs](https://github.com/ContextualAI/HALOs) | DPO、KTO、PPO、ORPO 等对齐 loss 的实现和对比 |
| [build_MiniLLM_from_scratch](https://github.com/Tongjilibo/build_MiniLLM_from_scratch) | MiniLLM 预训练、SFT、DPO，适合学习完整小模型后训练链路 |
| [PPO-PyTorch](https://github.com/nikhilbarhate99/PPO-PyTorch) | 极简 PPO 实现，理解 clipped objective 和 policy optimization |
| [PPO-for-Beginners](https://github.com/ericyangyu/PPO-for-Beginners) | 面向初学者的 PPO from scratch，适合先跑通再读算法 |

## Infra

| 项目 | 学习重点 |
|---|---|
| [nano-vllm](https://github.com/GeeeekExplorer/nano-vllm) | 小 vLLM，学习 KV cache、paged attention、scheduler、batching |
| [MinivLLM](https://github.com/Wenyueh/MinivLLM) | 更小的 vLLM 复刻，适合读源码理解推理服务核心流程 |

## Agent

| 项目 | 学习重点 |
|---|---|
| [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 从 0 搭 Claude Code-like agent，理解 tool loop、文件操作、命令执行 |
| [ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners) | Agent 入门课程，学习工具调用、多步任务、agent workflow |
| [MiniCode](https://github.com/LiuMengxuan04/MiniCode) | 轻量 terminal coding assistant，学习 TUI、工具循环、coding agent 架构 |
| [easy-agent](https://github.com/ConardLi/easy-agent) | 复刻 Claude Code 核心机制，适合理解 coding agent 的最小闭环 |
| [Whiteboard AI Tutor](https://github.com/molly554/whiteboard-ai-tutor) | 学习 JSON 绘图协议、流式回放与可视化输出评测；公开课程回放免费，新生成需 API Key。 |
