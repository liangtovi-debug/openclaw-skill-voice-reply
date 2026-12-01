# TTS configuration examples

These examples use the OpenClaw 2026.10.4 schema. Find the active file with `openclaw config file`. Merge the fields for the requested change into its top-level `tts` object, preserving other settings and JSON5 comments. For older installations, check the schema shipped with that version before editing. [Official TTS configuration](https://docs.openclaw.ai/tools/tts/configuration)

## Speak eligible replies by default

Keep the configured provider and voice.

```json5
{ tts: { auto: "always" } }
```

## Use a Chinese Microsoft voice

This changes the provider and its voice while preserving the current automatic mode. Microsoft uses the online Edge service and needs no API key. For an English voice, use `en-US-MichelleNeural` and `en-US` together.

```json5
{
  tts: {
    provider: "microsoft",
    providers: {
      microsoft: {
        speakerVoice: "zh-CN-XiaoxiaoNeural",
        lang: "zh-CN",
      },
    },
  },
}
```

## Automatically speak after an incoming voice message

```json5
{ tts: { auto: "inbound" } }
```

## Automatically speak only marked replies

Keep the configured provider. In the actual reply, use a directive such as `[[tts:text]]会议改到三点。[[/tts:text]]` outside Markdown code. This example relies on the defaults `tts.modelOverrides.enabled: true` and `tts.modelOverrides.allowText: true`. Keep any explicit restrictions in place.

```json5
{ tts: { auto: "tagged" } }
```

## Use OpenAI as the default provider

Make `OPENAI_API_KEY` available to the gateway process. The `${...}` syntax in the config reads the environment variable. If relying on the provider’s environment fallback, the `apiKey` field can be omitted.

```json5
{
  tts: {
    provider: "openai",
    providers: {
      openai: {
        apiKey: "${OPENAI_API_KEY}",
        model: "gpt-4o-mini-tts",
        speakerVoice: "alloy",
      },
    },
  },
}
```

## Use ElevenLabs as the default provider

Make `ELEVENLABS_API_KEY` available to the gateway process. Set `speakerVoiceId` to a voice available to that account. The example uses the voice ID from the official OpenClaw configuration.

```json5
{
  tts: {
    provider: "elevenlabs",
    providers: {
      elevenlabs: {
        apiKey: "${ELEVENLABS_API_KEY}",
        modelId: "eleven_multilingual_v2",
        speakerVoiceId: "EXAVITQu4vr4xnSDxMaL",
      },
    },
  },
}
```

## Verify the result

Run `openclaw config validate` after editing. For a one-off delivery test, send `/tts audio 今天的会议改到三点。` in chat, then `/tts status` for the provider, last recorded attempt and fallback details. Use `/status` to see the active mode and configured voice when TTS is enabled. Test `inbound` with an incoming voice message and `tagged` with a marked assistant reply. Use `/tts chat default` to clear a current-chat override. [Commands and preference precedence](https://docs.openclaw.ai/tools/tts/commands)

If Microsoft returns HTTP 403, the online service refused the request. A valid configuration can still produce this error. Check the recorded provider error before changing voices or keys. If another configured provider is acceptable to the user, try the same text with that provider. [Microsoft service notes](https://docs.openclaw.ai/tools/tts/quickstart)
