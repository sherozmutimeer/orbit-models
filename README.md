# Orbit model assets

Public download mirror for the Orbit Android app's on-device models.
**This repo contains no Orbit source code** — only a CI workflow that
assembles third-party model files from their pinned upstream releases
and publishes them as GitHub release assets, so the app can download
them unauthenticated (Range resume, SHA-256 verified in-app).

## Assets

- `orbit-brain.gguf` — Qwen2.5-1.5B-Instruct GGUF Q4_K_M (Apache-2.0),
  1,117,320,736 bytes, SHA-256
  `6a1a2eb6d15622bf3c96857206351ba97e1af16c30d7a74ee38970e434e9407e`.
  Upstream: https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF
  (the app tries upstream first, this mirror second).
- `orbit-voicepack.zip` — offline voice pack assembled in CI from
  k2-fsa/sherpa-onnx pinned archives:
  streaming Zipformer EN ASR (Apache-2.0), Piper EN voice
  `en_US-joe-medium` (CC0 voice dataset), Piper UR voice
  `ur_PK-fasih-medium`, KWS Zipformer gigaspeech wake model
  (Apache-2.0). See `LICENSES.txt` inside the pack.

## Why public

The app has no GitHub credentials. Release assets of a private repo
return HTTP 404 to it, which broke model downloads. These are
third-party open-license models, so they are mirrored publicly;
Orbit's own code stays in its private repo.
