# PROJECT_STATE_P1.md — Person 1 Project State

> **Purpose:** Single verified technical state file for **Person 1 — Ingestion & Retrieval Pipeline** on **Nora / RAGharness**. Updated after each meaningful development session using real implementation and test evidence only.
> **Rule:** Never mark a task `Done` without implementation and passing test evidence. Mark unknown or unimplemented items as `UNVERIFIED`. Do not approve open architecture decisions here.

---

## 1. Project Metadata

| Field | Value |
|---|---|
| **Project Name** | **Nora / RAGharness** |
| **Developer Name** | Elanchezhiyan G (`@Elanchezhiyan01`) |
| **Role** | Person 1 — Ingestion & Retrieval Pipeline (`R1–R10` core; `R11` deferred) |
| **Assigned Responsibilities** | Automatic document ingestion (parse, clean, chunk, dedupe/version, embed, store), embedding interface & built-in local CPU model, keyword index & vector store usage, hybrid retrieval, reranking integration, sufficiency evaluation, stable IDs/metadata, tests, docs, and P1-to-P2 handoff |
| **Last Updated Date** | `2026-12-30` (UTC) |
| **Repository** | https://github.com/saran318/Nora |
| **Current Development Branch** | `elan` *(do not merge into `main` without approval)* |
| **Latest Relevant Commit (Pre-Setup Base)** | `90380ef` (`docs: add RAGharness_Project_Report.pdf`) |
| **GitHub Project Board** | https://github.com/users/saran318/projects/1 *(linked to `saran318/Nora` — API confirms `totalCount: 1`; Board view: https://github.com/users/saran318/projects/1/views/1. Internal board configuration — statuses, Table view, `@Elanchezhiyan01` Write access, and `#1–#10` item statuses — is `UNVERIFIED` via API due to `Resource not accessible by integration`.)* |
| **Collaborator Access** | `@Elanchezhiyan01` verified as repository collaborator with `write` permissions (`pull`, `push`, `triage`; no `maintain`/`admin`) |

### Out of Scope for Person 1 (Do Not Modify)
- **Person 2 (`agent`):** Agent loop, query orchestration, prompts, prompt editor rules, refusal gate, grounding check, lineage recording.
- **Person 3 (`providers`):** Chat LLM clients, external embedding providers, reranker providers, vector DB adapters, hardware profiler, presets, keychain/secrets, fake providers.
- **Person 4 (`ui`, `app_service`, `storage`, `eval`):** Desktop UI, `AppService` facade, trace view, evidence panel, lineage graph store/UI, evaluation runner, packaging (`.exe`).
- **Deferred (`R11`):** Contextual retrieval, GraphRAG, prompt-injection scanner hook before chunking, repeated-query cache (do not start until `R1–R10` are `Done`).

---

## 2. R1–R10 Task Status Matrix

Allowed states: `Backlog` · `Ready` · `In Progress` · `In Review` · `Blocked` · `Done`

