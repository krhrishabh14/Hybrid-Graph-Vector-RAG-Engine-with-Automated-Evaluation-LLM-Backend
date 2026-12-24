Here is the complete, copy-paste-ready **`README.md`** for **Project 1: Hybrid RAG Engine with Automated Evaluation**. It is structured like a production AI engineering repository, with clean placeholders marked clearly for your final benchmark numbers once you run the evaluation harness.

```markdown
# Hybrid RAG Engine with Automated Evaluation

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB.svg?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688.svg?logo=fastapi&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-Vector%20DB-DC244C.svg)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg?logo=docker&logoColor=white)
![Evaluation](https://img.shields.io/badge/Eval-Ragas-6A5ACD.svg)

A production-oriented **Hybrid Retrieval-Augmented Generation (RAG)** API designed for technical PDFs and documentation. It combines dense vector search (**Qdrant**) and sparse keyword search (**BM25**) via **Reciprocal Rank Fusion (RRF)**, refines results with a **Cross-Encoder reranker**, streams cited answers over **FastAPI (SSE)**, and validates quality automatically using a **Ragas** evaluation harness.

---

## Why This Architecture?

Standard single-stage vector RAG pipelines frequently miss exact technical terms (error codes, API names, parameters) and rarely measure retrieval quality quantitatively. This repository addresses both:

* **Hybrid Retrieval (Dense + Sparse):** Captures both semantic meaning (`Qdrant`) and exact keyword matches (`BM25`), fused with Reciprocal Rank Fusion (`RRF`).
* **Cross-Encoder Reranking:** Re-scores top-K fused candidates with a cross-encoder model before injecting context into the LLM prompt to maximize precision and reduce noise.
* **Automated Evaluation:** Tracks *Context Recall*, *Context Precision*, *Faithfulness*, and *Answer Relevance* against a 50-question golden test set so every pipeline change is backed by metrics.
* **Production API:** Exposes streaming Server-Sent Events (SSE) endpoints, inline source citations, and single-command Docker deployment.

---

## System Architecture

```text
Technical PDFs / Docs
        │
        ▼
[Ingestion & Semantic Chunking] ──► Metadata Extraction (doc, page, section)
        │
        ├──► Dense Embeddings ──► Qdrant Vector Index
        └──► Tokenized Text   ──► BM25 Sparse Index

User Query
        │
        ├──► Qdrant (Top-20) ─┐
        └──► BM25   (Top-20) ─┴──► Reciprocal Rank Fusion (RRF)
                                          │
                                          ▼
                             Cross-Encoder Reranker (Top-5)
                                          │
                                          ▼
                         LLM Generation + Inline Citations (SSE)
                                          │
                                          ▼
                        FastAPI Streaming Response + Eval Logs

```

---

## Evaluation Benchmarks (50-Query Golden Dataset)

> *Replace the placeholder values below with your actual `eval/run_eval.py` output once your dataset and API keys are configured.*

| Pipeline Configuration | Context Recall | Context Precision | Faithfulness | Answer Relevance | P95 Latency |
| --- | --- | --- | --- | --- | --- |
| **Baseline (Dense Only)** | `—` | `—` | `—` | `—` | `—` ms |
| **Hybrid (Dense + BM25, RRF)** | `—` | `—` | `—` | `—` | `—` ms |
| **Hybrid + Cross-Encoder Rerank** | `—` | `—` | `—` | `—` | `—` ms |

---

## Tech Stack

* **Backend & API:** Python 3.11+, FastAPI, Uvicorn, Pydantic v2, SSE Streaming
* **Retrieval:** Qdrant (dense vector search), `rank-bm25` (sparse lexical search), Reciprocal Rank Fusion
* **Models:** Sentence-Transformers (embeddings + Cross-Encoder reranker), configurable LLM provider (OpenAI / Ollama / vLLM)
* **Evaluation:** Ragas (`faithfulness`, `answer_relevancy`, `context_recall`, `context_precision`)
* **Infrastructure:** Docker, Docker Compose

---

## Project Structure

```text
hybrid-rag-eval-engine/
├── api/
│   ├── main.py                 # FastAPI app, health checks, SSE streaming /query endpoint
│   └── schemas.py              # Pydantic request/response & citation models
├── ingestion/
│   ├── parser.py               # PDF/Markdown extraction with page & section metadata
│   ├── chunker.py              # Semantic / recursive chunking pipeline
│   └── index_builder.py        # Builds Qdrant collection and BM25 index
├── retrieval/
│   ├── hybrid_search.py        # Dense + BM25 retrieval with RRF fusion
│   └── reranker.py             # Cross-Encoder reranking stage
├── eval/
│   ├── golden_dataset.json     # 50-question evaluation set (question, ground_truth, source)
│   └── run_eval.py             # Automated Ragas benchmark script
├── data/                       # Sample technical PDFs/docs (gitignored)
├── docker-compose.yml          # FastAPI service + Qdrant container
├── Dockerfile
├── requirements.txt
├── .env.example
└── README.md

```

---

## Quick Start

### 1. Clone & Configure Environment

```bash
git clone [https://github.com/krhrishabh14/hybrid-rag-eval-engine.git](https://github.com/krhrishabh14/hybrid-rag-eval-engine.git)
cd hybrid-rag-eval-engine
cp .env.example .env
# Add your LLM_API_KEY (or point to a local Ollama endpoint) inside .env

```

### 2. Launch with Docker Compose

```bash
docker compose up --build -d

```

* FastAPI docs: `http://localhost:8000/docs`
* Qdrant dashboard: `http://localhost:6333/dashboard`

### 3. Ingest Documents & Run Queries

```bash
# Index documents inside ./data
docker compose exec api python -m ingestion.index_builder --data-dir ./data

# Stream a query via cURL
curl -N -X POST http://localhost:8000/query \
  -H "Content-Type: application/json" \
  -d '{"query": "How does Reciprocal Rank Fusion combine rankings?", "top_k": 5}'

```

### 4. Run Automated Evaluation (Ragas)

```bash
docker compose exec api python -m eval.run_eval --dataset eval/golden_dataset.json

```

---

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/health` | Service and Qdrant readiness check |
| `POST` | `/ingest` | Upload and index a PDF or Markdown document |
| `POST` | `/query` | Hybrid search + rerank + streaming SSE answer with citations |
| `GET` | `/sources/{doc_id}` | Fetch indexed chunk metadata for a document |

---

## Roadmap

* Add query rewriting / HyDE toggle for ambiguous user questions.
* Add lightweight React frontend (minimal grayscale UI) with highlighted inline citations.
* Integrate GitHub Actions CI to fail PRs if Ragas *Faithfulness* or *Context Recall* drops below threshold.
* Add Prometheus metrics for retrieval latency, reranker time, and token throughput.

---

## Author

**Hrishabh Kumar** — [GitHub](https://www.google.com/search?q=https://github.com/krhrishabh14)

```

Save this as `README.md` in your new repo folder, and when you're ready, I can write the starter `requirements.txt`, `docker-compose.yml`, and `retrieval/hybrid_search.py` to get it running.

```
