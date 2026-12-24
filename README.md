# Hybrid Graph-Vector RAG Engine with Automated Evaluation

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?logo=fastapi&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue.svg)

A production-style **Hybrid Graph + Vector Retrieval-Augmented Generation (RAG)** backend built with FastAPI. It combines dense vector search with knowledge graph traversal to improve multi-hop reasoning and factual grounding, paired with an automated evaluation harness.

---

## Key Features

- **Hybrid Retrieval:** Combines semantic vector search with graph-based context expansion.
- **Modular Ingestion Pipeline:** Separates document parsing, chunking, and index construction (`ingestion/index_builder.py`).
- **Typed FastAPI Backend:** Clean request/response validation using Pydantic schemas (`api/schemas.py`).
- **Automated Evaluation Ready:** Structured to benchmark retrieval quality and generation faithfulness.

---

## Project Structure

```text
Hybrid-Graph-Vector-RAG-Engine-with-Automated-Evaluation-LLM-Backend/
├── api/
│   └── schemas.py          # Pydantic request/response models
├── ingestion/
│   └── index_builder.py    # Document ingestion & index building pipeline
├── .env.example            # Environment variable template
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/krhrishabh14/Hybrid-Graph-Vector-RAG-Engine-with-Automated-Evaluation-LLM-Backend.git
cd Hybrid-Graph-Vector-RAG-Engine-with-Automated-Evaluation-LLM-Backend
```

### 2. Create a virtual environment & install dependencies

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure environment variables

Copy `.env.example` to `.env` and fill in your credentials:

```bash
cp .env.example .env
```

```env
LLM_API_KEY=your_api_key_here
VECTOR_DB_URL=
GRAPH_DB_URL=
```

---

## Usage

### Build the Index

```bash
python ingestion/index_builder.py
```

### Run the API Server

```bash
uvicorn api.main:app --reload
```

Interactive API documentation will be available at:
- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

---

## Evaluation Benchmarks

| Metric | Vector-Only Baseline | Hybrid Graph + Vector |
| :--- | :---: | :---: |
| Context Precision | *TBD* | *TBD* |
| Context Recall | *TBD* | *TBD* |
| Faithfulness | *TBD* | *TBD* |
| Answer Relevance | *TBD* | *TBD* |
| Avg. Latency (ms) | *TBD* | *TBD* |

*(Update these placeholders once you run your evaluation harness.)*

---

## Roadmap

- [ ] Add `api/main.py` FastAPI entrypoint and query endpoints
- [ ] Add `requirements.txt` and `Dockerfile`
- [ ] Integrate automated evaluation script (e.g., RAGAS / custom LLM-as-a-judge)
- [ ] Populate final benchmark metrics

---

## Author

**Rishabh Kumar** — [@krhrishabh14](https://github.com/krhrishabh14)
