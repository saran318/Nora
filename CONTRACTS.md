# RAGharness — Shared Integration Contracts (`CONTRACTS.md`)

> **Status:** Draft v0.1 — Pending Day-1 sign-off (`R1` / `A1` / `V1` / `L1`).
> **Rule:** Changes to any schema, field name, or event type here must be agreed across affected owners (and approved by Person 4 / Integration Lead) before merging.
> **Scope:** Scaled-down core + Hardware Profiler + Prompt Editor. Deferred features are excluded from these contracts until `R1–R10`, `A1–A11`, `V1–V9`, and `L1–L12` are Done.

This document is the single source of truth that allows **Person 1 (Retrieval)** and **Person 2 (Agent Core)** — along with Person 3 and Person 4 — to build in parallel against fakes/mocks and integrate cleanly.

---

## 1. Stable IDs & Conventions

| ID | Format Example | Producer | Rule |
|---|---|---|---|
| `doc_id` | `"d_12"` | P1 | Stable identity for a logical document across versions |
| `doc_version` | `2` (int) | P1 | Monotonic integer starting at `1`; incremented on content update |
| `chunk_id` | `"c_880"` | P1 | Stable ID for a chunk within a document version (never reuse for different text) |
| `run_id` | `"r_501"` | P4 / P2 | Unique ID for one user question / execution run |
| `provider_id` | `"p_1"` | P3 | Unique ID for a saved provider entry |
| `prompt_id` | `"grounded"` | P2 | Stable identifier for a prompt template |
| `question_id` | `"q_07"` | P4 | Unique ID for an evaluation question |
| `ts` | `"2025-01-01T12:00:00Z"` | Producer | ISO-8601 UTC timestamp |

> **Critical lineage rule:** `chunk_id`, `doc_id`, `doc_version`, and character offsets (`start`, `end`) are depended on by Person 4's Evidence Lineage Graph. Never change their meaning without notifying P4.

---

## 2. Retrieval Contract (`P2 ↔ P1`)

This is the **only runtime boundary** between Person 2 (Agent Core) and Person 1 (Retrieval Pipeline).

### Request (`P2 → P1`)
```json
{
  "query": "string",
  "top_k": 5,
  "filters": {
    "doc_ids": ["d_12"]
  }
}
```

| Field | Type | Required | Notes |
|---|---|---|---|
| `query` | `string` | Yes | Standalone search query (rewritten by P2 when needed) |
| `top_k` | `int` | Yes | Number of final chunks to return after hybrid search + optional rerank |
| `filters` | `object` | No | Optional filter; supports `doc_ids: list[str]` (and `doc_versions` if needed) |

### Response (`P1 → P2`)
```json
{
  "chunks": [
    {
      "chunk_id": "c_880",
      "doc_id": "d_12",
      "doc_version": 2,
      "text": "string",
      "score": 0.82,
      "source": {
        "file": "a.pdf",
        "page": 4,
        "start": 120,
        "end": 640
      }
    }
  ],
  "sufficiency": {
    "enough": true,
    "score": 0.74,
    "reason": "string"
  }
}
```

| Field | Type | Required | Notes |
|---|---|---|---|
| `chunks[].chunk_id` | `string` | Yes | Used by P2 for citation tags (`[c_880]`) and by P4 for lineage |
| `chunks[].doc_id` | `string` | Yes | Logical document ID |
| `chunks[].doc_version` | `int` | Yes | Document version that produced this chunk |
| `chunks[].text` | `string` | Yes | Clean passage text |
| `chunks[].score` | `float` | Yes | Final relevance score (post-fusion or post-rerank) |
| `chunks[].source.file` | `string` | Yes | Original filename |
| `chunks[].source.page` | `int` | Yes | 1-indexed page number (or `null` for non-paginated formats if agreed) |
| `chunks[].source.start` | `int` | Yes* | Start character offset (*see Alignment Note below*) |
| `chunks[].source.end` | `int` | Yes* | End character offset (*see Alignment Note below*) |
| `sufficiency.enough` | `bool` | Yes | P2's Refusal Gate refuses without calling the LLM if `false` or `chunks` is empty |
| `sufficiency.score` | `float` | Yes | Numeric confidence score for logging & calibration |
| `sufficiency.reason` | `string` | Yes | Short human-readable explanation |

