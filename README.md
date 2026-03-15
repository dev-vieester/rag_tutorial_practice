RAG PROJECT

A local Retrieval-Augmented Generation (RAG) pipeline that lets you query your own documents — PDFs, text files, and CSVs — using natural language, powered by Claude.

---

## Overview

This project builds a full RAG pipeline from scratch:

1. **Document ingestion** — loads PDF, TXT, and CSV files from local directories
2. **Chunking** — splits documents into overlapping chunks for better retrieval coverage
3. **Embedding** — generates vector embeddings using `all-MiniLM-L6-v2` (via SentenceTransformers)
4. **Vector storage** — stores and indexes embeddings in a persistent ChromaDB collection
5. **Retrieval** — finds the most semantically relevant chunks for a given query using cosine similarity
6. **Generation** — passes retrieved context to Claude (`claude-sonnet-4-6`) via LangChain to produce a grounded answer

---

## Tech Stack

| Component | Library |
|---|---|
| Document loading | `langchain-community` (PyMuPDF, TextLoader, CSVLoader) |
| Text splitting | `langchain-text-splitters` |
| Embeddings | `sentence-transformers` |
| Vector store | `chromadb` |
| LLM | `anthropic` via `langchain` |
| Environment | `python-dotenv` |

---

## Project Structure

```
├── data/
│   ├── pdf_files/          # Place your PDF documents here
│   ├── text_files/         # Place your .txt files here
│   ├── csv_files/          # Place your .csv files here
│   └── vector_store/       # ChromaDB persists here (auto-created)
├── notebook.ipynb          # Main pipeline notebook
├── .env                    # API keys (not committed)
└── README.md
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/your-project-name.git
cd your-project-name
```

### 2. Install dependencies

```bash
pip install langchain langchain-community langchain-text-splitters \
            sentence-transformers chromadb pymupdf python-dotenv
```

### 3. Set up your API key

Create a `.env` file in the project root:

```
ANTHROPIC_API_KEY=your_api_key_here
```

### 4. Add your documents

Place your files in the appropriate folders under `data/`:
- PDFs → `data/pdf_files/`
- Text files → `data/text_files/`
- CSVs → `data/csv_files/`

### 5. Run the pipeline

Open `notebook.ipynb` and run all cells in order. The final cell accepts a natural language query and returns a grounded answer based on your documents.

---

## Example Query

```python
user_request = "Give me a report about all transactions done with Maplerad"
```

The pipeline retrieves the most relevant document chunks and passes them as context to Claude, which then generates a response based solely on your data.

---

## Configuration

You can tune the following parameters:

| Parameter | Default | Description |
|---|---|---|
| `chunk_size` | `1000` | Max characters per chunk |
| `chunk_overlap` | `200` | Overlap between consecutive chunks |
| `model_name` | `all-MiniLM-L6-v2` | Embedding model |
| `top_k` | `5` | Number of chunks to retrieve per query |
| `score_threshold` | `0.0` | Minimum similarity score to include a result |

---

## Notes

- The vector store persists to disk at `data/vector_store/`. Call `vectorstore.reset_collection()` to clear and re-index if you update your documents.
- Retrieval uses **cosine similarity**. Scores are normalized to the range `[0, 1]`.
- The LLM is instructed to only answer based on retrieved context — it will say so clearly if the context is insufficient.

---

## License

MIT
