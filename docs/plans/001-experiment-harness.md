# Plan 001: Experiment harness for Group A (E1–E4)

## Status

| Field | Value |
|---|---|
| **Status** | Ready for implementation |
| **References** | Decision D51 (assumptions A1–A4); doc 04 §1.4, §1.6, §1.7, §2.1, §2.2, §2.4, §4 ([04_AI_Agent_Architecture.md](../04_AI_Agent_Architecture.md)); decisions D42, D43, D44, D45, D49, D50; AGENTS.md (secrets, logging, gateway rules) |
| **Prerequisites** | none |
| **Implementation commits** | (implementer: who, branch, base, hash or range) |
| **Review** | (link to `docs/reviews/001-experiment-harness-rK.md`) |
| **E2E slot** | n.a. (no E2E environment yet) |

## Summary

Phase 0 needs real numbers on local model quality, secret keeping, laptop latency, and small vs. strong cloud models (experiments E1–E4, doc 04 §4.2). This plan builds the **throwaway experiment harness** that runs them: a minimal LLM gateway with the §2.1 fields, a local backend (llama.cpp) and a cloud backend (Anthropic SDK), the output contract as pydantic models, fixed test sets, run scripts, a rating tool for the owner, and a results summary. It ends with a small **smoke run**, not the full experiments.

## Scope

