# Project: SyncDesk - Never Solve It Twice
## Multi-Agent IT & Support Incident Resolution Powered by Meko Collective Memory

### System Architecture Overview

SyncDesk solves the fundamental problem of redundant effort in engineering and customer support teams:
When an engineer or AI agent spends 45 minutes diagnosing an obscure production issue (e.g., database connection pool exhaustion caused by a specific ORM driver bug, or webhook HMAC verification failure due to HTTP reverse proxy header normalization), that hard-won knowledge remains trapped in one ticket or conversation. When another customer reports the same root issue hours later with totally different symptoms, another agent starts from scratch.

With SyncDesk & Meko:
1. **Diagnosis & Formulation (Agent A - Investigator):**
   - Ingests raw incident / ticket (stack traces, customer complaint, system telemetry).
   - Performs root-cause analysis (inspects code, queries diagnostics, hypothesizes fix).
   - Verifies the remediation.
   - Synthesizes an **Incident Resolution Pattern (IRP)** and commits it to **Meko Collective Memory**.

2. **Meko Context Engine (The Shared Nervous System):**
   - Indexes the IRP with hybrid semantic embeddings + keyword full-text search.
   - Extracts root causes, symptom signatures, reproduction conditions, verified fixes, and confidence scores.
   - Re-ranks incoming queries using cross-encoder reranking so differently-worded tickets match the exact root cause.

3. **Instant Recall & Execution (Agent B - Responder):**
   - Receives an incoming ticket (e.g., from a different customer, different channel).
   - Queries Meko with the symptom trace.
   - Meko retrieves the existing verified resolution pattern with high similarity.
   - Agent B applies the verified fix immediately in <2 seconds, skipping redundant diagnostic loops and token bloat.

4. **Audit & Traceability (Challenge 7 Compliance):**
   - Every reasoning step, Meko query, similarity score, memory ingestion, and remediation action is recorded in an immutable, human-readable audit trail.

5. **Token Efficiency Benchmarking (Challenge 8 Compliance):**
   - Automatically benchmarks token consumption:
     - Baseline (Without Meko): Re-reading entire past conversation histories / raw system manuals (15,000+ tokens).
     - With Meko: Targeted context retrieval of only the relevant resolution pattern (sub-800 tokens), achieving >90% token reduction.

### Directory Structure
```
d:/hack/
├── README.md                     # Comprehensive hackathon presentation & setup
├── ARCHITECTURE.md               # Detailed technical design & Mermaid diagrams
├── DEMO_SCRIPT.md                # 5-minute timed video recording script
├── requirements.txt              # Python dependencies
├── .env.example                  # Environment configuration (Meko API Key, ports)
├── app/
│   ├── __init__.py
│   ├── config.py                 # App settings & environment loader
│   ├── meko_client.py            # Universal Meko Client (Cloud REST + Local MCP + Mock Fallback)
│   ├── models.py                 # Pydantic schemas (Ticket, Memory, Resolution, AuditTrace)
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── base.py               # Base agent definitions
│   │   ├── investigator.py       # Agent A: Diagnostician & Pattern Formulator
│   │   └── responder.py          # Agent B: Instant Resolver via Shared Memory
│   ├── engine.py                 # Orchestrator & incident simulation controller
│   ├── benchmark.py              # Token & latency benchmark runner
│   ├── server.py                 # FastAPI backend with REST & WebSocket endpoints
│   └── static/
│       ├── index.html            # Next-gen Cyber/Glassmorphism Web Dashboard
│       ├── app.js                # Live ticket execution, agent thoughts, Meko visualizer
│       └── styles.css            # Polished UI design
└── tests/
    ├── __init__.py
    ├── test_meko_client.py       # Meko integration tests
    └── test_agents.py            # Multi-agent resolution tests
```
