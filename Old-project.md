A bit of a TL;DR for the old project

https://github.com/COMP-SE-610-620/FiLos

# STT

* Wav2Vec2 with a Finnish model: Finnish-NLP/wav2vec2-large-uralic-voxpopuli-v2-finnish
* https://huggingface.co/Finnish-NLP/wav2vec2-large-uralic-voxpopuli-v2-finnish
* Size 1,3GB

# Sentence transformers

* SBERT is used: https://huggingface.co/TurkuNLP/sbert-cased-finnish-paraphrase 
* SBERT does semantic search to a predefined set of Q&A  https://www.sbert.net/examples/applications/semantic-search/README.html

Current impl does not learn or add new Q&A to the database. DB seems to be two JSON files, example of content:

Q:
```
{
    "question": "Kuka voi saada opintotukea?",
    "answer_id": 0
},
```

A:
```
{
   "answer_id": 0,
   "answer": "Voit saada opintotukea opintoihisi peruskoulun jälkeen. Opintotukea voidaan myöntää myös aikuisten perusopetukseen. Voit saada opintotukea, jos opiskelet päätoimisesti ja opintojen kokonaiskesto on vähintään 2 kuukautta, edistyt opinnoissasi riittävästi, sekä tarvitset taloudellista tukea. Voit saada opintotukea myös ulkomailla opiskeluun, jos opinnot vastaavat opintotukeen oikeuttavia opintoja Suomessa tai ne sisältyvät Suomessa suoritettaviin opintoihin."
},
````

Deepseek R1 tells about semantic search:

1. How it Works:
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
* Size: 145 MB
