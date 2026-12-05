# API Facts

Last reviewed: 2026-08-07

Use this file as a compact factual baseline. If a task depends on exact request fields, pricing, model availability, or provider limits, verify against official Qwen-Omni and HeyGen documentation before coding or running paid requests.

## Qwen-Omni Voice Clone

Official docs:

- https://help.aliyun.com/zh/model-studio/qwen-omni-voice-cloning
- https://help.aliyun.com/zh/model-studio/qwen-omni

Workflow facts used by this skill:

- Use `POST https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/api/v1/services/audio/tts/customization` for Beijing, or the matching Singapore workspace endpoint. Authenticate with `Authorization: Bearer $DASHSCOPE_API_KEY`.
- Create voices with `model: qwen-voice-enrollment`, `input.action: create`, `target_model`, `preferred_name`, and `audio.data` as a data URL. The returned `output.voice` is the value to pass as `audio.voice`.
- The clone's `target_model` must exactly match the Qwen-Omni model used to synthesize narration. Supported non-realtime choices include `qwen3.5-omni-plus` and `qwen3.5-omni-flash`; prefer `qwen3.5-omni-plus` for this workflow unless the user specifies otherwise.
- List existing voices using the same endpoint with `input.action: list` before creating another one. Store only the voice name and target model, never keys or temporary URLs.
- Generate narration through the workspace OpenAI-compatible endpoint, `/compatible-mode/v1/chat/completions`, with `modalities: ["text", "audio"]`, an `audio` object containing `voice` and requested format, and the matching model. Decode the returned audio payload before writing the narration file.
- Source voice audio must be MP3, M4A, or 16-bit WAV; 10–20 seconds is recommended and 60 seconds is the maximum. It must be under 10 MB, mono, at least 24 kHz, and contain clear single-speaker speech without music, noise, or other voices.
- The documented account limit is 1,000 voices. A voice unused for one year may be automatically deleted.

Recommended production behavior:

- Keep source audio clean: single speaker, no music, no heavy reverb, no unstable volume.
- Generate a short test before producing long narration.
- Keep a stable Qwen voice name and matching `target_model` per speaker when reuse is intended.
- Do not store API keys, Authorization headers, or temporary download URLs in state files.

## HeyGen Image-to-Video and Assets

Official docs:

- https://developers.heygen.com/image-to-video
- https://developers.heygen.com/assets
- https://developers.heygen.com/docs/pricing

Workflow facts used by this skill:

- Assets can be uploaded through the HeyGen Assets API.
- Image-to-Video can be driven by an uploaded image asset and a custom uploaded audio asset.
- Use `audio_asset_id` when the narration is generated outside HeyGen.
- Do not use HeyGen `script + voice_id` when the intended voice is Qwen-Omni-cloned narration, unless the user explicitly changes strategy.
- Normal asset uploads have a size limit; large files may need a direct-upload or provider-specific large-file flow.
- Video jobs should be polled by `video_id`; a timeout is not the same as a failed job.

Recommended production behavior:

- Generate a 15-second preview first, usually at lower resolution.
- Generate full 1080p only after explicit preview approval.
- Download finished videos immediately enough to avoid expired links.
- Decode-check the full MP4 after download; do not rely only on file size or the first few seconds.

## Pricing And Availability

- Do not hard-code historical prices in automation.
- Before large batches, ask the user to confirm current Qwen-Omni and HeyGen pricing, account limits, and quota.
- Treat network calls to Qwen-Omni or HeyGen as paid or potentially billable external actions unless the user says otherwise.
