Offline solutions should be considered first.

# [Benchmarking results](https://github.com/ahakkar/vibe/tree/main/doc/benchmark_results)

To gain a better understanding of the performance of different STT options in the application context, benchmarking was conducted on transcription accuracy and resource usage. This was done by running different models on 18 audio files from the Aalto Finnish Parliament ASR Corpus and comparing them to a ground truth text. The speakers were 50/50 women and men. The benchmarking was performed on a mid-end gaming PC.

In the application context of feeding the STT result to a LLM, the punctuation, capitalization and sentence structure are not important; only the correctness of the transcribed words. Because of this, metrics like WER and CER that measure the accuracy of the system by comparing the recognized output to a reference (ground truth) text by absolute similarity were found to be problematic, since they are thrown off by differences in capitalization, spacing and punctuation. Because of this, a normalization was applied for both the resulting transcripts and ground truth text. The BLEU metric was also added to better assess the sentence as a whole and put less emphasis on small differences.

The results are far from conclusive and should be critically examined, especially the hardware usage as that was not isolated to the model usage and there could be also be inaccuracy from the used methods. Nevertheless, the results can serve to highlight the difference in inference time and translation accuracy between different models. **The whisper.cpp with the tiny Finnish model was the fastest, but Wav2Vec2 was not far behind and provided better translation accuracy in the Finnish context.**

_If you want in-depth analysis of the results, use a LLM._

Further benchmarking and script refining could be done to test the impact of:
   - ONNX models
   - model quantization
   - more efficient ways of running models than pipeline
   - better ways of measuring hardware usage


https://www.openslr.org/12

https://www.kielipankki.fi/corpora/fi-parliament-asr/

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