# RAGharness — Architecture & Dependency Rules (`ARCHITECTURE.md`)

> **Status:** Draft v0.1 — Grounding baseline (no code initialized yet).
> **Scope:** Scaled-down core + Hardware Profiler + Prompt Editor.

---

## 1. Layered Architecture

RAGharness runs as a single local Windows desktop application with strict layer separation. External services sit behind shared interfaces so providers, embedding models, and vector stores can be swapped without touching the core logic.

```text
┌────────────────────────────────────────────────────────────────────┐
│  Desktop UI (Person 4 — PySide6)                                   │
│  Chat · Documents · Evidence Panel · Lineage · Trace · Settings    │
│  (Providers, Hardware Profile, Prompt Editor)                      │
└───────────────────────────────┬────────────────────────────────────┘
                                │ calls & events ONLY
                                ▼
┌────────────────────────────────────────────────────────────────────┐
│  AppService Facade (Person 4)                                      │
│  Background workers · Event bus · Orchestrates modules             │
└───────────┬──────────────────────────┬───────────────────────┬─────┘
            │                          │                       │
            ▼                          ▼                       ▼
┌───────────────────────┐  ┌───────────────────────┐  ┌──────────────────┐
│  Ingestion &          │  │  Agent Core &         │  │  Providers,      │
│  Retrieval Pipeline   │  │  Grounding            │  │  Hardware &      │
│  (Person 1)           │  │  (Person 2 — US)      │  │  Presets         │
│                       │  │                       │  │  (Person 3)      │
│  • Parser (Docling)   │  │  • Runtime & State    │  │  • LLM clients   │
│  • Chunker & cleaner  │  │  • Execution loop     │  │  • Ext. embeds   │
│  • Dedupe & versions  │  │  • Query orchestrator │  │  • Rerankers     │
│  • Built-in embedder  │  │  • Prompt builder     │  │  • Vector DBs    │
│  • Keyword idx (FTS)  │  │  • Refusal gate       │  │  • Fake provs    │
│  • Hybrid + rerank    │  │  • Grounding checker  │  │  • HW profiler   │
│  • Sufficiency check  │  │  • Prompt registry &  │  │  • Presets &     │
│                       │  │    editor rules API   │  │    keychain      │
│                       │  │  • Lineage recorder   │  │                  │
└───────────┬───────────┘  └───────────┬───────────┘  └────────┬─────────┘
            │                          │                       │
            └──────────────────────────┼───────────────────────┘
                                       ▼
┌────────────────────────────────────────────────────────────────────┐
│  Shared Contracts & Schemas (CONTRACTS.md / Pydantic models)       │
│  IDs · Retrieval DTOs · Event Envelope · Lineage · Prompt · Config │
└────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌────────────────────────────────────────────────────────────────────┐
│  Local Persistence                                                 │
│  • Vector DB (ChromaDB default, LanceDB optional)                  │
│  • Keyword Index (SQLite FTS5 / BM25)                              │
│  • App SQLite DB (metadata, lineage graph, traces, eval results)   │
│  • OS Secure Store (Windows Credential Manager via keyring)        │
│  • Prompt files (versioned JSON/YAML)                              │
└────────────────────────────────────────────────────────────────────┘
```

---

## 2. End-to-End Flows