> **Alignment Note (`D-02` in `DECISIONS.md`):** P1's guide includes `source.start` and `source.end`; P2's snippet omits them. Both P1 and P2 should adopt the full shape **with `start` and `end`** so P4's lineage store gets complete offsets.

---

## 3. Ingestion Progress Event (`P1 → P4`)

Emitted as background ingestion progresses for each file.

```json
{
  "doc_id": "d_12",
  "doc_version": 2,
  "status": "parsing|chunking|embedding|stored|duplicate|failed",
  "chunks": 148,
  "message": "human-readable detail or error"
}
```

| Status | Meaning |
|---|---|
| `parsing` | Extracting text, tables, and page map |
| `chunking` | Splitting into structure-aware chunks with offsets |
| `embedding` | Generating vectors with active embedding model |
| `stored` | Committed to both vector store and keyword index |
| `duplicate` | Exact content hash match found — skipped |
| `failed` | File-level error; batch continues for other files |

---

## 4. Shared Event Envelope (`All → P4 UI & Trace View`)

Every event sent to `AppService`, the UI, or the trace store uses this envelope:

```json
{
  "run_id": "r_501",
  "type": "ingest.progress|retrieval.done|gate.decision|answer.token|answer.done|check.done|error",
  "ts": "2025-01-01T12:00:00Z",
  "data": {}
}
```

### Event Mapping (`D-03` in `DECISIONS.md` — confirm final names with P4)
| Envelope `type` (P4 guide) | P2 Runtime Concept | Key Payload (`data`) |
|---|---|---|
| `ingest.progress` | — (P1 event) | Ingestion progress object (Section 3) |
| `retrieval.done` | `tool result` | `query`, `rewritten_query`, `chunks`, `sufficiency`, `latency_ms` |
| `gate.decision` | `refused` / proceed | `gate` (`"answered"|"refused"`), `score`, `reason` |
| `answer.token` | `token streamed` | `token` text fragment |
| `answer.done` | `answer ready` | `answer`, `citations`, `prompt`, `tokens`, `latency_ms` |
| `check.done` | grounding check complete | `claims`, `grounding_score` |
| `error` | `failed` | `code`, `message`, `recoverable` |
| _TBD: `run.started`?_ | `started` | `question`, `prompt` |
| _TBD: `tool.called`?_ | `tool called` | `tool`, `args` |

---

## 5. Evidence Lineage Record (`P2 → P4`)

Captured by Person 2 at **answer time** and sent to Person 4's SQLite lineage store.

```json
{
  "run_id": "r_501",
  "question": "string",
  "prompt": {
    "id": "grounded",
    "version": 3
  },
  "gate": "answered|refused",
  "retrieved": [
    { "chunk_id": "c_880", "doc_version": 2 }
  ],
  "claims": [
    {
      "text": "string",
      "label": "supported|partial|unsupported",
      "chunk_ids": ["c_880"]
    }
  ]
}
```

| Rule | Detail |
|---|---|
| `gate == "refused"` | `claims` is empty (`[]`); `retrieved` still records what was checked |
| Grounding check off | `claims` may be empty or contain citation-only links (confirm in `D-05`) |
| Label values | Exactly one of `supported`, `partial`, `unsupported` |
| Chunk versions | Must match the `doc_version` returned by P1 at retrieval time |

---

## 6. Prompt Editor API (`P2 ↔ P4`)

Person 2 owns all validation, versioning, locked-block protection, and test-run logic. Person 4's screen only displays and invokes these operations through `AppService`.

