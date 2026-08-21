\# RAG Chatbot



A Retrieval-Augmented Generation (RAG) chatbot that answers questions grounded in a custom knowledge base, built from scratch.



\## How it works

1\. Loads a text document and splits it into chunks

2\. Converts chunks into embeddings using a local Hugging Face model (all-MiniLM-L6-v2)

3\. Stores embeddings in a Chroma vector database

4\. Retrieves the most relevant chunks for a given question

5\. Generates a grounded answer using Groq's LLM API, instructed to only use retrieved information



\## Tools

Python, LangChain, ChromaDB, Hugging Face Sentence Transformers, Groq API



\## Notes

The system correctly responds "I don't know" when a question isn't covered by the knowledge base, avoiding hallucinated answers.

Agent Created 

1. Receives a question
2. Decides which capability it needs (search its knowledge, or do math)
3. Acts by calling the right tool
4. Responds with a grounded, accurate answer