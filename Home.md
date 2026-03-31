# RAG Agent — Documentation

A fully local, production-grade Retrieval-Augmented Generation system. Upload documents, ask questions in plain English, and receive accurate answers with source citations — all running on your machine with no cloud dependencies.

---

## Pages

| Page | Description |
|------|-------------|
| [Installation](Installation) | Prerequisites, setup steps, and model downloads |
| [Quick Start](Quick-Start) | Get running in under 5 minutes |
| [Usage Guide](Usage-Guide) | Chat mode, agent mode, URL ingestion, topic search |
| [Supported File Types](Supported-File-Types) | All 9 formats with chunking details |
| [Agent Mode](Agent-Mode) | ReAct loop, all 6 tools, and example queries |
| [Architecture](Architecture) | 4-class design, pipeline flow, and key decisions |
| [Benchmarking](Benchmarking) | Running evaluations and interpreting results |
| [Troubleshooting](Troubleshooting) | Common problems and fixes |
| [FAQ](FAQ) | Frequently asked questions |
| [Contributing](Contributing) | Development setup, test strategy, and PR guidelines |

---

## At a Glance

- **Chat with your documents** — PDF, Word, Excel, PowerPoint, CSV, Markdown, HTML, and plain text
- **Fully local** — LLaMA 3.2 and BGE embeddings run via Ollama; no data leaves your machine
- **Hybrid search** — BM25 + dense vector fusion for higher recall than either approach alone
- **Type-aware reranking** — 7 document-type-specific LLM reranker prompts optimised for structured data
- **Agent mode** — autonomous ReAct loop with 6 tools: search, calculator, summarise, sentiment, translate, finish
- **Streaming responses** — tokens appear word by word as they generate; no waiting for the full answer
- **RAGAS evaluation** — `python main.py --ragas` runs industry-standard LLM-as-judge metrics (Faithfulness, ResponseRelevancy, ContextPrecision, ContextRecall)
- **Benchmark score** — 0.808 overall across 7 metrics (faithfulness, relevancy, keyword recall, MRR, and more)

---

## Quick Links

- [GitHub Repository](https://github.com/anjanatiha/Retrieval-Augmented-Generation-RAG-Agent)
- [Live Demo — Hugging Face](https://huggingface.co/spaces/anjanatiha2024/Rag-Agent)
- [Blog Post — Medium](https://medium.com/@anjanatiha/rag-58d2497529d0)
- [Release Notes](https://github.com/anjanatiha/Retrieval-Augmented-Generation-RAG-Agent/releases)
- [Changelog](https://github.com/anjanatiha/Retrieval-Augmented-Generation-RAG-Agent/blob/main/CHANGELOG.md)
- [Issue Tracker](https://github.com/anjanatiha/Retrieval-Augmented-Generation-RAG-Agent/issues)
- [Security Policy](https://github.com/anjanatiha/Retrieval-Augmented-Generation-RAG-Agent/blob/main/SECURITY.md)
- [Architecture Deep-Dive](https://github.com/anjanatiha/Retrieval-Augmented-Generation-RAG-Agent/blob/main/docs_technical/ARCHITECTURE.md)

---

## Acknowledgements

This project extends the [Make Your Own RAG](https://huggingface.co/blog/ngxson/make-your-own-rag) tutorial by ngxson (Hugging Face). The original provided a minimal ChromaDB + Ollama retrieval loop; hybrid search, type-aware reranking, agent mode, benchmarking, multi-format ingestion, and the production architecture were built on top of that foundation.
