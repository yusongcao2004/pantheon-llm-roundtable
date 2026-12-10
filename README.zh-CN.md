# Pantheon

[English](README.md) · 简体中文 · [Deutsch](README.de.md)

一个 LLM 剧场。在 Telegram 群里提一个问题，几个模型会讨论几轮，然后由一个中立的声音总结它们在哪里达成了一致、在哪里没有。

Pantheon 把 GPT、DeepSeek、豆包（Doubao）和 Gemini 作为同一个聊天里的独立参与者来运行。不是只问一个模型然后相信它的回答，而是得到一场简短的结构化辩论，以及一份明确写出分歧的综合总结。

## 截图

一个真实 Telegram 群里的讨论（演示内容是中文）：

| 开始 | 各模型发言 | 综合总结 + 统计 |
|---|---|---|
| ![discussion start](screenshots/01_discussion_start.png) | ![four models](screenshots/02_four_models.png) | ![synthesis and stats](screenshots/03_synthesis_stats.png) |

## 一轮讨论怎么进行

- 在群里点名机器人，给它一个话题。
- 被点名的模型先发言，其他模型依次回应。
- 讨论的轮数有上限（故意设得很少，成本和有效信息都会很快下降）。
- 一个总结者给出中立的综合总结：共识、仍未解决的分歧，以及哪些是真正确立的、哪些只是断言的边界。
- 每次讨论结束时会报告这次讨论的 token 和缓存统计。

## 设计说明

- **Provider 适配器。** GPT、DeepSeek 和豆包都通过同一个 OpenAI 兼容适配器访问（它们通过 `base_url` 共用这种请求格式）；Gemini 有自己的适配器。新增一个 provider 只需要写一个小适配器，不用动讨论逻辑。
- **反谄媚。** 模型往往会附和最后发言的那一方。Pantheon 会推动参与者说出真实的分歧，而不是一边倒地附和，这样辩论才有用。
- **中立总结。** 总结受 prompt 约束，要保持中立，把共识和未解决的问题分开，并如实说明它能得出和不能得出什么结论。
- **有上限、注意成本。** 轮数有上限，prompt 保持简洁；每次讨论都会记录 token 和缓存用量。

## 安装

需要 Python 3.11+。

```bash
pip install -e .
```

配置和密钥来自环境变量 / 本地 `.env`（一个 Telegram bot token，以及每个启用的 provider 各一个 API key），参与者阵容则写在一个 YAML 配置里。具体的键见 `.env.example` 和配置文件。没有任何硬编码。

```bash
python -m pantheon
```

## 状态与局限

Alpha 阶段，个人项目。综合总结由模型生成，它是一场辩论的可读摘要，不是权威答案，并且会继承底层模型的偏见和错误。目的是让模型之间的分歧可见，而不是产出唯一的事实来源。

## 许可证

MIT。
