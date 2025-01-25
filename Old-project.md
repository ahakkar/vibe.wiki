A bit of a TL;DR for the old project

https://github.com/COMP-SE-610-620/FiLos

# STT

* Wav2Vec2 with a Finnish model

# LLM 

Current impl does not learn or add new Q&A to the database

* SBERT https://huggingface.co/TurkuNLP/sbert-cased-finnish-paraphrase 
* SBERT does semantic search to a predefined set of Q&A  https://www.sbert.net/examples/applications/semantic-search/README.html

1. How It Works:
* Encode all predefined questions into embeddings (vectors) using SBERT.
* Encode the user’s query into an embedding.
* Use cosine similarity or a nearest-neighbor search (e.g., FAISS) to find the closest-matching predefined question.
* Return the corresponding answer.

2. Strengths:
* Handles paraphrasing and variations of questions (e.g., "What’s the weather?" vs. "Will it rain today?").
* Works offline and is lightweight compared to LLMs.

3. Limitations:
* Limited to the predefined Q/A pairs (fails on unseen intents).
* Doesn’t explicitly classify intent; it retrieves answers based on similarity.

# TTS

This model is part of Facebook's [Massively Multilingual Speech](https://arxiv.org/abs/2305.13516) project, aiming to provide speech technology across a diverse range of languages. You can find more details about the supported languages and their ISO 639-3 codes in the [MMS Language Coverage Overview](https://dl.fbaipublicfiles.com/mms/misc/language_coverage_mms.html), and see all MMS-TTS checkpoints on the Hugging Face Hub: [facebook/mms-tts](https://huggingface.co/models?sort=trending&search=facebook%2Fmms-tts).

* https://huggingface.co/facebook/mms-tts-fin
