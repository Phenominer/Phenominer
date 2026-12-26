<div align="center">

<img src="https://raw.githubusercontent.com/Phenominer/Phenominer/master/portfolio-header.svg" alt="Akshat Pandey — AI engineering, backend systems and computer vision" width="100%" />

[![Vibeesta](https://img.shields.io/badge/Vibeesta-Live%20Product-0f766e?style=for-the-badge)](https://vibeesta.com/) [![Case Study](https://img.shields.io/badge/Engineering-Case%20Study-2563eb?style=for-the-badge)](https://github.com/Phenominer/vibeesta-case-study) [![LeetCode](https://img.shields.io/badge/LeetCode-Practice-F59E0B?style=for-the-badge&logo=leetcode&logoColor=white)](https://leetcode.com/u/PHENOMINER/)

</div>

**Technical walkthroughs:** [Vibeesta architecture and engineering pathways](https://github.com/Phenominer/vibeesta-case-study#2-engineering-pathways) · [CogniForge team and knowledge workflow](https://github.com/Phenominer/cogniforge/blob/main/docs/team-knowledge.md) · [CogniForge deterministic evaluation demo](https://github.com/Phenominer/cogniforge/blob/main/docs/durable_evaluation.md)

## 01 / Flagship engineering projects

### Vibeesta · Released campus social platform

**Co-founder | Flutter, Node.js, PostgreSQL, Redis/Valkey, Socket.IO, Python, OpenCV, Docker**

<table><tr><td width="33%"><b>Released</b><br/>Android and iOS</td><td width="33%"><b>1K+ downloads</b><br/>Public Android band, Dec 2026</td><td width="33%"><b>Two ideathon wins</b><br/>College-reported team result</td></tr></table>

[Android](https://play.google.com/store/apps/details?id=com.vibeesta.app) · [iOS](https://apps.apple.com/in/app/vibeesta/id6761893909) · [GL Bajaj feature](https://blog.glbitm.org/gl-bajaj-students-built-vibeesta-startup/) · **[Engineering case study →](https://github.com/Phenominer/vibeesta-case-study)**

**Component-level engineering overview** (conceptual, not production topology):

```mermaid
flowchart LR
    A[Flutter client] --> B[Node.js application layer]
    B --> C[(Data and cache)]
    B --> D[Async processing]
    B <--> E[Realtime communication]
    D --> F[Media and computer vision services]
```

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

**Project in development | Python, FastAPI, SQLite, LangGraph, Argon2, AI evaluation**

The objective is to help organizations operate AI workflows with control, observability and repeatable evaluation. The public repository is a bounded self-hosted prototype, not a production deployment or completed commercial platform. It includes local team and knowledge workflows, a simulated gateway, and a separate deterministic evaluation path.

**Local gateway (simulated inference)**

```mermaid
flowchart LR
    U[Application] --> G[Local gateway]
    G --> P[Authorization and context checks]
    P --> M[Mock model adapter]
    M --> R[Simulated response]
```

**Knowledge engineering and human review (local metadata workflow)**

```mermaid
flowchart LR
    D[Discovered field metadata] --> P[Select fields and preview]
    P --> L[LangGraph grouping and validation]
    L --> V[Editable entity graph draft]
    V --> H[Reviewer approval]
    H --> R[Published knowledge graph]
```

| Engineering concern | Implemented scope |
| --- | --- |
| Identity and permissions | Administrator-defined roles and source-scoped capabilities; Argon2 password hashing |
| Semantic modeling | Proposed entities and relationships from saved field metadata; review before publication |
| Optional model enrichment | Explicit metadata approval and preview of the provider request |

Local drafts use metadata, not database records. The graph is a reviewed modeling artifact, not a live GraphRAG pipeline. Production SSO, monetary budget enforcement and live graph retrieval are outside this release.

**[Explore the team and knowledge workflow →](https://github.com/Phenominer/cogniforge/blob/main/docs/team-knowledge.md)**

**Independent operator evaluation workflow (runnable offline)**

```mermaid
flowchart LR
    F[Versioned synthetic fixtures] --> E[Deterministic evaluation]
    E --> S[(Local SQLite results)]
    S --> C[Baseline / candidate comparison]
    C --> R[Static HTML report]
```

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

### DocSphere · Intelligent document retrieval

**Python · FAISS · Neo4j · PyTorch · RAG**

A student project exploring semantic document retrieval, graph context and retrieval optimization. Private implementation.

## 02 / Open-source engineering

| Contribution | Scope | Status |
| --- | --- | --- |
| [DevTrack PR #5275](https://github.com/Priyanshu-byte-coder/devtrack/pull/5275) | Offline LLM-summary numerical claim evaluation; regression tests | Closed without merge; AI-assisted |

Review highlighted false positives on valid natural-language repository references. The lesson: test both unsupported numerical claims and valid paraphrases before tightening an evaluator.

## 03 / Technical stack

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

## 04 / How I approach engineering

**Define the problem → choose the architecture → implement → test → measure → explain the trade-offs.**

I want to build AI and backend systems that are reliable, understandable and practical to operate. I keep public claims tied to evidence; private product logic stays private.
