# 🔊 Voice Reply for OpenClaw

用中文告诉 OpenClaw 什么时候朗读、读哪段文字，以及以后用什么声音。语音由 OpenClaw 内置的 TTS 生成。下面的命令和配置以 OpenClaw 2026.10.4 为准。

## 安装并试读

在终端从本仓库安装。ClawHub 上的 `voice-reply` 是另一个项目。

```sh
openclaw skills install git:liangtovi-debug/openclaw-skill-voice-reply --as voice-reply
openclaw skills info voice-reply
```

打开一个新对话，发送“请读出来：今天的会议改到三点”。也可以在聊天输入框单独发送 `/tts audio 今天的会议改到三点`，试读一次。成功后会收到语音消息或音频附件，具体形式取决于聊天渠道。

## 选择语音回复的范围

| 你想要什么 | 怎么做 |
| --- | --- |
| 只听刚才的回答 | 发送 `/tts latest` |
| 这个对话一直用语音回复 | 发送 `/tts chat on` |
| 只让这个对话静音 | 发送 `/tts chat off` |
| 让这个对话重新跟随原来的设置 | 发送 `/tts chat default` |
| 开启或关闭本机保存的语音偏好 | 发送 `/tts on` 或 `/tts off` |
| 以后只在收到语音时回复语音 | 在配置中设置 `tts.auto` 为 `"inbound"` |
| 以后只朗读带语音标记的回复 | 在配置中设置 `tts.auto` 为 `"tagged"` |

用 `/tts status` 查看当前提供商和最近记录的合成结果。启用语音后，`/status` 还能显示当前模式、模型和音色。聊天命令需要由有权限的用户发送。若命令能生成音频，而自然语言试读用不了，请检查当前智能体的工具权限是否包含 `tts`。[官方语音工具说明](https://docs.openclaw.ai/tools/tts/api)

## 选择声音

可以沿用已配置的提供商。Microsoft（Edge 在线语音）免 API 密钥，中文可选晓晓 `zh-CN-XiaoxiaoNeural`，英文可选 `en-US-MichelleNeural`。OpenAI 和 ElevenLabs 使用各自的 API 密钥。

要长期换音色或调整自动朗读条件，请参照[配置示例](references/config-examples.md)。智能体如何处理单次朗读、聊天命令和逐条语音标记，见[技能说明](SKILL.md)。
