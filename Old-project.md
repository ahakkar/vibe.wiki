A bit of a TL;DR for that

https://github.com/COMP-SE-610-620/FiLos

Does not learn or add new Q&A to the database

* STT: Wav2Vec2 with a Finnish model
* LLM: SBERT https://huggingface.co/TurkuNLP/sbert-cased-finnish-paraphrase 
* TTS: https://huggingface.co/facebook/mms-tts-fin

# STT

# LLM 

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