| ID | Task | GitHub Issue | Status | Done When (`RAGharness_Person1_Guide.html` §14) | Verified Evidence |
|---|---|---|---|---|---|
| `R1` | Shared interfaces and architecture decisions | [#1](https://github.com/saran318/Nora/issues/1) | `In Progress` | Contract in section 16 signed off | Draft contract exists in `CONTRACTS.md` (v0.1); open decisions listed in `DECISIONS.md`; **team sign-off pending** |
| `R2` | Document parsing | [#2](https://github.com/saran318/Nora/issues/2) | `Backlog` | Sample PDF, DOCX, TXT parse correctly | No implementation yet (`UNVERIFIED`) |
| `R3` | Text cleaning and chunking | [#3](https://github.com/saran318/Nora/issues/3) | `Backlog` | Chunks carry page, offsets, heading path | No implementation yet (`UNVERIFIED`) |
| `R4` | Deduplication and document versioning | [#4](https://github.com/saran318/Nora/issues/4) | `Backlog` | Exact, near, and new-version cases behave correctly | No implementation yet (`UNVERIFIED`) |
| `R5` | Embedding interface and built-in model | [#5](https://github.com/saran318/Nora/issues/5) | `Backlog` | Local model produces vectors; Person 3's providers plug in and switching works | No implementation yet (`UNVERIFIED`) |
| `R6` | Vector storage and keyword index | [#6](https://github.com/saran318/Nora/issues/6) | `Backlog` | Add, query, delete stay in sync | No implementation yet (`UNVERIFIED`) |
| `R7` | Hybrid retrieval | [#7](https://github.com/saran318/Nora/issues/7) | `Backlog` | Returns ranked chunks with metadata | No implementation yet (`UNVERIFIED`) |
| `R8` | Reranking | [#8](https://github.com/saran318/Nora/issues/8) | `Backlog` | Measured gain and latency recorded | No implementation yet (`UNVERIFIED`) |
| `R9` | Sufficiency evaluation | [#9](https://github.com/saran318/Nora/issues/9) | `Backlog` | Calibrated on eval questions | No implementation yet (`UNVERIFIED`) |
| `R10` | Testing, documentation and handoff | [#10](https://github.com/saran318/Nora/issues/10) | `Backlog` | Section 17 checklist complete | No tests or module docs yet (`UNVERIFIED`) |

> *Deferred task `R11` (contextual retrieval, GraphRAG) is intentionally excluded from active GitHub issues until `R1–R10` are `Done`.*

---

## 3. Completed Work

- Documentation and grounding baseline committed on `main` (and branched to `elan`) at `90380ef`: `project.md`, `ARCHITECTURE.md`, `CONTRACTS.md`, `DECISIONS.md`, `RAGharness_Person1–4_Guide.html`, `RAGharness_Project_Report.pdf`.
- Person 1 GitHub collaboration setup completed for repository labels (`person-1`, `rag-pipeline`), `R1–R10` issues ([#1](https://github.com/saran318/Nora/issues/1)–[#10](https://github.com/saran318/Nora/issues/10)) assigned to `@Elanchezhiyan01`, and this state file on branch `elan`.
- GitHub Project created and linked to `saran318/Nora`: https://github.com/users/saran318/projects/1 (internal config `UNVERIFIED` via API).
- **Implementation completed:** None yet (planning phase only).

---

## 4. Work in Progress

- **`R1` ([#1](https://github.com/saran318/Nora/issues/1)) — Shared interfaces and architecture decisions:** `CONTRACTS.md` Draft v0.1 is available for review; awaiting Day-1 sign-off from P1, P2, P3, and P4 and resolution of open decisions affecting P1.

---

## 5. Remaining Work

- Finalize `R1` contract sign-off and record open Day-1 decisions with the team.
- Implement and verify `R2`–`R9` pipeline modules against shared interfaces (starting with fakes from P3 or local stubs where appropriate).
- Execute the full §17 validation checklist, measure `recall@5`, MRR, sufficiency error rates, and ingest/retrieval latency, and complete module README, interface notes, decision log, and Report Handoff (`R10`).
- **GitHub Project verification (`UNVERIFIED` via API):** Confirm in https://github.com/users/saran318/projects/1 that the 6 statuses (`Backlog`, `Ready`, `In Progress`, `In Review`, `Blocked`, `Done`), `Board` + `Table` views, `@Elanchezhiyan01` `Write` access (non-admin), and issues `#1`–`#10` (`#1` → `In Progress`, `#2–#10` → `Backlog`) are configured.

---

## 6. Architecture Decisions and Assumptions

> **Read-only snapshot** from `DECISIONS.md` and `ARCHITECTURE.md`. Do **not** change locked decisions or approve open decisions without team sign-off.

### Locked Baseline Decisions Affecting Person 1
| ID | Summary | Status |
|---|---|---|
| `D-00a` | Scaled-down core scope; defer contextual retrieval, GraphRAG, injection scanner, etc. | `Locked` |
| `D-00b` | Custom Python pipeline (no LlamaIndex / AutoGen engine) | `Locked` |
| `D-00c` | App computes embeddings in code (never vector DB's built-in embedder); one collection per `(provider, model)` | `Locked` |

### Open Day-1 Decisions Affecting Person 1 (Unresolved — Do Not Assume Approved)
| ID | Owner(s) | Decision Needed | Status |
|---|---|---|---|
| `D-02` | P1, P2, P4 | Require `source.start` and `source.end` in retrieval response *(proposed: yes)* | `Proposed` |
| `D-03` | P2, P4 (all) | Finalize exact event type names in shared event envelope | `Proposed` |
| `D-08` | P1, P2 | Sufficiency score scale and initial threshold calibration plan | `Open` |
| `D-09` | P1, P3 | Built-in local embedding model (`bge-small` vs. `MiniLM` via `fastembed`/ONNX; bundled vs. first-run download) | `Open` |
| `D-10` | P1, P4 | First-run Docling model download strategy + PyMuPDF fallback behavior | `Open` |
| `D-11` | P4 (all) | Repo folder layout & Python package manager (`pip`/venv vs. `uv`) | `Open` |

### Key Module Assumptions (`ARCHITECTURE.md` §3)
- `pipeline` may depend on `contracts` and `providers` interfaces (embedder, reranker, vector DB).
- `pipeline` must **never** depend on `ui`, `app_service`, or `agent`.
- Never compare or sum raw vector scores and keyword scores directly; fuse by rank (e.g., RRF).
- Always compare content hash (never filename) for duplicate detection.

---

## 7. Shared Interface Status

> **Source of truth:** `CONTRACTS.md` (Draft v0.1 — pending Day-1 sign-off)

| Contract | Producer / Consumer | Status | Notes |
|---|---|---|---|
| Retrieval (`P2 ↔ P1`) | P1 ↔ P2 | `Draft` | Pending confirmation on `source.start` / `source.end` (`D-02`) |
| Ingestion Progress (`P1 → P4`) | P1 → P4 | `Draft` | Fields: `doc_id`, `doc_version`, `status`, `chunks`, `message` |
| Event Envelope (`All → P4`) | All → P4 | `Draft` | Pending `run.started` / `tool.called` decision (`D-03`) |
| Provider & Embedding (`P3 ↔ P1/P2/P4`) | P3 ↔ P1 | `Draft` | Reranker returns `list[float]` aligned to input order; `"no reranker configured"` is valid |
| Evaluation Question (`P4`) | P4 → P1/P2 | `Draft` | 20–30 answerable and unanswerable questions expected from P4 |

---

## 8. Test Results

**Overall Status:** `UNVERIFIED` — no source code or test suite exists in the repository yet.

| Check (`RAGharness_Person1_Guide.html` §17) | Status | Measured Result / Evidence |
|---|---|---|
| Sample set ingests cleanly (text PDF, scanned PDF, DOCX, table-heavy, corrupted) | `UNVERIFIED` | Not implemented |
| Duplicate skipped; edited file becomes new version | `UNVERIFIED` | Not implemented |
| Switching embedding provider does not mix vectors | `UNVERIFIED` | Not implemented |
| Delete document removes entries from both vector store and keyword index | `UNVERIFIED` | Not implemented |
| `recall@5` on 20–30 eval questions (with & without reranking) | `UNVERIFIED` | Not implemented |
| Sufficiency verdict on answerable & unanswerable questions | `UNVERIFIED` | Not implemented |
| Ingest latency/page & retrieval latency/query on normal laptop | `UNVERIFIED` | Not implemented |

---

## 9. Known Bugs and Limitations

- **No implementation yet** — no runtime bugs recorded (`UNVERIFIED`).
- **Planned technical risks to monitor (from P1 Guide):**
  - Docling first-run model download size and CPU latency; scanned PDFs require OCR (`D-10`).
  - Built-in local embedding model increases `.exe` size if bundled (`D-09`).
  - CPU reranking adds latency — candidate count must be capped and timed.
  - Orphan vectors / stale keyword entries if delete does not drop by `(doc_id, doc_version)` across both stores.
  - Threshold overfitting on sufficiency evaluation — must report both over-refusal and under-refusal.

---

## 10. Blockers and Dependencies

### Setup Limitation (API)
- **GitHub Project API access restricted:** The project https://github.com/users/saran318/projects/1 is created and linked to `saran318/Nora` (`repository.projectsV2.totalCount: 1`), but the connected GitHub App token cannot read or modify its internal fields/items (`FORBIDDEN: Resource not accessible by integration`). Board status updates must be performed in the GitHub UI (or using a token/app with user-level Projects (v2) permissions).

### Technical & Cross-Team Dependencies (`RAGharness_Person1_Guide.html` §16)
| Dependency | Needed From | Impacted Tasks | Status |
|---|---|---|---|
| Agreement on retrieval result semantics & sufficiency verdict | Person 2 | `R1`, `R7`, `R9` | `Open` (draft in `CONTRACTS.md`) |
| Fake providers early; real vector DB adapter, reranker, external embedders | Person 3 | `R5`, `R6`, `R8` | `UNVERIFIED` (not yet delivered) |
| UI hooks for ingest & progress events | Person 4 | `R2`, `R10` | `UNVERIFIED` |
| 20–30 evaluation questions & eval runner | Person 4 | `R8`, `R9`, `R10` | `UNVERIFIED` |
| Day-1 repo layout & package manager decision (`D-11`) | Person 4 / All | `R2–R10` | `Open` |

---

## 11. Deliverables Ready for Person 2 Integration (P1 → P2 Handoff)

> **Integration Readiness Verdict:** **NOT READY** *(Draft contract available for P2 mock/fake development; live P1 implementation not started.)*

| Handoff Item | Status | Current Detail / Contract Reference |
|---|---|---|
| **Retrieval interface** | `Draft` / Not implemented | Single runtime boundary between P1 and P2 (`CONTRACTS.md` §2). Signature/module path `UNVERIFIED` pending `D-11` and `R7` implementation. |
| **Retrieval request schema** | `Draft` | `{ "query": "string", "top_k": 5, "filters": { "doc_ids": ["d_12"] } }` (`filters` optional; `doc_versions` optional if needed). |
| **Retrieval response schema** | `Draft` | `{ "chunks": [{ "chunk_id", "doc_id", "doc_version", "text", "score", "source": { "file", "page", "start", "end" } }], "sufficiency": { "enough", "score", "reason" } }`. |
| **Sufficiency evaluation logic** | Not implemented (`UNVERIFIED`) | Planned (`R9`): simple signals first (top score, score gap, query term coverage); model check only if needed; threshold calibrated on eval set (`D-08`). |
| **Chunk ID format** | `Draft` | String example `"c_880"`. Rule: stable ID within a document version; never reuse for different text (`CONTRACTS.md` §1). Generator not implemented yet. |
| **Document ID and versioning** | `Draft` | `doc_id` string example `"d_12"` (stable across versions); `doc_version` monotonic int starting at `1` (`CONTRACTS.md` §1). Not implemented yet. |
| **Source metadata** | `Draft` (`D-02` pending) | `{ "file": "a.pdf", "page": 4, "start": 120, "end": 640 }`. **Pending sign-off:** keep `start` and `end` as required fields for P4 Evidence Lineage Graph. |
| **Retrieval error handling** | `UNVERIFIED` | Standard P3 error categories exist in `CONTRACTS.md` §7 (`bad_key`, `rate_limit`, `timeout`, `model_not_found`, `server_error`); P1 retrieval-specific error contract not yet implemented or signed off. |
| **Sample retrieval responses** | Contract example only *(no live output)* | See JSON example below from `CONTRACTS.md` §2. |
| **Relevant implementation file paths** | `UNVERIFIED` | None exist yet (planned module folder: `pipeline` per `ARCHITECTURE.md` §3, pending `D-11`). |
| **Integration test results** | `UNVERIFIED` | None run yet. |

### Contract Example Response (NOT Live Pipeline Output)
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

---

## 12. Project State Maintenance Protocol

Elan's coding agent must execute this protocol after each meaningful development session to keep both **`PROJECT_STATE_P1.md`** and **GitHub Project task statuses** accurate:

1. **Inspect** the actual implementation and `git status` / `git diff` on branch `elan`.
2. **Identify** completed, modified, and still-missing work against `R1–R10` acceptance criteria.
3. **Run** relevant tests (and eval/latency checks when applicable) and capture exact output.
4. **Update `PROJECT_STATE_P1.md`** with verified results, updated file paths, commit hash, test results, P1-to-P2 handoff readiness, and development history (leave unverified items marked `UNVERIFIED`).
5. **Update corresponding GitHub Project / issue task statuses** (`Backlog` / `Ready` / `In Progress` / `In Review` / `Blocked` / `Done`) — move to `Done` *only* when acceptance criteria are met, tests pass, README is updated, and work is committed.
6. **Record** blockers (naming the blocking person) and unresolved architecture decisions without approving open decisions unilaterally.
7. **Commit and push** the state update to **`origin/elan`** only when authorized. Do **not** merge into `main` without approval.

---

## 13. Latest Relevant Commit

- **Pre-setup baseline commit:** `90380ef` (`docs: add RAGharness_Project_Report.pdf`)
- **State file initialization:** Check `git log -n 1 --oneline` on branch `elan` after pulling latest `origin/elan`.

---

## 14. Next Development Actions

1. **Verify GitHub Project configuration** at https://github.com/users/saran318/projects/1 (confirm 6 statuses: `Backlog`, `Ready`, `In Progress`, `In Review`, `Blocked`, `Done`; `Board` + `Table` views; `@Elanchezhiyan01` `Write` access non-admin; issues `#1`–`#10` added with `R1` → `In Progress` and `R2–R10` → `Backlog`).
2. **Resolve `R1` ([#1](https://github.com/saran318/Nora/issues/1)):** Sign off `CONTRACTS.md` v0.1 with P2, P3, and P4, and resolve open decisions `D-02`, `D-03`, `D-08`, `D-09`, `D-10`, and `D-11`.
3. **Confirm repo folder layout & Python setup (`D-11`)** with Person 4 before creating code files.
4. **Begin `R2` ([#2](https://github.com/saran318/Nora/issues/2)) and `R5` ([#5](https://github.com/saran318/Nora/issues/5))** once `R1` and `D-09`/`D-10`/`D-11` are agreed.

---

## 15. Development History

| Date (UTC) | Branch / Commit | Summary |
|---|---|---|
| `2026-12-29` | `main`, `elan` @ `90380ef` | Planning baseline complete (`project.md`, `ARCHITECTURE.md`, `CONTRACTS.md`, `DECISIONS.md`, P1–P4 HTML guides, project report PDF). No code yet. |
| `2026-12-30` | `elan` @ `87e36b8` | Initialized `PROJECT_STATE_P1.md`; created labels (`person-1`, `rag-pipeline`) and issues `#1`–`#10` (`R1–R10`) assigned to `@Elanchezhiyan01`. GitHub Project creation blocked by integration permissions (`createProjectV2` `FORBIDDEN`). |
| `2026-12-30` | `elan` *(this commit)* | Recorded user-created GitHub Project URL (https://github.com/users/saran318/projects/1, linked to `saran318/Nora` confirmed via `repository.projectsV2.totalCount: 1`); internal board config marked `UNVERIFIED` via API. |
