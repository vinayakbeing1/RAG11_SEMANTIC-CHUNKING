[READ (4).md](https://github.com/user-attachments/files/29936161/READ.4.md)

# RAG11 - Semantic Chunking

## Overview

This project demonstrates **Semantic Chunking** for Retrieval-Augmented Generation (RAG).

Unlike fixed-size chunking, semantic chunking groups sentences based on semantic similarity using embeddings. This preserves contextual meaning, resulting in higher-quality retrieval and more accurate responses from Large Language Models (LLMs).

---

## Features

- Semantic document chunking
- OpenAI Embeddings
- FAISS Vector Store
- LangChain Retrieval
- Context Retrieval
- Question Answering Pipeline

---

## Project Structure

```
RAG11_SEMANTIC_CHUNKING/
│
├── notebook.ipynb
├── helper_functions.py
├── requirements.txt
├── README.md
├── .gitignore
└── .env
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/yourusername/RAG11_SEMANTIC_CHUNKING.git
cd RAG11_SEMANTIC_CHUNKING
```

Create a virtual environment

```bash
python -m venv venv
```

Activate it

Windows

```bash
venv\Scripts\activate
```

Linux / macOS

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Create a `.env` file.

```text
OPENAI_API_KEY=your_openai_api_key
```

---

## Technologies Used

- Python
- LangChain
- OpenAI
- FAISS
- Semantic Chunker
- NumPy
- Jupyter Notebook

---

## Workflow

```
Document
      │
Semantic Chunking
      │
Embeddings
      │
FAISS
      │
Retriever
      │
Relevant Context
      │
LLM
      │
Answer
```

---

## Future Improvements

- Hybrid Search
- Contextual Compression
- MultiQuery Retriever
- Parent Document Retriever
- Reranking
- Metadata Filtering

---

## Author

VINAYAK
