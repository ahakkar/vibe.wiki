# RAG

RAG = Retrieval-Augmented Generation

Current version uses Chroma database for storing text.

The text is embedded into a dense vector (numeric values).

Similarly, when something is queried, the query text is embedded, 

and the most similiar entries to the query in the DB are returned.

Embedding model:
https://huggingface.co/TurkuNLP/sbert-cased-finnish-paraphrase


# Chat History

Chat history should be a real-time implementation where the assistant/LLM has the current conversations history available.
The way chat history will be implemented is still open.

# Context manager

Context manager stores summarization of conversations to a database. When the LLM is called relevant memories are searched from the database.
This can be implemented using mem0 or similar library/api. Mem0 can be used locally using ollama or with the api. Mem0 creates summarizations, stores memories and has a relevant memory search. The memories can be created from finnish language but need to be translated as they are stored in english.

Context manager could also be implemented without a memory manager library. Using a summarizator and a database (perhaps implemented with RAG) that has a search function. This way the local implementation would be simpler and more customizable.