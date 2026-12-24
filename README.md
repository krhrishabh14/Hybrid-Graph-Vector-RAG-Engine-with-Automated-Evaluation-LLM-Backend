# Hybrid Graph-Vector RAG Engine with Automated Evaluation

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

A production-style **Hybrid Graph + Vector Retrieval-Augmented Generation (RAG)** backend built with FastAPI. It combines dense vector search with knowledge graph traversal to improve multi-hop reasoning, context precision, and factual grounding—paired with an automated evaluation pipeline.

---

## Key Features

- **Hybrid Retrieval:** Merges semantic similarity from dense vector embeddings with structured entity/relationship traversal from a knowledge graph.
- **Automated Ingestion Pipeline:** Parses, chunks, embeds, and indexes documents into both the vector store and knowledge graph via `ingestion/index_builder.py`.
- **Typed FastAPI Backend:** Strongly validated request/response contracts using Pydantic models in `api/schemas.py`.
- **Automated Evaluation:** Built-in scoring workflow to assess retrieval quality and answer faithfulness/grounding.
- **Modular Architecture:** Clean separation between ingestion, retrieval, schema validation, and API routing for easy scaling and containerization.

---

## Repository Structure

```text
Hybrid-Graph-Vector-RAG-Engine-with-Automated-Evaluation-LLM-Backend/
├── api/
│   └── schemas.py          # Pydantic request/response schemas & validation
├── ingestion/
│   └── index_builder.py    # Document ingestion, vector & graph index builder
└── README.md
```

---

## Architecture Overview

1. **Ingestion (`ingestion/index_builder.py`)**
   - Loads source documents and splits them into overlapping chunks.
   - Generates dense embeddings and stores them in the vector index.
   - Extracts entities and relationships to build/update the knowledge graph.
2. **Retrieval & Generation**
   - Accepts a user query and performs parallel dense vector search + graph traversal.
   - Fuses and re-ranks retrieved context for multi-hop reasoning.
   - Sends the grounded context to the configured LLM to synthesize the final answer.
3. **API Layer (`api/schemas.py`)**
   - Enforces strict input/output typing for query, ingestion, and evaluation endpoints.
4. **Automated Evaluation**
   - Evaluates responses for factual consistency, context relevance, and citation grounding.

---

## Getting Started

### Prerequisites
- Python **3.11+**
- Git
- LLM / Embedding API key (configured via environment variables)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/krhrishabh14/Hybrid-Graph-Vector-RAG-Engine-with-Automated-Evaluation-LLM-Backend.git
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
- **Swagger UI:** `http://127.0.0.1:8000/docs`
- **ReDoc:** `http://127.0.0.1:8000/redoc`

---

## Roadmap

- [ ] Add `api/main.py` FastAPI router wiring ingestion, query, and eval endpoints
- [ ] Add `evaluation/` module with automated metrics (faithfulness, context precision/recall)
- [ ] Add `requirements.txt` and `.env.example`
- [ ] Add Dockerfile & CI workflow
- [ ] Add unit and integration tests

---

## Author

**Hrishabh Kumar**
- GitHub: [@krhrishabh14](https://github.com/krhrishabh14)

## License

This project is licensed under the **MIT License**.
