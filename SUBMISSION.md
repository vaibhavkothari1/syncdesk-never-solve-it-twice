# ContextCon HackerEarth Submission Form Copy-Paste Details

### 1. Project Title
**SyncDesk: Never Solve It Twice (Autonomous Incident Resolution Powered by Meko Collective Memory)**

### 2. Primary Challenge Selection
* **Challenge Track:** Challenge 2: Never Solve It Twice (Support & Operations)
* **Secondary / Cross-Tracks:**
  - Challenge 7: Show Your Work (Best Auditability)
  - Challenge 8: Do More with Fewer Tokens (Token Efficiency Benchmark)

### 3. Tagline / Elevator Pitch
SyncDesk breaks AI agent amnesia by using Meko as a governed, collective memory layer across multi-agent incident pipelines—delivering >94% token reduction and instant resolution for recurring production issues.

### 4. Problem Statement & Motivation
In modern engineering and customer support teams, when an agent or engineer spends 45 minutes diagnosing an obscure production defect (e.g. proxy header body normalization breaking webhook HMAC signatures, or connection pool exhaustion in async workers), that hard-won knowledge remains trapped in a single ticket or terminal session. When another customer reports the same root issue hours later with different wording, another agent starts from scratch. SyncDesk eliminates duplicate troubleshooting and context bloat by codifying resolutions into Meko datapacks for instant recall across agents.

### 5. How It Works (Technical Architecture)
SyncDesk orchestrates a synchronized two-agent pipeline:
1. **InvestigatorAgent-01 (Deep Diagnostician):** Ingests novel incidents, diagnoses root causes, sandbox-verifies remediation, and commits structured Incident Resolution Patterns (IRPs) into the governed Meko Datapack (`syncdesk-incident-memory`).
2. **ResponderAgent-02 (Fast-Path Resolver):** Ingests incoming tickets from diverse channels, queries Meko using hybrid semantic retrieval and cross-encoder reranking, and applies verified fixes in under 1 second.
3. **Audit & Traceability:** Immutable audit trails record thoughts, scores, and tokens for complete decision explainability (Challenge 7).
4. **Resilient Dual Mode:** Full support for Meko Cloud / Local daemon with built-in high-fidelity fallback.

### 6. Quantitative Benchmarks
* Total Tokens Without Meko: 44,500
* Total Tokens With Meko: 2,420
* Overall Token Reduction: **94.56%**
* Average Resolution Latency Speedup: **>4,000x**

### 7. Links & Assets
* **GitHub Repository:** https://github.com/vaibhavkothari1/syncdesk-never-solve-it-twice
* **Demo Video URL (under 5 min):** `<your-youtube-or-loom-video-url>`
* **Live Dashboard:** Can be run locally via `python -m app.server` at `http://127.0.0.1:8000`.
