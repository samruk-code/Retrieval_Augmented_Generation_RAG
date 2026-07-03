# Retrieval-Augmented Generation (RAG)

Completed coursework from the **[Retrieval Augmented Generation (RAG)](https://www.deeplearning.ai/courses/retrieval-augmented-generation-rag/)** course by [DeepLearning.AI](https://www.deeplearning.ai/), taught by **Zain Hasan** (Senior AI/ML Developer Relations Engineer, Together.ai).

> Build production-ready RAG applications — from architecture and retrieval techniques to vector databases, agentic pipelines, evaluation, and observability.

---

## Course Overview

| Detail | Info |
|---|---|
| Platform | DeepLearning.AI / Coursera |
| Level | Intermediate |
| Instructor | Zain Hasan |
| Format | 5 modules · graded + ungraded labs |
| Models | `Llama-3.2-3B-Instruct-Turbo` · `Llama-3.1-8B-Instruct-Turbo` (via Together.ai) |

## Repository Structure

```
W1/ … W5/          One folder per module
├── Lab*/          Ungraded practice labs
└── Graded Lab/    Graded programming assignment (notebook + unit tests + app code)
```

---

## Graded Labs

### 🗞️ Week 1 — Introduction to RAG Systems

`W1/Graded Lab 1/C1M1_Assignment.ipynb`

Built a first end-to-end RAG pipeline over a **BBC News dataset**: retrieve the most relevant articles for a query, format them into a context block, inject the context into a prompt, and compare LLM answers **with vs. without RAG**.

**Graded exercises:** `get_relevant_data` · `format_relevant_data` — then assembled with `generate_final_prompt` and `llm_call` into the full pipeline

```mermaid
flowchart LR
    Q([User query]) --> R["get_relevant_data<br/>(top-k retrieval)"]
    R --> F["format_relevant_data<br/>(context block)"]
    F --> P["generate_final_prompt"]
    Q --> P
    P --> L["LLM call<br/>(Llama 3.1 8B)"]
    L --> A([Grounded answer])
    Q -.->|use_rag = False| L
```

---

### 🔍 Week 2 — Implementing Retriever Functions

`W2/Graded Lab 2/C1M2_Assignment.ipynb`

Implemented the three core retrieval strategies from scratch on the news corpus and plugged each one into the RAG pipeline to compare answer quality:

- **BM25** keyword retrieval
- **Semantic search** with sentence embeddings + cosine similarity
- **Reciprocal Rank Fusion (RRF)** to merge both rankings into a hybrid result

**Graded exercises:** `bm25_retrieve` · `semantic_search_retrieve` · `reciprocal_rank_fusion`

```mermaid
flowchart LR
    Q([User query]) --> B["BM25 retrieve<br/>(keyword ranking)"]
    Q --> S["Semantic search<br/>(embeddings + cosine)"]
    B --> RRF["Reciprocal Rank Fusion<br/>score = Σ 1/(K + rank)"]
    S --> RRF
    RRF --> C["Top-k fused documents"]
    C --> P["Final prompt"] --> L["LLM"] --> A([Answer])
```

---

### 🗄️ Week 3 — RAG with a Vector Database

`W3/Graded Lab/C1M3_Assignment.ipynb`

Replaced hand-rolled retrieval with **Weaviate** running locally, querying a BBC news collection through its API — then wired the best strategy back into the full RAG system served with **Flask**.

- Metadata **filtering** on collection properties
- **Semantic**, **BM25**, and **hybrid** search (alpha-weighted blend)
- **Reranking** of semantic results with a reranker model

**Graded exercises:** `filter_by_metadata` · `semantic_search_retrieve` · `bm25_retrieve` · `hybrid_retrieve` · `semantic_search_with_reranking`

```mermaid
flowchart LR
    Q([User query]) --> W[("Weaviate<br/>vector DB")]
    subgraph STRAT["Search strategies"]
        W --> M["Metadata filter"]
        W --> SS["Semantic search"]
        W --> BM["BM25 search"]
        W --> H["Hybrid search (α blend)"]
    end
    SS --> RR["Reranker"]
    M & BM & H & RR --> CTX["Context"]
    CTX --> P["Final prompt"] --> L["LLM"] --> A([Answer])
```

---

### 👗 Week 4 — Developing a RAG-Based Chatbot

`W4/Graded Lab/C1M4_Assignment.ipynb`

Built an **agentic, multi-step chatbot** for a fictional clothing store, *Fashion Forward Hub*, backed by two Weaviate collections (**Products** catalog + **FAQ**). The LLM itself routes each query, decides the task nature, extracts structured metadata as JSON, and builds Weaviate filters dynamically.

**Graded exercises:** `check_if_faq_or_product` · `query_on_faq` · `decide_task_nature` · `get_params_for_task` · `generate_metadata_from_query` — assembled into the final `answer_query` function

```mermaid
flowchart TD
    Q([User query]) --> RT{"Route:<br/>FAQ or Product?"}
    RT -->|FAQ| FAQ["query_on_faq<br/>(FAQ collection)"]
    RT -->|Product| TN{"Task nature:<br/>creative or technical?"}
    TN --> PAR["get_params_for_task<br/>(temperature, top-p …)"]
    PAR --> MD["generate_metadata_from_query<br/>(LLM → JSON)"]
    MD --> FLT["Build Weaviate filters"]
    FLT --> PC[("Products<br/>collection")]
    PC --> CTX["Items context"]
    CTX --> ANS["answer_query"]
    FAQ --> ANS
    ANS --> UI(["💬 ChatBot UI (Flask)"])
```

---

### 📈 Week 5 — Improving a RAG System (Production & Observability)

`W5/GradedLab/C1M5_Assignment.ipynb`

Instrumented the Week 4 chatbot with **Arize Phoenix** tracing (OpenTelemetry) and optimized it for production: every pipeline step is traced with token counts and per-model **cost tracking**, and each routing function gets a **simplified prompt mode** that cuts token usage while preserving accuracy — verified by comparing traces.

**Graded exercises:** refactored `check_if_faq_or_product` · `query_on_faq` · `decide_task_nature` · `get_relevant_products_from_query` with `simplified` prompts + telemetry spans

```mermaid
flowchart TD
    Q([User query]) --> PIPE["Agentic RAG pipeline<br/>(routing → retrieval → generation)"]
    PIPE --> ANS([Answer])
    PIPE -.->|OpenTelemetry spans| PX["Phoenix dashboard"]
    PX --> TOK["Token usage"]
    PX --> COST["Cost per model"]
    PX --> LAT["Latency & traces"]
    TOK & COST --> OPT["Simplified prompts<br/>(fewer tokens, same accuracy)"]
    OPT -.-> PIPE
```

---

## Skills Demonstrated

- End-to-end RAG pipeline design (retrieval → context → prompt → generation)
- Keyword (BM25), semantic, and hybrid retrieval with Reciprocal Rank Fusion
- Vector database integration with **Weaviate** — filtering, hybrid search, reranking
- Agentic RAG: LLM-driven routing, structured JSON extraction, dynamic filters
- Prompt engineering and generation-parameter tuning per task type
- Observability with **Arize Phoenix** / OpenTelemetry — tracing, token & cost monitoring
- Serving chatbots with **Flask**

## Tech Stack

`Python` · `Jupyter` · `Weaviate` · `Together.ai (Llama 3.x)` · `Flask` · `Arize Phoenix` · `OpenTelemetry` · `pandas` · `scikit-learn`
