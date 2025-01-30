# Piper

* Supports Finnish
* Claims to be optimized for Raspberry Pi 4
* Finnish voice sounds decent but not perfect
* Link: https://github.com/rhasspy/piper

# MMS Finnish TTS

Size: 145MB

This model is part of Facebook's [Massively Multilingual Speech](https://arxiv.org/abs/2305.13516) project, aiming to provide speech technology across a diverse range of languages. You can find more details about the supported languages and their ISO 639-3 codes in the [MMS Language Coverage Overview](https://dl.fbaipublicfiles.com/mms/misc/language_coverage_mms.html), and see all MMS-TTS checkpoints on the Hugging Face Hub: [facebook/mms-tts](https://huggingface.co/models?sort=trending&search=facebook%2Fmms-tts).

* https://huggingface.co/facebook/mms-tts-fin

# Streaming speed

Deepseek R1 generated answer, while prompting what output speed is required from an LLM for realtime TTS:

![token input requirement for realtime TTS streaming](https://hakkarainen.kuvat.fi/kuvat/2025/temp/vibe/tts_speed.png?img=full)

## TTS "Consumption" Rate:
Most TTS systems synthesize speech at ~10–20 tokens/sec (1 token ≈ 1–2 syllables). For example:
* Human speech: ~120–200 words/minute ≈ 2–4 words/sec ≈ 4–8 tokens/sec (assuming 2 tokens/word).
* TTS engines (like Piper, Coqui-TTS) can process faster than real-time, but streaming requires synchronization with LLM output.


