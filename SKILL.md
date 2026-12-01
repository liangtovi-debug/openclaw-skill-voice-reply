---
name: voice-reply
description: Handle spoken replies with OpenClaw’s native text-to-speech. Use for requests such as 读出来、发语音、语音回复、播报、朗读、切换音色, for speaking in the current chat, or for changing default voices and automatic replies.
metadata: { "openclaw": { "emoji": "🔊", "homepage": "https://github.com/liangtovi-debug/openclaw-skill-voice-reply" } }
---

# Voice Reply

## Speak once

For “读出来” or “把这段转成语音”, call the built-in `tts` tool with the actual text to speak. Resolve “刚才那句” to the sentence the user referred to; preserve its wording. Include `channel` only when the current delivery channel is known and needs a format hint. For example, if the user asks to read a reminder, the whole tool input can be:

```json
{ "text": "今天的会议改到三点。" }
```

On success OpenClaw delivers the audio. Follow the tool’s reply instructions and avoid sending a duplicate attachment or transcript. If the tool is unavailable, give the user a ready-to-send `/tts audio` command containing the requested text. A user can also send `/tts latest` directly when the entire preceding assistant reply is the target. If the tool fails, report its error. To diagnose a failed chat command, check `/tts status` after the attempt. Keep automatic speech settings intact for a one-off request.

## Control speech in this chat

For “这次对话都用语音”, give the user `/tts chat on` to send as its own message. Use `/tts chat off` to mute this chat and `/tts chat default` to clear its override. Giving a command to the user does not apply it. Reserve `/tts on` and `/tts off` for an explicit change to the saved local preference, which can affect other chats.

`inbound` (reply to voice with voice) and `tagged` (only marked replies) are automatic modes in the configuration. On OpenClaw 2026.10.4 the chat switch exposes on, off and default. For a conditional request limited to one chat, explain that limit and offer one-off speech within the chat. Change the default only if the user wants the broader scope.

## Set a lasting default or change the voice

Read [the configuration examples](references/config-examples.md) when the user asks for a persistent change. Merge only the requested fields in the active config’s top-level `tts` object. Preserve comments, unrelated settings and any existing provider credentials. A voice-only request leaves the automatic mode as it was.

Keep a working provider unless the user requests a different provider or one of its voices. For “以后用晓晓”, select Microsoft and set the Chinese voice and language together. Microsoft provides key-free online voices, including `zh-CN-XiaoxiaoNeural` for Chinese and `en-US-MichelleNeural` for English. For OpenAI or ElevenLabs, the corresponding API key must be available to the OpenClaw process. If the requested provider lacks credentials, explain what is missing and offer Microsoft as an alternative.

Validate saved configuration with `openclaw config validate`. If the user still hears the old voice or gets unexpected audio, use `/status` to inspect the active mode and configured voice when TTS is enabled. Use `/tts status` for the provider and the last recorded fallback. A saved local preference or current-chat override can take precedence over the configured default.

## Mark one automatic reply for speech

In `tagged` mode, put an actual directive in the reply. Use a spoken text block when the audio should differ from the visible text, for example when the visible reply contains a table. Emit the directive outside Markdown code fences and inline code when generating the real reply.

```text
明细见上表。
[[tts:text]]今天有两场会议，分别在十点和下午三点。[[/tts:text]]
```

Keep the selected provider for per-reply speech. A provider override such as `provider=openai` requires `tts.modelOverrides.allowProvider`; respect the configured override policy. Automatic TTS normally skips replies that already contain structured media. Use the one-off tool if the user explicitly wants a separate spoken attachment. [Official commands and directives](https://docs.openclaw.ai/tools/tts/commands)
