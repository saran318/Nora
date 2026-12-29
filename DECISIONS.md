# RAGharness — Decision Log (`DECISIONS.md`)

> Purpose: Record key Day-1 and implementation decisions **with the reason why**, so the team stays aligned and viva/report answers are backed by clear trade-offs.
> Status values: `Proposed` · `Locked` · `Superseded` · `Open`

---

## Locked Baseline Decisions (from Guides & Report)

| ID | Date | Owner | Decision | Why | Status |
|---|---|---|---|---|---|
| `D-00a` | 2026-12-29 | All | **Scaled-down scope** (core + hardware profiler + prompt editor); defer MCP, skills, plan/agent mode, compaction, memory, GraphRAG, permissions, injection scanner, OTel, trajectory evals | Keeps delivery realistic for a 4-role project; core quality, grounding, lineage, and eval come first | Locked |
| `D-00b` | 2026-12-29 | All | **Custom Python pipeline & agent loop** (no LlamaIndex / AutoGen engine) | Full control over retrieval, refusal gate, grounding check, lineage IDs, and per-step measurement | Locked |
| `D-00c` | 2026-12-29 | P1 / P3 | **App computes embeddings**, never the vector DB's built-in embedder; one collection per `(provider, model)` | Keeps vector stores swappable and prevents mixing incompatible vector spaces | Locked |
| `D-00d` | 2026-12-29 | P2 | **Code-level refusal gate before generation** (no chunks or `sufficiency.enough == false` → refuse without calling LLM) | Prevents hallucination on missing evidence and saves tokens/latency | Locked |
| `D-00e` | 2026-12-29 | P2 | **Prompt split into locked block + editable block** with strict validation (`{context}`, `{question}` required; unknown vars rejected; built-ins read-only) | Lets users customize tone/format safely without breaking grounding or citation rules | Locked |
| `D-00f` | 2026-12-29 | P2 | **Data-only source delimiters** as baseline prompt-injection defense while scanner is deferred | Protects against `"ignore your rules"` text embedded in documents without delaying core delivery | Locked |
| `D-00g` | 2026-12-29 | P4 | **Single `AppService` facade** between UI and core modules; headless agent core (no UI imports) | Keeps screens thin and makes evaluation/unit testing possible without launching PySide6 | Locked |
| `D-00h` | 2026-12-29 | P3 | **OS secure store (Windows Credential Manager via `keyring`)** for API keys | Keys never appear in config files, logs, or repo | Locked |
| `D-00i` | 2026-12-29 | P4 | **Label changed-source answers `"may be affected"`**, never `"wrong"` | System knows the evidence changed, not that the prior answer is factually incorrect | Locked |

---

## Open Day-1 Decisions (Lock Before Coding)

| ID | Owner(s) | Question / Choice | Options / Proposed Default | Status |
|---|---|---|---|---|
| `D-01` | Central | **Member assignments** for the two members under `Nora-central` | Map names to P1 / P3 / P4 roles | Open |
| `D-02` | P1, P2, P4 | **Include `source.start` & `source.end` in retrieval response?** | **Proposed:** Yes (required) — P1 already specifies them and P4's lineage graph needs offsets | Proposed |
| `D-03` | P2, P4 | **Finalize exact event type names** in the shared event envelope | Align P2 runtime names (`started`, `tool called`, `tool result`, `token streamed`, `answer ready`, `refused`, `failed`) with P4 envelope (`retrieval.done`, `gate.decision`, `answer.token`, `answer.done`, `check.done`, `error`). Confirm whether to add `run.started` and `tool.called`. | Proposed |
| `D-04` | P2 | **Agent loop stop defaults** | **Proposed:** max steps = `4` (or `5`), repeated-identical-query stop = on, malformed tool call retry = `1` | Proposed |
| `D-05` | P2, P4 | **Grounding checker default mode** | **Proposed:** optional toggle (default `off` for speed on low-tier laptops, or `on` for code-only checks + optional LLM check); action on unsupported claim = show label first (regenerate-once as configurable option) | Open |
| `D-06` | P2 | **Prompt storage format** | Options: JSON vs. YAML vs. Markdown with frontmatter. **Proposed:** JSON (zero extra dependency, strict schema matching `CONTRACTS.md`) | Proposed |
| `D-07` | P2 | **Token-budget trimming rule** | **Proposed:** fixed reserve for locked rules + editable prompt + question + history window; drop lowest-ranked chunks from the bottom until within budget | Proposed |
| `D-08` | P1, P2 | **Sufficiency score scale & initial threshold** | Calibrate together on P4's 20–30 answerable + unanswerable eval questions; report both false refusals and missed refusals | Open |
| `D-09` | P1, P3 | **Built-in local embedding model** | Candidate: `bge-small` vs. `MiniLM` (via `fastembed`/ONNX); decide bundled vs. first-run download for `.exe` size | Open |
| `D-10` | P1, P4 | **First-run Docling model download strategy** | Decide bundled vs. downloaded on first run + lightweight PyMuPDF fallback behavior | Open |
| `D-11` | P4 | **Repo folder layout & Python package manager** | Confirm module folders (`pipeline`, `agent`, `providers`, `storage`, `app_service`, `ui`, `contracts`, `eval`) and tooling (`pip`/venv vs. `uv`) | Open |

---

## Decision Entry Template

Copy this row format when locking new decisions:

```markdown
| `D-XX` | YYYY-MM-DD | Owner | Decision | Why / Trade-off | Status |
```
