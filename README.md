# TASTE Pack 4 — Zero-Embedding Taste Engine for AI Agents (Flat Files, Lexical Scoring, FastAPI + MCP)

> **Pack 4 of the public TASTE cohort:** the most lightweight personal-standards engine in the family — your rules stay as plain diffable files, the whole corpus is injected into every prompt, and nothing is scored with vectors or model calls.

[![DGFcorporations / taste-4-public](https://img.shields.io/badge/GitHub-DGFcorporations%2Ftaste--4--public-blue?logo=github&logoColor=white)](https://github.com/DGFcorporations/taste-4-public)
![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-informational?logo=python&logoColor=white)
![version 0.1.0](https://img.shields.io/badge/version-0.1.0-lightgrey)
![contract v1](https://img.shields.io/badge/contract-v1-green)
![pack 4 of 6](https://img.shields.io/badge/TASTE%20cohort-pack%204%2F6-yellowgreen)

**Repository:** [`github.com/DGFcorporations/taste-4-public`](https://github.com/DGFcorporations/taste-4-public) · **Package:** `taste-4` · **Branch:** `main`

---

## **1. What this pack is**

| Field | Value (derived from the shipped code) |
|---|---|
| Pack number | **4** — a permutation of the TASTE research cohort published as engine mechanics only |
| Category | Agent-taste **engine**: a personal-standards store, packet compiler and scorer exposed to coding agents |
| Thesis under test | *"No embeddings at all."* Flat rules in flat files, full-corpus injection, lexical scoring, single-shot pipeline (`VARIANT.md`) |
| Knowledge format | Flat rules `{directive, confidence}` in plain `md` / `json` / `jsonl` files — no database, no vectors |
| Interface (HTTP) | FastAPI app on a **Unix socket** via uvicorn — **14 routes** (`taste/api.py`) |
| Interface (agent) | **MCP server over stdio** exposing 4 tools: `taste_packet`, `taste_score`, `taste_feedback`, `taste_recall` (`taste/mcp_server.py`) |
| Interface (CLI) | **None.** This pack declares no console script; it runs as `python -m taste.serve` / `python -m taste.mcp_server` |
| Scoring | Pure-Python lexical matching: quoted `never` violations + keyword overlap (`taste/score.py`) — pinned by `test_no_embedding_module` |
| Hone loop | **F3 — none / J3 single-pass.** `POST /hone` exists but is budget-capped at 15 calls per task |
| Dependencies | `fastapi>=0.110`, `pydantic>=2.6`, `uvicorn>=0.27`, `mcp>=1.0` (`pyproject.toml`) |
| Maturity | `0.1.0`, contract `v1` — 7 engine modules, 4 test modules, 0 published docs files |
| Owner corpus | **Never published.** `data/` is gitignored; the private corpus never enters this repo |

Permutation axis codes reported by `GET /meta`: `A4 · B5 · C4 · D1 · E2 · F3 · G3 · H7 · I1 · J3` (hardcoded as `PERMUTATION` in `taste/api.py`).

> **Documented divergence:** `VARIANT.md` and earlier revisions of this README described the scorer as "FTS5". The shipped `taste-4` engine has no SQLite layer at all — retrieval is full-corpus injection and scoring is the lexical matcher in `taste/score.py`. Trust the code, not that word.

### What is deliberately never in this repo

> **What's never here:** the owner's corpus (standards, decision records, rationale, persona-derived layers). Those live in the private repo and are the system's learned knowledge — publishing them would publish the person.
>
> Each trial cycle: corpus pruned → keepers stay private → mechanics worth sharing land here via the publish decision.

`.gitignore` enforces this: `data/`, `*.db`, `*.db-wal`, `*.db-shm`, `.env`, `.env.*`, `.venv/`, `*.sock`, `_agent-scratch/`, `agents/`.

---

## **2. Component inventory**

All 16 tracked files, with purposes taken from each file's own contents.

| Item | Repo-relative path | Purpose (from the file itself) |
|---|---|---|
| `README.md` | `README.md` | This front page — pack classification, inventory, and usage. |
| `AGENTS.md` | `AGENTS.md` | File-placement law for agents in this root: never write outside it, never publish private corpus — "mechanics only". |
| `VARIANT.md` | `VARIANT.md` | The 10-axis permutation table and "the question it answers" for pack 4. |
| `pyproject.toml` | `pyproject.toml` | Package `taste-4` `0.1.0`, `requires-python >=3.11`, runtime + `dev` extras, ruff config, `pythonpath = ["."]` for pytest. |
| `.gitignore` | `.gitignore` | Keeps the private corpus, databases, sockets, secrets and virtualenvs out of Git. |
| `taste` package marker | `taste/__init__.py` | Single marker line; no re-exports, so imports stay explicit. |
| API surface | `taste/api.py` | `create_app()` — the contract v1 HTTP routes, `DOMAIN_KEYWORDS` domain matcher, `PERMUTATION` payload, hone budget and error shape. |
| MCP server | `taste/mcp_server.py` | Stdio MCP server whose 4 tools call the same callables as `POST /packet`, `POST /score`, `POST /feedback`, `GET /standards`. |
| Wire models | `taste/models.py` | Contract v1 pydantic shapes (`Polarity`, `Category`, requests/responses) kept local "so a checkout of taste-4 serves without a sibling taste-bench tree". |
| Lexical scorer | `taste/score.py` | `score_text()` — quoted never-violations plus keyword overlap. Docstring: "No vectors." |
| Socket server | `taste/serve.py` | Binds uvicorn to a Unix socket (`TASTE_SOCK`, default `./.taste-4.sock`) under a `0o177` umask for an owner-only socket. |
| Flat-file store | `taste/store.py` | `Corpus` over plain files (`rules.md`, `standards.json`, `decisions.jsonl`, `reviews.jsonl`, `hone-budgets.json`) with `fcntl` locking, state vocabularies and `consolidate()`; declares `HoneBudgetExhausted`. |
| Test package marker | `tests/__init__.py` | Empty file making `tests/` importable. |
| Audit regressions | `tests/test_audit_regressions.py` | Tests from the independent audit dated 2026-10-12 — "each test failed before its fix"; preserves flat files, no embeddings, lexical scoring, confidence-ordered truncation. |
| Engine behavior | `tests/test_engine.py` | Contract + blueprint pins: 15-call hone budget, fixed 3-question interview, deterministic truncation, no `taste.embed` module, MCP-equals-HTTP, UDS transport, oversized-body rejection. |
| Import approval | `tests/test_import_approval.py` | "Imported active declarations do not apply until local confirmation." |

---

## **3. How to use it**

<details>
<summary><strong>a) Clone the whole pack</strong></summary>

```bash
git clone https://github.com/DGFcorporations/taste-4-public.git
cd taste-4-public
python -m venv .venv && source .venv/bin/activate
pip install -e .
```

</details>

<details>
<summary><strong>b) Clone with the GitHub CLI</strong></summary>

```bash
gh repo clone DGFcorporations/taste-4-public
```

</details>

<details>
<summary><strong>c) Download a ZIP (no Git needed)</strong></summary>

1. Open [`github.com/DGFcorporations/taste-4-public`](https://github.com/DGFcorporations/taste-4-public).
2. Press the green **Code** button.
3. Choose **Download ZIP**, then unzip.

</details>

<details>
<summary><strong>d) Sparse-checkout only the engine modules</strong></summary>

Pull just `taste/` (7 files) without the `tests/` lane:

```bash
git clone --filter=blob:none --no-checkout https://github.com/DGFcorporations/taste-4-public.git
cd taste-4-public
git sparse-checkout init --cone
git sparse-checkout set taste
git checkout main
```

Add the test lane with `git sparse-checkout add tests`. Both `taste` and `tests` are real top-level directories in this repo.

</details>

<details>
<summary><strong>e) Grab a single file raw</strong></summary>

```bash
curl -o VARIANT.md \
  https://raw.githubusercontent.com/DGFcorporations/taste-4-public/main/VARIANT.md

curl -o score.py \
  https://raw.githubusercontent.com/DGFcorporations/taste-4-public/main/taste/score.py
```

URL shape: `https://raw.githubusercontent.com/DGFcorporations/taste-4-public/main/<repo-relative-path>`.

</details>

<details>
<summary><strong>f) Run the HTTP engine over a Unix socket</strong></summary>

```bash
python -m taste.serve                       # binds ./.taste-4.sock
TASTE_SOCK=/tmp/taste4.sock python -m taste.serve
```

Corpus location: `TASTE_CORPUS` overrides the default `data/corpus/` next to the checkout; that directory is gitignored, so it is created by you, never shipped here. Routes include `/meta`, `/check`, `/standards`, `/packet`, `/score`, `/hone`, `/ingest`, `/interview`, `/mirror`, `/feedback`, `/standards/import`, `/standards/{sid}/confirm`, `/mcp/tools`, `/mcp/call`.

</details>

<details>
<summary><strong>g) Register it as an MCP server in an agent config</strong></summary>

