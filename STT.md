Offline solutions should be considered first.

# Wav2Vec2 trained with Finnish

Works offline.

## About

Wav2Vec2 is a speech model that accepts a float array corresponding to the raw waveform of the speech signal.
Wav2Vec2 model was trained using connectionist temporal classification (CTC) so the model output has to be decoded using [Wav2Vec2CTCTokenizer](https://huggingface.co/docs/transformers/v4.48.0/en/model_doc/wav2vec2#transformers.Wav2Vec2CTCTokenizer).

* Could support audio streams and binary (no need for an on disk .wav file)
* Can be used with Python

## Problem

* Could take significant amount of ram, depending on model used, 1GB+ ? 
* Could be too heavy to run on raspberry pi, needs research/testing
-> Quantize model to be smaller and less accurate? ONNX? 

## Comparison metrics

* Lower WER is better: Aim for models with the lowest DEV and TEST WER.
* More labeled data helps: Models trained on more hours of labeled data generally perform better.
* Test WER is critical: It reflects real-world performance, so prioritize this metric when comparing

## Links

* Pretrained models by Aalto speech research: https://github.com/aalto-speech/colloquial-Finnish-wav2vec2
* https://arxiv.org/abs/2006.11477
* https://huggingface.co/docs/transformers/model_doc/wav2vec2
* https://onnx.ai

# Vosk

Works offline.

## Blocking problem

* Doesn't seem to support Finnish natively
* Apparently no modules with Finnish support available 

## Potential solution

**Could take weeks/months?!**
* Beginner: ~3–6 months (learning Kaldi, debugging, iterations).
* Experienced: ~1–2 months (with prior Kaldi/ASR experience).

* Train a Finnish module with Kaldi-ASR for Vosk: https://github.com/kaldi-asr/kaldi
* Could use Mozilla common voice as source material: https://huggingface.co/datasets/mozilla-foundation/common_voice_13_0

# Whisper.cpp

Port of OpenAI's Whisper model in C/C++

## Mem usage

```
Model	Disk	Mem
tiny	75 MiB	~273 MB
base	142 MiB	~388 MB
small	466 MiB	~852 MB
medium	1.5 GiB	~2.1 GB
large	2.9 GiB	~3.9 GB
```
## Links 

* Project: https://github.com/ggerganov/whisper.cpp
* Models: https://huggingface.co/collections/Finnish-NLP/finnish-whisper-speech-recognition-659951014487b430c25a9b6f

* https://github.com/ggerganov/whisper.cpp/discussions/166

# Faster-whisper

* https://github.com/SYSTRAN/faster-whisper
* https://www.youtube.com/watch?v=Mfbei9I8qQc
* https://www.youtube.com/watch?v=3yLFWpKKbe8

# WhisperLive

* https://github.com/collabora/WhisperLive

# Rhino

* STT with built in intent detection
* No Finnish support, but could implement one with big stack of money

https://github.com/Picovoice/rhino