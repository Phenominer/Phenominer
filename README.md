<div align="center">

<img src="https://raw.githubusercontent.com/Phenominer/Phenominer/master/portfolio-header.svg" alt="Akshat Pandey — AI engineering, backend systems and computer vision" width="100%" />

[![Vibeesta](https://img.shields.io/badge/Vibeesta-Live%20Product-0f766e?style=for-the-badge)](https://vibeesta.com/) [![Case Study](https://img.shields.io/badge/Engineering-Case%20Study-2563eb?style=for-the-badge)](https://github.com/Phenominer/vibeesta-case-study) [![LeetCode](https://img.shields.io/badge/LeetCode-Practice-F59E0B?style=for-the-badge&logo=leetcode&logoColor=white)](https://leetcode.com/u/PHENOMINER/)

</div>

**Technical walkthroughs:** [Vibeesta architecture and engineering pathways](https://github.com/Phenominer/vibeesta-case-study#2-engineering-pathways) · [CogniForge team and knowledge workflow](https://github.com/Phenominer/cogniforge/blob/main/docs/team-knowledge.md) · [CogniForge database chat](https://github.com/Phenominer/cogniforge/blob/main/docs/phase-three-database-chat.md) · [CogniForge deterministic evaluation demo](https://github.com/Phenominer/cogniforge/blob/main/docs/durable_evaluation.md)

**Open-source contribution:** [Elixpo LixSketch #463](https://github.com/elixpo/sketch.elixpo/pull/463) · Merged Dec 31, 2026. Fixed rotated freehand lasso hit-testing and selection handles; added regression coverage and verified repeated rotation and handle detection at 400% zoom in headless Chrome (see PR test report).

## 01 / Flagship engineering projects

### Vibeesta · Released campus social platform

**Co-founder | Flutter, Node.js, PostgreSQL, Redis/Valkey, Socket.IO, Python, OpenCV, Docker**

<table><tr><td width="33%"><b>Released</b><br/>Android and iOS</td><td width="33%"><b>1K+ downloads</b><br/>Public Android band, Dec 2026</td><td width="33%"><b>Two ideathon wins</b><br/>College-reported team result</td></tr></table>

[Android](https://play.google.com/store/apps/details?id=com.vibeesta.app) · [iOS](https://apps.apple.com/in/app/vibeesta/id6761893909) · [GL Bajaj feature](https://blog.glbitm.org/gl-bajaj-students-built-vibeesta-startup/) · **[Engineering case study →](https://github.com/Phenominer/vibeesta-case-study)**

**Component-level engineering overview** (conceptual, not production topology):

**Flutter client → Node.js application layer**

| Connection | Engineering pathway |
| --- | --- |
| Application → data and cache | Persistence and responsive reads |
| Application → async processing → media and CV | Background work and image processing |
| Application ↔ real-time communication | Live client interactions |

| Layer | Technologies | Engineering focus |
| --- | --- | --- |
| Client | Flutter, Dart | State, network interactions and usability |
| Services | Node.js, Express, Python | API contracts and work separation |
| Data | PostgreSQL, Redis/Valkey | Persistence and responsive reads |
| AI/CV | OpenCV, OCR | Image quality, recognition and evaluation |
| Operations | Docker, GitHub Actions | Repeatable deployment and testing |

The diagrams intentionally abstract internal paths, rules, schemas and operational parameters. The repositories remain private.

---

### CogniForge · Self-hosted AI engineering platform

**Project in development | Python, FastAPI, LangGraph, SQLite, Qdrant, ONNX Runtime, PostgreSQL/MySQL, Argon2**

The objective is to help organizations operate AI workflows with control, observability and repeatable evaluation. The public repository is a bounded self-hosted prototype, not a production deployment or completed commercial platform. It includes local team and knowledge workflows, hybrid graph search, bounded database analytics, a simulated gateway, and a separate deterministic evaluation path.

**Local gateway (simulated inference)**

**Application → Local gateway → Authorization and context checks → Mock model adapter → Simulated response**

**Knowledge engineering and human review (local metadata workflow)**

**Discovered field metadata → Select fields & preview → LangGraph grouping and validation → Editable entity graph → Reviewer approval → Published knowledge graph**

| Engineering concern | Implemented scope |
| --- | --- |
| Identity and permissions | Administrator-defined roles and source-scoped capabilities; Argon2 password hashing |
| Semantic modeling | Proposed entities and relationships from saved field metadata; review before publication |
| Optional model enrichment | Explicit metadata approval and preview of the provider request |

Local drafts use metadata, not database records. The published graph supports a separate, single-source local search pilot; production SSO and monetary budget enforcement remain outside this release.

**[Explore the team and knowledge workflow →](https://github.com/Phenominer/cogniforge/blob/main/docs/team-knowledge.md)**

**Local knowledge retrieval and read-only database chat**

Published, reviewed metadata → CPU embeddings + keyword search → Scoped graph evidence and citations

Question → LangGraph intent and typed plan → Read-only aggregate query → Evidence, table and chart

| Component | Engineering focus |
| --- | --- |
| Hybrid retrieval | BGE-small embeddings via ONNX Runtime, embedded Qdrant and SQLite FTS5 |
| Database intelligence | Bounded analytics and conversational follow-ups; PostgreSQL and MySQL adapters |
| Data boundaries | Reviewed source scope, separate permissions for live aggregates, optional model planning with explicit approval |

The public prototype documents a live PostgreSQL count and grouped follow-up check; MySQL SQL generation was tested offline. Retrieval is metadata-only; database chat is a separate aggregate path. Neither is unrestricted text-to-SQL or production row-level isolation. External provider use remains optional and subject to approval.

**Measured retrieval example:** On the documented 20-question reserved synthetic set, keyword search retrieved 14/24 required entities in the top five, while vector and hybrid search each retrieved 23/24. Hybrid p95 retrieval latency was 12.3 ms on the test CPU, excluding HTTP, cold start and generation. These labels were not independently reviewed; the results are not production benchmarks.

[Hybrid search pilot](https://github.com/Phenominer/cogniforge/blob/main/docs/phase-two-rag.md) · **[Database chat walkthrough](https://github.com/Phenominer/cogniforge/blob/main/docs/phase-three-database-chat.md)** · [LangGraph architecture](https://github.com/Phenominer/cogniforge/blob/main/docs/intelligence-architecture.md)

**Independent operator evaluation workflow (runnable offline)**

**Versioned synthetic fixtures → Deterministic evaluation → Local SQLite results → Baseline/candidate comparison → Static HTML report**

| Example run | Result |
| --- | --- |
| Baseline | 2/2 fixture cases pass |
| Candidate | 1/2 pass; regression blocks eligibility |

The evaluator compares submitted outputs against a versioned dataset and shows changed cases. This is a synthetic fixture demonstration, not a live LLM evaluation or deployment. The gateway and evaluator are not an end-to-end automated model pipeline.

**[Reproduce the evaluation →](https://github.com/Phenominer/cogniforge/blob/main/docs/durable_evaluation.md)** · [Prototype and execution notes](https://github.com/Phenominer/cogniforge)

---

### IBVAP · Computer vision prototype

**Python · OpenCV · PyTorch · image processing · CPU-first inference**

A private computer-vision analytics project exploring efficient image/video processing and inference. My focus is the engineering of the pipeline, performance measurement and reliable evaluation. Internal implementation and operational specifics are not published.

## 02 / Technical stack

<div align="center">
<img src="https://skillicons.dev/icons?i=python,java,js,ts,flutter,nodejs,express,fastapi,postgres,redis,pytorch,opencv,docker,githubactions&theme=dark&perline=7" alt="Technical stack" />
</div>

| Domain | Focus |
| --- | --- |
| AI engineering | RAG, embeddings, LangGraph, evaluation, model gateways, PyTorch, FAISS |
| Computer vision | OCR, OpenCV, image preprocessing, edge inference |
| Backend | REST APIs, asynchronous work, real-time communication, relational databases |
| Engineering quality | Testing, reproducible benchmarks, CI/CD, failure analysis |
| DSA | Java, dynamic programming, graphs, data structures and competitive programming |

## 03 / How I approach engineering

**Define the problem → choose the architecture → implement → test → measure → explain the trade-offs.**

I want to build AI and backend systems that are reliable, understandable and practical to operate. I keep public claims tied to evidence; private product logic stays private.
