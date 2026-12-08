# Hi, I'm Bilidoger 👋

> Building offline-first, on-device AI applications for Android and Linux.

我关注**完全离线、隐私优先的端侧 AI**：语音识别、语音合成、本地大语言模型，
以及把这些能力真正做成可日常使用的移动端与桌面端应用。

## Currently

- Building **wrone**, an offline Ubuntu voice input method.
- Exploring on-device speech recognition and local LLM conversation in **naoacrtoc**.
- Making offline English learning practical in **Eama**.

## Featured projects

| 项目 | 简介 | 平台 | 技术栈 |
|---|---|---|---|
| [**wrone**](https://github.com/bilidoger-nicetomeetyou/wrone) | 离线语音输入法：聚焦输入框自动听写，IBus 直接提交，本地润色与朗读 | Ubuntu / GNOME Wayland | Rust · IBus · sherpa-onnx · llama.cpp · Kokoro |
| [**naoacrtoc**](https://github.com/bilidoger-nicetomeetyou/naoacrtoc) | 离线桌面宠物：麦克风 → 本地小模型对话 → 语音输出，不依赖系统 ASR/TTS | Android | Kotlin · Compose · llama.cpp · sherpa-onnx |
| [**Eama**](https://github.com/bilidoger-nicetomeetyou/Eama) | 离线英语学习应用：场景词库、朗读、收藏与对话小测都在本机完成 | Android | Kotlin · Jetpack Compose · sherpa-onnx |
| [**DisSleepyCat**](https://github.com/bilidoger-nicetomeetyou/DisSleepyCat) | Kotlin Multiplatform 项目，包含基于 EasyTier 的 Android 网络模块 | Android / Web / Server | Kotlin Multiplatform · Compose · EasyTier |
| [**qiku360**](https://github.com/bilidoger-nicetomeetyou/qiku360) | Android 工程脚手架，保留标准 Gradle 结构与构建配置 | Android | Kotlin · Gradle |

## What I care about

- **Offline by default** — 推理、识别、合成都在本机完成，不把语音或文本上传云端。
- **On-device AI** — 在手机和普通 Linux 桌面上跑通 ASR、TTS 与小型 LLM。
- **Privacy** — 密码框、终端等敏感上下文默认不录音；日志尽量脱敏。
- **Real usability** — 不只是 demo：安装、配置、模型管理、发布校验都要可用。

## Repository notes

- 模型权重不进入 git 历史。需要模型的仓库会在 README 中给出官方下载地址或
  离线导入方式。
- 各项目许可证不同，请以仓库内的 `LICENSE`、`LICENSES/` 和
  `THIRD_PARTY_NOTICES.md` 为准。
- Issues 与 Discussions 已开启，欢迎反馈问题和讨论使用场景。

## Elsewhere

- GitHub: [@bilidoger-nicetomeetyou](https://github.com/bilidoger-nicetomeetyou)
- 五个项目的完整索引见上方表格；也可以在主页将它们 Pin 到顶部。
