Your local VS Code workspace shows the updated project structure with `api/main.py`, `ingestion/chunker.py`, and `ingestion/parser.py` in addition to the files previously visible on GitHub.

Here is the updated `README.md` reflecting those files:

```markdown
# Hybrid Graph-Vector RAG Engine with Automated Evaluation

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

A production-style **Hybrid Graph + Vector Retrieval-Augmented Generation (RAG)** backend built with FastAPI. It combines dense vector search with knowledge graph traversal to improve multi-hop reasoning, context precision, and factual grounding—paired with an automated evaluation pipeline.

---

## Key Features

- **Hybrid Retrieval:** Merges semantic similarity from dense vector embeddings with structured entity/relationship traversal from a knowledge graph.
- **Modular Ingestion Pipeline:** Dedicated parsing (`ingestion/parser.py`), chunking (`ingestion/chunker.py`), and dual vector/graph indexing (`ingestion/index_builder.py`).
- **Typed FastAPI Backend:** FastAPI entrypoint in `api/main.py` backed by strongly validated Pydantic request/response contracts in `api/schemas.py`.
- **Automated Evaluation:** Designed to support automated scoring for retrieval quality and answer faithfulness/grounding.

---

## Repository Structure

```text
Hybrid-Graph-Vector-RAG-Engine-with-Automated-Evaluation-LLM-Backend/
├── api/
│   ├── main.py             # FastAPI application entrypoint & routes
│   └── schemas.py          # Pydantic request/response schemas & validation
├── ingestion/
│   ├── chunker.py          # Document chunking logic
│   ├── index_builder.py    # Vector & knowledge graph index builder
│   └── parser.py           # Document parsing utilities
└── README.md

```

---

## Architecture Overview

1. **Ingestion (`ingestion/`)**
* `parser.py`: Loads and extracts raw text from source documents.
* `chunker.py`: Splits extracted text into overlapping chunks for retrieval.
* `index_builder.py`: Generates dense embeddings and builds/updates the vector store and knowledge graph.


2. **API Layer (`api/`)**
* `schemas.py`: Enforces strict input/output typing for API requests and responses.
* `main.py`: Serves the FastAPI backend endpoints.


3. **Automated Evaluation**
* Evaluates responses for factual consistency, context relevance, and grounding.



---

## Getting Started

### Prerequisites

* Python **3.11+**
* Git
* LLM / Embedding API key (configured via environment variables)

### Installation

```bash
# 1. Clone the repository
git clone [https://github.com/krhrishabh14/Hybrid-Graph-Vector-RAG-Engine-with-Automated-Evaluation-LLM-Backend.git](https://github.com/krhrishabh14/Hybrid-Graph-Vector-RAG-Engine-with-Automated-Evaluation-LLM-Backend.git)
cd Hybrid-Graph-Vector-RAG-Engine-with-Automated-Evaluation-LLM-Backend

# 2. Create and activate a virtual environment
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

# 3. Install dependencies
pip install fastapi uvicorn pydantic

```

*(If you add a `requirements.txt` later, run `pip install -r requirements.txt` instead.)*

### Running the Ingestion Pipeline

```bash
python ingestion/index_builder.py

```

### Running the API Server

```bash
uvicorn api.main:app --reload

```

Once running, interactive API docs are available at:

* **Swagger UI:** `http://127.0.0.1:8000/docs`
* **ReDoc:** `http://127.0.0.1:8000/redoc`

---

## Roadmap

* [ ] Add `evaluation/` module with automated metrics (faithfulness, context precision/recall)
* [ ] Add `requirements.txt` and `.env.example`
* [ ] Add Dockerfile & CI workflow
* [ ] Add unit and integration tests

---

## Author

**Hrishabh Kumar**

* GitHub: [@krhrishabh14](https://www.google.com/search?q=https://github.com/krhrishabh14)

## License

This project is licensed under the **MIT License**.