### Data Shapes
```json
// prompt object
{
  "id": "grounded",
  "version": 3,
  "locked": "string (read-only grounding, citation & data-only rules)",
  "editable": "string (user-editable tone, structure & formatting)",
  "variables": ["context", "question"],
  "note": "string (change note for this version)"
}

// validate response
{
  "ok": false,
  "errors": ["missing {context}"]
}

// test response
{
  "answer": "string",
  "grounding_score": 0.9,
  "tokens": 1200
}
```

### Required Operations
| Operation | Purpose |
|---|---|
| `list` | List all prompts with ID, active version, built-in vs. custom flag |
| `get` | Fetch a specific prompt (and optionally a historical version) |
| `duplicate` | Clone a read-only built-in prompt into an editable custom copy |
| `validate` | Check required variables (`{context}`, `{question}`), reject unknown variables, verify locked block is intact |
| `test` | Run edited prompt on a sample question and return `answer`, `grounding_score`, `tokens` |
| `save` | Validate and persist as a **new version** with a short `note` (blocked if invalid) |
| `set_default` | Mark a prompt/version as the active default |
| `reset` | Restore the built-in default prompt |

---

## 7. Provider & Embedding Contracts (`P3`, `P1`)

### Saved Provider Config & Test Result (`P3`)
```json
{
  "id": "p_1",
  "kind": "llm|embedding|reranker|vector_db",
  "name": "string",
  "endpoint": "https://...",
  "model": "string",
  "secret_ref": "keychain:p_1",
  "options": {}
}

// test result
{
  "ok": true,
  "latency_ms": 420,
  "detail": "string",
  "vector_size": 1024
}
```

- **Secrets rule:** API keys live only in the OS secure store (Windows Credential Manager) referenced by `secret_ref`. Never written to config files, traces, or logs.
- **Standard error categories (P3 → P2/P1/P4):** `bad_key`, `rate_limit`, `timeout`, `model_not_found`, `server_error`.
- **Embedding split:** P1 defines the embedding interface + built-in local CPU model; P3 implements external API embedding providers against it and lists the built-in model as a selectable entry. Vectors are computed by app code (never the DB's built-in embedder).
- **Reranker interface:** input `(query, list[passage_text])` → output `list[float]` (one score per passage, same order). `"no reranker configured"` is a normal state.

---

## 8. Hardware Profile & Recommendation (`P3 → P4`)

```json
// profile
{
  "cpu_cores": 8,
  "ram_gb": 16,
  "gpu": { "name": "string", "vram_gb": 6 },
  "disk_free_gb": 120,
  "tier": "low|mid|high"
}

// recommendation
{
  "chat": { "provider": "string", "model": "string" },
  "embedding": { "provider": "string", "model": "string" },
  "vector_db": "chroma",
  "notes": ["why each choice"]
}
```

> Failed GPU detection must return `"unknown"` (or `null`), never crash.

---

## 9. Evaluation Question (`P4`)

```json
{
  "id": "q_07",
  "question": "string",
  "answerable": true,
  "expected_facts": ["string"],
  "expected_sources": [
    { "file": "a.pdf", "page": 4 }
  ]
}
```

---

## 10. Sign-Off Tracker

| Contract | Owners | Status |
|---|---|---|
| Retrieval (`P2 ↔ P1`) | P1, P2 | Draft — pending P1 confirmation on `start`/`end` |
| Event Envelope (`All → P4`) | P1, P2, P3, P4 | Draft — pending `run.started`/`tool.called` check |
| Ingestion Progress (`P1 → P4`) | P1, P4 | Draft |
| Lineage Record (`P2 → P4`) | P2, P4 | Draft |
| Prompt Editor API (`P2 ↔ P4`) | P2, P4 | Draft |
| Provider & Embedding (`P3 ↔ P1/P2/P4`) | P1, P2, P3, P4 | Draft |
| Hardware Profile (`P3 → P4`) | P3, P4 | Draft |
| Evaluation Question (`P4`) | P4 (+ P1, P2) | Draft |