```bash
python -m taste.mcp_server                  # stdio, env TASTE_CORPUS selects the directory
```

Drop the module into whichever agent config directory your tool uses — a generic destination, not a product-specific path:

```text
<your-agent-config-dir>/mcp-servers.json
```

```json
{
  "mcpServers": {
    "taste-4": {
      "command": "python",
      "args": ["-m", "taste.mcp_server"],
      "env": { "TASTE_CORPUS": "<path-to-your-private-corpus-dir>" }
    }
  }
}
```

The four tools and their stated semantics: `taste_packet` (compile the packet for a task), `taste_score` (score candidate output against the flat rules), `taste_feedback` (log an owner decision — rationale required), `taste_recall` (export standards for a profile).

</details>

<details>
<summary><strong>h) Run the test lane</strong></summary>

```bash
pip install -e ".[dev]"
python -m pytest tests/ -v
```

`pyproject.toml` sets `pythonpath = ["."]`, so the suite runs from the repo root without an install step. There is no published CI badge — the suite is local.

</details>

---

## **4. Video walkthrough**

> **Placeholder — no recording is published yet.** Replace the URL below before sharing this page.

**Video:** https://youtu.be/REPLACE_WITH_VIDEO_ID

**What to film (8–10 min):** terminal split — start `python -m taste.serve`, then `curl --unix-socket ./.taste-4.sock` against `POST /packet` to show the full corpus arriving in one prompt; follow with `POST /score` on a draft that repeats a quoted `never` phrase so the negative score is visible; close on `cat data/corpus/rules.md` and `git status` to prove the corpus is plain diffable text.

