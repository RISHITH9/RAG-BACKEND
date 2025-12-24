\# RAG Backend 



This repository contains a backend pipeline for Retrieval Augmented Generation (RAG) over PDF documents. The code focuses on preparing the data and retrieving relevant text chunks that can be passed to any LLM for answer generation.

\## What this project does



\## Overview



\- Reads one or more PDF files from a local data/ folder.

\- Uses a text splitter to create overlapping chunks from the PDF pages.

\- Generates vector embeddings for each chunk and stores them in a ChromaDB collection.

\- Exposes a RAGRetriever class that:

&nbsp; - Creates embeddings for a user query,

&nbsp; - Searches the Chroma collection,

&nbsp; - Returns the top‑k matching chunks along with metadata (page, file name, similarity score).



The idea is that another script or UI can take these retrieved chunks and pass them to an LLM to generate the final answer.



\## Project structure



\- ingest.py – loads PDFs, chunks text, generates embeddings, and builds the vector store.

\- retriever.py – contains VectorStore, EmbeddingManager, and RAGRetriever classes.

\- requirements.txt – Python dependencies for this project.

\- `data/ – folder where I keep the source PDFs (not committed if they are large or private).



\## What I learned



\- How RAG breaks into three main steps: ingestion, retrieval, and generation.

\- How to use embeddings and a vector database (Chroma) to search PDFs semantically instead of with plain keywords.

\- How important chunk size and overlap are for getting useful search results.

\- That the model will give similar answers if I don’t guide it with a good prompt, even when retrieval is correct.



\## Challenges I faced



\- At first, my retriever was always returning \[].  

&nbsp; Later I found out that:

&nbsp; - I was mixing up distance and similarity scores,

&nbsp; - I had to debug the raw collection.query output to see what Chroma was actually returning.

\- My questions like “What is LLM?” and “What is importance of LLM?” were giving almost the same answer.  

&nbsp; This taught me that:

&nbsp; - Retrieval can still be correct while generation feels wrong,

&nbsp; - The prompt for the LLM needs to clearly say whether I want a definition, advantages, or use‑cases.







