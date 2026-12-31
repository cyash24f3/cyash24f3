# Yash Chavan

IIT Madras Data Science undergraduate (CGPA 8.95/10) building reliable AI agents, document search systems, fine-tuned local LLMs, and real-time ML services in Python—focused on clear evaluation, fast serving, and production safety.

[LinkedIn](https://www.linkedin.com/in/yash-chavan-9500a3228/) · [Hugging Face](https://huggingface.co/cyash1204) · [Email](mailto:yashchavan1214@gmail.com)

## Selected projects

| Project | What I built | Demo |
| --- | --- | --- |
| [ResolveFlow](https://github.com/cyash24f3/resolveflow) | AI order support agent (LangGraph, MCP, PostgreSQL) with human approval, row-locked crash recovery (0 duplicate refunds on worker kill), and 30/30 prompt-injection attacks blocked. | [Review an order](https://resolveflow-wojr.onrender.com/) |
| [FolioLens](https://github.com/cyash24f3/doculens-v2) | Versioned document search & Q&A combining BM25, MiniLM, and pgvector (3 ms DB search) with smart reranking (10.8× faster on CPU), table-aware chunking (87% table integrity), and DeBERTa citation checks. | [Search the library](https://cyash24f3.github.io/doculens-v2/) |
| [Aegis](https://github.com/cyash24f3/aegis-fraud-detection) | Real-time fraud scoring on 590,540 transactions with 52 time-safe behavioral features (+63% PR-AUC), 30–90 day chargeback delay modeling, TreeSHAP explanations, Redpanda streaming, and Evidently drift alerts. | [Score a transaction](https://cyash24f3-aegis.onrender.com/) |
| [BoliDesk](https://github.com/cyash24f3/setu) · [Serving](https://github.com/cyash24f3/vaahan) | English & Hinglish ticket routing with QLoRA fine-tuned Qwen3.5-2B, strict JSON grammar rules in llama.cpp (0% invalid outputs, 4-slot continuous batching), and a 0.8 ms browser classifier. | [Route a message](https://cyash24f3.github.io/setu/) |
| [VisionFlow](https://github.com/cyash24f3/VisionFlow) | Browser-first video tracking (ONNX Runtime Web, Kalman + ByteTrack, fine-tuned YOLOv8n) paired with an authenticated Celery/Redis/S3 queue (44.3 FPS across 2 workers). | [Inspect a crossing](https://cyash24f3.github.io/VisionFlow/) |
| [PulseOps](https://github.com/cyash24f3/PulseOps) | Asynchronous HTTP service monitor that groups failures into incidents, tracks recovery, and reports project costs from Jira snapshots. | [Explore incidents](https://cyash24f3-pulseops.onrender.com/) |

## Core stack

- **Languages & APIs:** Python, SQL, TypeScript, FastAPI, Pydantic, REST APIs, WebSockets, SSE, MCP
- **Generative AI & Search:** LangGraph, Gemini, Hybrid RAG, BM25, MiniLM, pgvector, Cross-Encoder Reranking, QLoRA, llama.cpp (GBNF)
- **Machine Learning & CV:** PyTorch, scikit-learn, XGBoost, LightGBM, YOLOv8, ONNX Runtime, TreeSHAP, MLflow, Evidently
- **Data & Deployment:** PostgreSQL, Redis, Redpanda/Kafka, Celery, Docker, GitHub Actions, Linux, pytest, Prometheus/Grafana