### 2.1 Document Ingestion (Automatic, Background)
1. User adds file via UI → `AppService.add_source()`.
2. P1 checks exact content hash (skip if duplicate) and near-duplicate/version status.
3. P1 parses (Docling + lightweight fallback), cleans, and chunks with stable IDs + `doc_version` + page + character offsets.
4. P1 computes embeddings (app code, never the DB's built-in embedder) and writes to **both** the vector store (via P3 adapter) and the keyword index.
5. P1 emits `ingest.progress` events (`parsing → chunking → embedding → stored | duplicate | failed`).
6. On a document **update**, P4's lineage store compares old vs. new passages by text hash and marks dependent claims/answers as **possibly affected**.

### 2.2 Question Answering (Grounded Agentic RAG)
1. User asks a question → `AppService.ask()` (runs in background worker).
2. P2 **Query Orchestrator** classifies (small talk vs. document question), rewrites follow-ups using history, and splits multi-part questions if needed.
3. P2 **Execution Loop** calls P1's retrieval interface with the query.
4. P1 runs hybrid search (vector + keyword fused by rank / RRF), optional rerank (via P3), and **sufficiency check**.
5. P2 **Refusal Gate** checks the result *before* calling the LLM:
   - No chunks or `sufficiency.enough == false` → emit `gate.decision (refused)` and return a clear "not found in your documents" message.
   - Otherwise → proceed.
6. P2 **Prompt Builder** fills the grounded prompt (locked rules + numbered delimited source blocks with `chunk_id` + editable section + history + question) within token budget.
7. P2 calls the chat model through P3's normalized interface and streams `answer.token` events.
8. (If enabled) P2 **Grounding Checker** splits the answer into claims, runs cheap code checks first, then model checks as needed, and labels each claim `supported | partial | unsupported`.
9. P2 **Lineage Recorder** emits the finished lineage record to P4's SQLite lineage store.
10. UI displays the answer, citations, grounding badge, evidence panel, and trace timeline.

---

## 3. Module Ownership & Boundaries

| Module | Owner | Allowed to Depend On | Must NEVER Depend On |
|---|---|---|---|
| `contracts` | Shared (P4 leads) | stdlib, Pydantic | Any module below |
| `providers` (+ `fakes`, `hardware`, `presets`) | **Person 3** | `contracts`, P1 embedding interface | UI, `AppService`, `agent`, `pipeline` internals |
| `pipeline` (ingestion & retrieval) | **Person 1** | `contracts`, `providers` interfaces (embedder, reranker, vector DB) | UI, `AppService`, `agent` |
| `agent` (runtime, grounding, prompt rules, lineage recorder) | **Person 2 (Us)** | `contracts`, retrieval interface, LLM interface, event emitter | UI, `AppService`, concrete P1/P3 implementations |
| `storage` (lineage store, trace store, staleness) | **Person 4** | `contracts`, SQLite | UI |
| `eval` (question set, metrics, runner) | **Person 4** | `contracts`, `AppService` or headless `pipeline`+`agent` | UI |
| `app_service` (facade) | **Person 4** | `contracts`, `pipeline`, `agent`, `providers`, `storage` | UI widgets |
| `ui` (desktop screens) | **Person 4** | `app_service`, `contracts` (display DTOs only) | `pipeline`, `agent`, `providers`, `storage` directly |

> **CI Enforcement Target:** Add `import-linter` rules matching the table above so violating imports fail automatically on PRs.

---

## 4. Person 2 Internal Layout (Conceptual — No Code Yet)

The `agent` module should stay small, modular, and completely runnable headless (no PySide6 imports):

- **State & Events** — Run state (`messages`, `step_count`, `retrieved_chunks`, `active_prompt_version`, `cancelled`) + event emitter wrapper using `CONTRACTS.md` envelope.
- **Orchestrator** — Small-talk vs. retrieval classifier, follow-up rewriter, multi-part splitter, chunk deduplicator.
- **Execution Loop** — `call_model` ↔ `call_retrieval` loop with hard stop rules (final answer, max steps, repeated identical query, error, user cancel) and 1 retry on malformed tool request.
- **Prompt Builder** — Combines locked block + editable block + delimited `[chunk_id]` source blocks + token-budget trimming (drop lowest-ranked chunks first, never rules).
- **Prompt Registry & Editor Rules** — File-based versioned store, read-only built-in defaults, variable validator (`{context}`, `{question}` required; unknown rejected), locked-block guard, `test`-on-sample-question runner, and CRUD/reset API for P4.
- **Refusal Gate** — Pre-generation rule checking chunk count and `sufficiency.enough`; emits decision and user-helpful refusal message.
- **Grounding Checker** — Optional post-generation claim splitter + code-first checks (citation tag exists, numbers match source) + optional model verification → `supported | partial | unsupported`.
- **Lineage Recorder** — Assembles the `CONTRACTS.md` lineage record at answer time and emits/returns it to P4.

---

## 5. Key Architectural Constraints

1. **Custom pipeline & agent loop** (no LlamaIndex / AutoGen engine) so retrieval, refusal, grounding, lineage, and trace stay under explicit control and can be measured separately.
2. **UI-free core** — Every long task runs in a background worker and communicates via events.
3. **One collection per `(provider, model)`** — Never mix vectors from different embedding models; never use a vector DB's built-in embedder.
4. **Prompt-injection baseline** — While the dedicated scanner is deferred, retrieved passages are always placed in clear delimiters and treated explicitly as *data, never instructions*.
5. **Secrets hygiene** — API keys stay in Windows Credential Manager via `keyring` and are never written to config files, logs, or traces.
6. **Staleness wording** — Always label changed-source answers as **"may be affected"**, never "wrong".
7. **Deferred features stay out** — MCP tools, skills, plan/agent mode, context compaction, KV cache, long-term memory, GraphRAG, contextual retrieval, permission prompts, runtime guardrails, injection scanner, OpenTelemetry export, and trajectory evals are excluded until the core passes validation.

---

## 6. `AppService` Surface (Draft from Person 4 Guide)

| Area | Methods |
|---|---|
| Documents | `add_source`, `list_sources`, `delete_source` |
| Chat / Agent | `ask`, `cancel` |
| Lineage | `list_lineage`, `find_affected_answers` |
| Prompts | `list_prompts`, `validate_prompt`, `test_prompt`, `save_prompt` *(plus `get`, `duplicate`, `set_default`, `reset`)* |
| Hardware | `get_hardware_profile`, `get_recommendation`, `apply_recommended_setup` |
| Providers | `list_providers`, `save_provider`, `test_provider` |
| Evaluation | `run_eval` |