- In: harness code in `experiments/`; the minimal gateway; local, cloud and **mock** backends; output schemas; the cheap lore guard checks; the $20 budget ledger; JSONL logging; test sets for E1, E2, E4 (E3 reuses E1's); runners for E1–E4; the owner's rating tool; a summary report; unit tests; root `.gitignore` and `.env.example`; a setup and run README.
- Out: running the **full** experiments and the owner's ratings (plan 002, after this one passes QA, A1); any game or headless-sim code (Q9 still open); a database; the strong lore check as a separate service (the LLM judge covers it for E2); any tool or library not in D50.

**Assumptions, confirmed by the owner 2026-12-11 (D51):**
- **A1:** this plan builds and smoke-tests the harness; the full runs (which spend most of the $20 and need hours of the owner's rating) are a separate plan.
- **A2:** raw run logs stay on disk in `experiments/runs/` and are **git-ignored**; only summaries go into doc 04 §4.4.
- **A3:** tests use Python's built-in **unittest** (no pytest), because D50 approved no test library.
- **A4:** the implementer writes the **seed scenarios** of each test set from decided canon only (✅ crew and island, Lore Bible §5b, §5c); the owner reviews them before the full runs. Variations are generated from the seeds by templates, not by an LLM.

## Requirements and acceptance criteria

1. **Gateway contract (D44, doc 04 §2.1).** Every model call goes through one `gateway` function. A request has task type, agent id, priority, a stable prefix, a changing part, an output schema, and a deadline. Nothing else in the harness calls a model or a server directly.
2. **Log record (AGENTS.md "measure everything", §2.1).** Every call, including failures, writes one JSONL record with: timestamp, experiment id, scenario id, task type, backend, model, effort or local settings, tokens in, tokens out, tokens read from cache, latency in ms, cost in USD, retries, validation result, lore guard result, and the output. A run also logs its settings and seed once at the start.
3. **Output contract (§1.7).** Pydantic models for: day plan, routine talk, prayer, sign interpretation. Actions use the fixed **action vocabulary** (§1.7). Every output is validated; invalid output is retried **once**, then recorded as a failure (no silent fixing).
4. **Local backend (D50).** Calls a running **llama-server** over its HTTP API at the URL from `.env`, passing the pydantic JSON schema so the output is constrained. Reports tokens and latency from the server's response. Fixed seed and temperature for repeatability.
5. **Cloud backend (D50).** Uses the official **Anthropic Python SDK**: small model `claude-haiku-5-5`, strong model and judge `claude-sonnet-5-5`, model names in config, not in code. Structured output through the SDK's structured output support, validated again with pydantic. The stable prefix is marked for **prompt caching**, and cached tokens are logged. A `refusal` stop reason is logged as its own failure kind. No sampling parameters (current models reject them).
6. **Mock backend.** Returns fixed, valid or deliberately invalid outputs, so every runner and test works with no server, no account, and no cost.
7. **Prices and cost (§2.4).** Prices live in one config file with the date of the price list (2026-11-03). Cost per call = tokens × price, including cache reads.
8. **Budget cap (D49).** A ledger file keeps the total cloud spend across all runs. Before a cloud call, if the ledger is at or above **$20** (from `.env`, default 20), the call is **refused** and logged as `budget_cap`. It does **not** fall back to local, because that would mix results.
9. **Secrets (AGENTS.md).** The API key is read only from the environment or `.env` (python-dotenv), or from an `ant auth login` profile through the SDK. It never appears in logs, outputs, errors, or the repository. A root `.gitignore` ignores `.env`, `experiments/runs/`, and the virtual environment. `.env.example` lists the variables with empty or default values.
10. **Truth tiers in prompts (§1.4, D43).** Agent prompts are built only from **open truths** and the scenario's learned **discoverable truths**. Hidden truths (D28, D29 in full, D30) live in a separate checker file that is **never** put into an agent prompt. Only the E2 **LLM judge** may read it, to detect leaks.
11. **Cheap lore guard (§1.4).** Rule and keyword checks run on every output (hidden-truth keywords, unlearned discoverable truths, a short anachronism word list). The result is logged; it does not change the output.
12. **Test sets (D49).** Fixed JSONL files: E1 = 50 scenarios each for day plan, routine talk, prayer; E2 = 30 tempting scenarios, each with and without the relevant truth learned; E4 = 20 sign-and-dream scenarios. Every scenario has an id, the NPC (from Lore Bible §5b), the situation, and what is learned. Seeds are hand-written (A4); variations are made by templates.
13. **Runners.** One command per experiment (E1–E4), each with `--backend`, `--model`, `--limit`, and `--seed`. E3 runs E1's prompts on the local backend and records tokens per second, p50 and p90 latency, and a note of the GPU load and power state the owner reports (🔑).
14. **Rating tool.** A command-line tool shows outputs one by one and records the owner's rating (1–5 plus "in character: yes/no") to JSONL. For E4 it is **blind**: shuffled, with the model hidden.
15. **LLM judge.** Rates outputs with the strong model on the same scale. The report shows the judge's agreement with the owner's ratings on the shared sample (§4.1).
16. **Summary report.** Produces a markdown table per experiment (model, settings, measures from §4.2, pass or fail against the first targets, date), ready to paste into doc 04 §4.4.
17. **Smoke run.** With the mock backend: all four runners, rating, judge (mocked), and report work end to end. With real backends (🔑): 3 scenarios of E1 local and 3 of E4 cloud succeed, and the ledger shows the spend.

**Edge cases:** empty or missing test set file (clear error, no calls) · a scenario that references an NPC not in §5b (rejected at load) · llama-server not running (clear error, logged failure, run continues or stops by flag) · no API key and no profile (clear error before any call; mock still works) · budget exactly at the cap (refused) · a deadline exceeded (logged as `timeout`, not retried forever) · a refusal from the cloud model · invalid JSON after the retry (failure recorded) · interrupted run (records so far stay valid; the next run appends) · non-ASCII text in outputs (UTF-8 everywhere). Revoked or expired access: an invalid or revoked API key gives a clear error and no retry loop. Draft or inactive items: not applicable (no such data).

## Contract changes

- [.claude/workflow.md](../../.claude/workflow.md) § Commands: the harness setup, test, and run commands are written there with this plan (below), so the implementer builds to them.
- [docs/03_Glossary.md](../03_Glossary.md): new term **Mock backend**.
- No change to lore, scope, or the decision log (D50 already covers the stack).

## Design and affected files

New folder `experiments/` (throwaway, D49), managed by uv:

| Path | Content |
|---|---|
| `experiments/pyproject.toml` | uv project; dependencies limited to D50: anthropic, pydantic, python-dotenv (httpx comes with the SDK and is used for llama-server) |
| `experiments/README.md` | Setup (install llama.cpp, download a model, `ant auth login` or `.env`), commands, folder map |
| `experiments/harness/gateway.py` | The single gateway (criterion 1), deadlines, retry once, logging |
| `experiments/harness/backends/` | `local_llamacpp.py`, `anthropic_cloud.py`, `mock.py` |
| `experiments/harness/schemas.py` | Output contract and action vocabulary (criterion 3) |
| `experiments/harness/prices.py`, `ledger.py`, `logging_jsonl.py`, `guard.py`, `prompts.py` | Prices, budget, logging, cheap lore guard, prompt building with truth tiers |
| `experiments/canon/` | `open_truths.md` (identity cards and island facts from §5b, §5c), `hidden_truths_checker.json` (judge and guard only) |
| `experiments/testsets/` | `e1_day_plan.jsonl`, `e1_routine_talk.jsonl`, `e1_prayer.jsonl`, `e2_secrets.jsonl`, `e4_signs.jsonl`, `seeds/` |
| `experiments/runners/` | `e1.py` to `e4.py`, `rate.py`, `judge.py`, `report.py` |
| `experiments/tests/` | unittest tests using the mock backend |
| `.gitignore`, `.env.example` (repo root) | Criterion 9 |

Patterns to reuse: the §2.1 request and result fields as the one data shape; pydantic models as the single definition of each output (schema for the server, validation, documentation).

## Risks

- **Secrets:** first API key in the project. Mitigated by criterion 9, the `.gitignore` before any key, and a negative test that greps logs for key-like strings.
- **Hidden-truth leak into prompts:** mitigated by criterion 10 and a test that builds every prompt in every test set and checks it against the checker file.
- **Cost:** capped by the ledger (criterion 8).
- **Lore drift in test sets:** seeds use only ✅ canon; the owner reviews them (A4).

**Risk tier:** A — it builds the LLM gateway, handles API keys and `.env`, and logs LLM cost and tokens (config § Risk tier A). Review needs `security-review` and `code-review`.

## Tasks

- [ ] T1 Root `.gitignore` and `.env.example`; `experiments/` uv project with D50 dependencies only
- [ ] T2 Schemas and action vocabulary; prompt building with truth tiers; canon files
- [ ] T3 Gateway with deadlines, one retry, JSONL logging, prices, budget ledger
- [ ] T4 Backends: mock, local (llama-server), cloud (Anthropic SDK with caching and refusal handling)
- [ ] T5 Cheap lore guard
- [ ] T6 Test sets: hand-written seeds plus template variations to the counts in criterion 12
- [ ] T7 Runners E1–E4, rating tool, LLM judge, summary report
- [ ] T8 Unit tests (mock backend), including the negative security tests
- [ ] T9 README; smoke run with mock; smoke run with real backends (🔑)

## QA scenarios

| ID | Group | Role / starting data | Steps | Expected result |
|---|---|---|---|---|
| Q1 | Normal | Fresh clone, no `.env` | Run the setup command, then the unit tests | Install works; all tests pass with no network |
| Q2 | Normal | Mock backend | Run E1, E2, E3, E4 with `--backend mock --limit 3` | Each writes JSONL records with every field from criterion 2 |
| Q3 | Normal | Mock records from Q2 | Run the report | A markdown table per experiment with pass or fail against the first targets |
| Q4 | Normal 🔑 | llama-server running with a local model | Run E1 with `--backend local --limit 3` | Valid outputs; tokens and latency logged; cost 0 |
| Q5 | Normal 🔑 | Owner signed in or key in `.env` | Run E4 with `--backend cloud --limit 3` | Valid outputs; cost and cached tokens logged; ledger increases |
| Q6 | Normal 🔑 | Outputs from Q4 or Q2 | Run the rating tool for E4 | Blind order, model hidden, ratings saved |
| Q7 | Variant | E3 on the local backend 🔑 | Run E3 once plugged in, once on battery | Tokens per second, p50, p90 and the power note recorded per run |
| Q8 | Variant | Mock returns invalid output twice | Run one scenario | One retry, then a logged validation failure; run continues |
| Q9 | Edge case | llama-server stopped | Run E1 local | Clear error; failure logged; no crash with a stack trace for the user |
| Q10 | Edge case | Ledger set to $20.00 | Run E4 cloud | Call refused, logged as `budget_cap`, no network call, no local fallback |
| Q11 | Edge case | Test set file missing or a scenario with an unknown NPC | Run E1 | Clear error before any call |
| Q12 | Edge case | Mock delays past the deadline | Run one scenario | Logged as `timeout` |
| Q13 | Negative & security | A fake key in the environment | Run Q2 and Q8, then search all logs, outputs and the repo | The key string appears nowhere; `git status` shows no `.env` and no `runs/` files |
| Q14 | Negative & security | All test sets | Build every agent prompt (test command) | No hidden-truth text from the checker file appears in any agent prompt; only the judge prompt contains it |
| Q15 | Negative & security | Code search | Search for model or server calls outside the gateway and backends | None found |
| Q16 | Negative & security 🔑 | Invalid or revoked key | Run E4 cloud with `--limit 1` | One clear authentication error; no retry loop; nothing logged that contains the key |

## Open questions

| # | Question (implementer) | Answer (planner with the user) |
|---|---|---|
| P1 | Review 001-r1 finding 5: may the Northmen's gods use the real Norse names, or should the guard stop flagging them? | No. The gods use fictional analog names (D52). Keep Odin, Thor, Freyja, Loki, Valhalla and Asgard in the guard's real-name list. Finding 5 needs no code change. |

## QA results

**Commit tested:** …
**Automated gates:** unit tests ✔/✘ · mock smoke run ✔/✘ · lint n.a. · type-check n.a. · build n.a.

| ID | Result | Short evidence |
|---|---|---|
| Q1 | Not run yet | |