---

## **5. FAQ**

<details>
<summary><strong>Why would an agent taste engine skip embeddings entirely?</strong></summary>

Because it is the experiment. `VARIANT.md` states the bet: "at corpus sizes under ~5k standards, semantic retrieval is optional complexity." Pack 4 answers the axis by removing retrieval (B5 injects the whole corpus), the embedding model (C4) and the refinement loop (F3/J3). `tests/test_engine.py` enforces the claim with `test_no_embedding_module`, which asserts `taste.embed` does not exist here — unlike packs 5 and 6, which do ship an embedder.
</details>

<details>
<summary><strong>Where is the actual knowledge — rules, decisions, rationale?</strong></summary>

Not in this repo, on purpose. The engine reads a private corpus directory (default `data/corpus/`, overridable with `TASTE_CORPUS`) as `rules.md`, `standards.json`, `decisions.jsonl`, `reviews.jsonl` and `hone-budgets.json`. `.gitignore` blocks `data/`, and `AGENTS.md` repeats the rule: "NEVER put private corpus here … This repo is public. Mechanics only." You supply your own corpus; the owner's is their learned judgement, not a distributable asset.
</details>

<details>
<summary><strong>Is there an iterative refinement loop I can rely on?</strong></summary>

Budgeted, not automatic. `POST /hone` is served and honours a hard 15-calls-per-task cap — the 16th call returns HTTP 429 with `hone_budget_exhausted` (`tests/test_engine.py`). Beyond that, pack 4 is single-shot: `F3 none` and `J3 single-pass`, so the packet you compile is the packet you ship. `Corpus.consolidate()` (axis H7) exists in `taste/store.py` as a batch pass that emits **provisional** rows only — it is not an HTTP route and it never activates anything without owner confirmation.
</details>

---

## **6. Collection and provenance**

The TASTE cohort publishes one repo per variant, mechanics only, under the same org:

| Pack | Thesis under test | Public repo |
|---|---|---|
| 1–3 | earlier permutations and the cohort control | `taste-1-public`, `taste-2-public`, `taste-3-public` |
| **4** | **zero embeddings — flat files, full-corpus injection** | **`taste-4-public` (this repo)** |
| 5–6 | exemplar-driven injection · self-editing working set | `taste-5-public`, `taste-6-public` |

Conformance against the shared contract is run from the bench tree, not from here — `tests/test_engine.py` only asserts that this checkout reaches nothing outside itself.

---

<div align="left">

**Org:** [github.com/DGFcorporations](https://github.com/DGFcorporations) · **Repo:** [DGFcorporations/taste-4-public](https://github.com/DGFcorporations/taste-4-public)

**License:** none published — this repository contains no `LICENSE` file, so no terms are granted here; all rights reserved by the owner.

</div>
