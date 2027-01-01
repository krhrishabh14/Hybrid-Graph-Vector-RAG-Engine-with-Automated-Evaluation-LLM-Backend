# Hybrid Graph + Vector RAG Engine

A planned Python backend that answers questions using both vector search and a knowledge graph.

> **Status: scaffold only.** The files below exist but are empty. There is nothing to run yet.

## Planned design

| File | Planned role |
| --- | --- |
| `ingestion/parser.py` | Extract text from source documents |
| `ingestion/chunker.py` | Split text into overlapping chunks |
| `ingestion/index_builder.py` | Build the vector index and the knowledge graph |
| `api/schemas.py` | Pydantic request and response models |
| `api/main.py` | FastAPI endpoints |

A question would go to vector search and to the graph. The two result sets would be merged, then passed to an LLM to write a grounded answer.

## Next steps

- [ ] Parse and chunk one document type
- [ ] Add vector search and a query endpoint
- [ ] Add the knowledge graph and merge both result sets
- [ ] Score faithfulness and context recall on a small test set

## Author

**Hrishabh Kumar** · [GitHub](https://github.com/krhrishabh14) · [LinkedIn](https://www.linkedin.com/in/hrishabh-kumar-01b941282)
