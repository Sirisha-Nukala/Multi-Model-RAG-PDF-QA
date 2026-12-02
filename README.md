# Multi-Model RAG for PDF Question Answering

A Retrieval-Augmented Generation (RAG) notebook that retrieves relevant passages from PDF documents and compares answers generated using Groq and Google Gemini.

## Features
- PDF ingestion using PyPDFLoader
- Recursive text chunking (500 characters, 50-character overlap)
- Semantic embeddings using all-MiniLM-L6-v2
- Persistent ChromaDB vector store and cosine-similarity retrieval
- Context-grounded question answering with Groq and Gemini
- Baseline LLM answer without retrieval
- Multi-model answer combination and semantic similarity analysis

## Architecture

`PDFs → Text chunks → Sentence embeddings → ChromaDB → Top-k retrieval → LLM answers → Similarity analysis`

## Getting started
1. Open `RAG_PDF_QA.ipynb` in Google Colab.
2. Place PDFs you have permission to use in `MyDrive/RAG/pdfs` on Google Drive.
3. Run the notebook cells in order, mounting Drive when prompted.
4. Enter your own Groq and Google Gemini API keys when prompted. Never commit API keys.
5. Change the example question to query your own documents.

The notebook contains dependency installation cells. Alternatively, install dependencies with `pip install -r requirements.txt`.

## Limitations
- API access and supported model IDs depend on your provider account. Update model IDs if needed.
- Semantic similarity is not a measure of factual accuracy.
- The source PDFs and generated vector database are not included.
- This is a notebook prototype, not a deployed web application.
