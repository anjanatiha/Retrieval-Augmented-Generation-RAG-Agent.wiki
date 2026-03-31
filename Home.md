# RAG Agent — Documentation

A fully local, production-grade Retrieval-Augmented Generation system. Upload documents, ask questions in plain English, and receive accurate answers with source citations — all running on your machine with no cloud dependencies.

[![Live Demo](https://raw.githubusercontent.com/anjanatiha/Retrieval-Augmented-Generation-RAG-Agent/main/assets/huggingface_ragdoll.png)](https://huggingface.co/spaces/anjanatiha2024/Rag-Agent)

*Click the image to try the live demo on Hugging Face.*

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

- **Chat with your documents** — PDF, Word, Excel, Legacy Excel (XLS), PowerPoint, CSV, Markdown, HTML, and plain text — 9 formats
- **Fully local** — LLaMA 3.2 and BGE embeddings run via Ollama; no data leaves your machine
- **Docker support** — run the full stack with `docker compose up`; no Python setup required
- **Hybrid search** — BM25 + dense vector fusion with LLM query expansion (3 rewrites per query) for higher recall
- **Type-aware reranking** — 7 document-type-specific LLM reranker prompts optimised for structured data
- **Hallucination filter** — confidence gate + pivot-phrase filter prevents unsupported claims
- **Agent mode** — autonomous ReAct loop with 6 tools: search, calculator, summarise, sentiment, translate, finish
- **Multiple ingestion methods** — drop files into a folder, upload via UI, paste any public URL, recursive URL crawl (depth 3), or topic search via DuckDuckGo
- **Multi-turn conversation** — follow-up questions resolve pronouns and references from prior turns
- **Streaming responses** — tokens appear word by word as they generate; no waiting for the full answer
- **RAGAS evaluation** — `python main.py --ragas` runs industry-standard LLM-as-judge metrics (Faithfulness, ResponseRelevancy, ContextPrecision, ContextRecall)
- **Benchmark score** — Faithfulness 0.967 · Answer Relevancy 0.867 · MRR 1.000 · Overall 0.808
- **Test suite** — 859 local · 385 HF Space · 1,244 total — unit, integration, functional, contract, regression, boundary, negative, parametrized, UI — all passing

---

## Quick Links

- [GitHub Repository](https://github.com/anjanatiha/Retrieval-Augmented-Generation-RAG-Agent)
- [Installation — Docker & Local](Installation)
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
