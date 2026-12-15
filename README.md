### Hi, I'm Sambit Amanta 👋

Full-Stack & Applied AI Engineer focused on **multi-tenant backends, distributed systems, and human-in-the-loop AI workflows** using **Python/Django, TypeScript/React, MongoDB, PostgreSQL, Redis, and LangGraph**.

---

### Featured Engineering Work

- **[SchemaLoom (`Custom-Objects-Workflow-Studio`)](https://github.com/SambitAmanta/Custom-Objects-Workflow-Studio)** — *Multi-Tenant Custom Objects, Workflow Engine & AI Studio* (`Django`, `MongoDB`, `PostgreSQL`, `React`, `TypeScript`, `LangGraph`, `Redis`)
  - Compiles tenant-defined JSON schemas into versioned REST APIs, conditional state workflows, team RBAC, revocable API keys, and role-masked audit trails.
  - Avoids MongoDB's 64-index cap via a single-index `unique_keys` collection, ETag optimistic locking, idempotent writes (`50 concurrent retries → 1 record`), leased outbox → SQS (LocalStack) HMAC webhooks with DLQ, and an SSE-streaming LangGraph AI assistant with human-in-the-loop approvals.
  - Verified with **77 automated tests** (`69` backend, `8` frontend), CI + SonarCloud checks, and **412.8 req/s (p95 54.1 ms)** at 50 VUs with 300 ms think time (`k6`, local).

- **[Sentinel-AI](https://github.com/SambitAmanta/Sentinel-AI)** — *Autonomous Code Security Audit & Refactoring Agent* (`Python`, `FastAPI`, `LangGraph`, `MCP`, `ChromaDB`, `Tree-sitter`)
  - Built a LangGraph scan-patch-test-reflect loop that raised a local 7B model's verified fix rate from **55% to 70%** across 20 scenarios (9 CWEs; **7/8** on unseen exploits), plus an MCP server achieving **75%** on unseen evals (`53` tool calls) over AST symbol graphs, ChromaDB RAG, and a syntax-validated rollback sandbox.
  - Streams live agent reasoning and trace telemetry over FastAPI SSE (`OpenTelemetry` spans for tokens, tool calls, and step latencies) running offline on an 8 GB GPU at **43–62 tok/s** (`~6 s` median, `~19 s` p95).

- **[Cloud-Gaming-Engine](https://github.com/SambitAmanta/Cloud-Gaming-Engine)** — *Distributed GPU Cloud Gaming Platform* (`Go`, `WebRTC`, `TypeScript`, `Redis`, `Docker`, `Prometheus`)
  - Streams GPU-rendered 3D sessions to browsers with zero client install at **~68 ms glass-to-glass latency** and **60 FPS** (`720p` LAN) using Go, WebRTC, Opus audio, and a 9-byte DataChannel input pipeline.
  - Prevents GPU OOM on an 8 GB GPU via a Redis-backed admission controller, cuts session startup from **3.8 s to 180 ms** with pre-warmed container pools, and reclaims leaked GPU capacity within **15–20 s** using Redis TTL state and a heartbeat reaper (`Go/TS CI`).

- **[Cinematic-Camera-App](https://github.com/SambitAmanta/Cinematic-Camera-App)** — *AI-Guided Mobile Cinematography Studio* (`Kotlin`, `Jetpack Compose`, `Camera2 API`, `C++`)
  - Captures real-time automated Vertigo (dolly-zoom) and smooth focus-pulling shots without motorized rigs, paired with a viewfinder offering real-time horizon leveling, walking-tempo guidance, and distortion-free playback.

---

### Core Stack

- **Languages:** Python, Go, TypeScript, JavaScript, SQL, Kotlin
- **Backend & Distributed Systems:** Django / DRF, FastAPI, WebRTC, Kafka, MQTT, Redis, PostgreSQL, MongoDB, SQS/S3 (LocalStack)
- **Applied AI & LLM Agents:** LangGraph, MCP, ChromaDB RAG, PyTorch, ONNX Runtime, OpenTelemetry
- **Frontend & Mobile:** React, Next.js, Tailwind CSS, React Native, Flutter, Jetpack Compose
- **Infra & Quality:** Docker, Linux, AWS, GCP, GitHub Actions CI, SonarCloud, pytest, k6

📫 **Connect:** [LinkedIn](https://linkedin.com/in/SambitAmanta) · [sambit3535@gmail.com](mailto:sambit3535@gmail.com)
