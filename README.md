# VoiceBridge Model Packs

Pre-built language pack ZIPs for the [VoiceBridge](https://github.com/nik-srivastava/voicebridge) app.

Each release asset is a ZIP containing:
- Whisper tiny ONNX models (STT)
- OPUS-MT ONNX models for the language pair (NMT, both directions)
- Piper voice ONNX models (TTS, where available)

Packs are built automatically via GitHub Actions in the main repo and uploaded here.
The app downloads packs directly from these release assets — no server needed.

## Attribution
Translation models by Helsinki-NLP / OPUS-MT, licensed CC-BY 4.0.
