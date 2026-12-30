# 工作中控台

在一个窗口查看多个 Codex 聊天的任务状态、计时和待处理提醒。点击工人卡片就能打开对应聊天，用键盘或语音继续对话。支持主屏和副屏。

## 下载 Windows 版

**0.19.23.88** · Windows 10 / 11 x64 · 简体中文 · [查看最新发布](https://github.com/longbongtong/studio-panel-releases/releases/latest)

| 选择一个版本 | 适合谁 | 打开方法 |
| --- | --- | --- |
| **[下载安装版](https://github.com/longbongtong/studio-panel-releases/releases/download/v0.19.23.88/StudioPanel-0.19.23.88-win-x64-Setup.exe)** · 207 MB | 首次使用，推荐 | 双击安装，完成后从开始菜单打开「工作中控台」。 |
| **[下载免安装版](https://github.com/longbongtong/studio-panel-releases/releases/download/v0.19.23.88/StudioPanel-0.19.23.88-win-x64-Portable.zip)** · 200 MB | 想直接解压试用 | 解压到新文件夹，双击「工作中控台.exe」。请保留旁边的 `speech` 文件夹。 |

两个版本都包含离线听写模型和 Python 运行环境。下载无需登录 GitHub。GitHub 页面自动生成的 **Source code** 压缩包只包含此发布库的说明文件。

公开版使用原创机器人状态图标、铃铛提醒、提示音和完成徽章。

## 第一次使用

1. 确认电脑已有 .NET Framework 4.8 或更高版本。要查看任务或聊天，请安装并登录自己的 Codex 桌面应用。
2. 打开工作中控台，在主页顶部点选 1～8，设置要同时显示的聊天数量。
3. 点卡片打开聊天。点麦克风开始录音，点「转为文字」核对内容，再决定是否发送。转写在本机完成，发送的文字会提交给对应的 Codex 聊天。
4. 询问或授权提醒播完会自动收起。收起提醒不会提交答案，也不会接受或拒绝授权。打开对应聊天后可以查看处理。

这是独立开发的 Windows 辅助工具。使用聊天功能时，程序会读取当前 Windows 用户的本地 Codex 会话数据。天气和行情等功能需要联网。

## 更新与校验

安装新版前先保存草稿并退出中控台。此版安装程序未做代码签名。可以下载 [SHA-256 校验文件](https://github.com/longbongtong/studio-panel-releases/releases/download/v0.19.23.88/SHA256SUMS.txt) 比对文件是否完整。操作说明随软件提供，文件名为「使用指南.txt」。

## 组件与致谢

离线识别使用 **SenseVoiceSmall**，由阿里巴巴集团 FunAudioLLM / FunASR 团队开发。[原始模型](https://huggingface.co/FunAudioLLM/SenseVoiceSmall) · [模型许可与说明](https://github.com/QwenAudio/SenseVoice/blob/995f3f014d60436dd3f0272b1cad4daa6a46d35c/MODEL_LICENSE.md) · [sherpa-onnx 的 INT8 转换版](https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-int8-2024-07-17.tar.bz2)

随包提供 Python、sherpa-onnx 和 ONNX Runtime，许可说明见 `speech` 目录。
