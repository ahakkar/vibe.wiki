# RAG

RAG = Retrieval-Augmented Generation

Current version uses Chroma database for storing text.

The text is embedded into a dense vector (numeric values).

Similarly, when something is queried, the query text is embedded, 

and the most similiar entries to the query in the DB are returned.

Embedding model:
https://huggingface.co/TurkuNLP/sbert-cased-finnish-paraphrase

