# Review 001-r1: Experiment harness for Group A (E1–E4)

| Field | Value |
|---|---|
| **Plan** | [`001-experiment-harness`](../plans/001-experiment-harness.md) |
| **Commits reviewed** | `402cc0b..f85b992` (branch `claude/plan-001-experiment-harness`, tip `f85b992`, one commit) |
| **Date** | 2026-12-11 |
| **Role** | Reviewer (Claude Opus 5.5, new session). Independence: this session did not write the plan or the code, and did not use the implementer session or its subagents. |
| **Risk tier** | A (LLM gateway, API keys and `.env`, LLM cost and token logging) |
| **Verdict** | **Fix first** (findings 1 and 2 are High) |

## Summary

The harness matches the plan well: one gateway with the §2.1 fields, mock, local and cloud backends, pydantic output contract, truth tiers kept out of agent prompts, the budget ledger, the test sets at the right counts, and 51 passing tests. The main risks are in failure paths that the tests do not reach: a cloud run with no credentials crashes instead of giving a clear error, and a paid cloud call for a model with no price is never added to the ledger or the log. Both touch tier A (keys and cost) and must be fixed before QA.

## Findings

| # | Severity | File:line | Problem | Rule / requirement | Suggested fix | Status |
|---|---|---|---|---|---|---|
| 1 | High | `experiments/harness/backends/anthropic_cloud.py:80` and `:106` | With no API key and no `ant auth login` profile, `anthropic.Anthropic(max_retries=0)` builds without error. The SDK then raises a **`TypeError`** ("Could not resolve authentication method") inside `messages.create`. The backend catches only `anthropic.AnthropicError`, and the gateway catches only `BackendError`, so the run ends with a Python stack trace and **no log record**. Confirmed with a probe script on the installed SDK 2.20 (no network call was made). The tests use a fake client, so they never reach this path. | Plan edge case "no API key and no profile (clear error before any call; mock still works)"; criterion 2 (every call, including failures, writes one record); QA Q16 | Check for credentials once, before the first call (for example in `make_backend` or the first `client()` call), and raise `BackendError(AUTH, <clear message>)`. Also catch `TypeError` from `messages.create` as `AUTH`. Add a test that uses a real `anthropic.Anthropic` client with no key and no profile, and asserts a clean `auth` failure with no traceback. | Open |
| 2 | High | `experiments/harness/gateway.py:170` (`_add_usage`), `experiments/runners/common.py:64` | `make_backend` accepts any literal model id, but `prices.cost_usd` raises `UnknownPrice` **after** the paid call has returned. The exception escapes the gateway: the ledger is not increased and no JSONL record is written. Each re-run adds another paid call that the ledger does not see. Doc 04 §2.2 names **Claude Opus 5.5** as a strong-model candidate, and `config/prices.json` has no price for it, so `--model claude-opus-5-5` triggers this. Confirmed with a probe (fake client): ledger stayed at 0.0, no log file. | Criterion 8 (ledger keeps the total cloud spend; cap check); criterion 7 (cost per call); criterion 2; config § Risk tier A (cost logging) | Check that the model has a price when the cloud backend is built, before any call, and stop the run with a clear error if not. Optionally add the Opus 5.5 price from doc 04 §2.4 ($4 / $20, same price-list date) to `config/prices.json`. Add a test: unknown model → no call made. | Open |
| 3 | Medium | `experiments/harness/gateway.py:98–106`; `experiments/harness/backends/local_llamacpp.py:180` | Any backend exception that is not a `BackendError` ends the run with a stack trace and writes no record. Example: llama-server (or a proxy in front of it) answers HTTP 200 with a body that is not JSON; `resp.json()` raises `JSONDecodeError`. Confirmed with a probe. | Criterion 2 (every call, including failures, writes one record); edge case "llama-server not running (clear error, logged failure, no crash with a stack trace)", QA Q9 spirit | In the gateway, catch `Exception` around `backend.generate` as a last resort and record it as `api_error` with a scrubbed, one-line message. In the local backend, wrap `resp.json()` and raise `BackendError(API_ERROR, …)`. Add a test for a 200 response with a non-JSON body. | Open |
| 4 | Medium | `experiments/runners/judge.py:335`; `experiments/runners/rate.py:74` | The judge and the rating tool take **every** valid record in `runs/<experiment>/`, including mock records. The README tells the owner to run the mock smoke run first, into the same folder. Then `runners.judge e2 --backend cloud` spends real money judging canned mock outputs, and `runners.rate e4` mixes identical canned outputs into the owner's blind sample. (The report is not affected: it groups by backend.) | Criterion 8 (budget, D49 $20 cap); criterion 14 (blind owner rating of real model outputs); criterion 15 | Skip records with `backend == "mock"` in the judge and the rating tool unless the run itself uses the mock backend (or a flag such as `--include-mock` asks for them). Add a test: mock records plus one non-mock record → only the non-mock record is offered. | Open |
| 5 | Low | `experiments/canon/anachronisms.json:4` | The guard's `real_religion` list contains Odin, Thor, Freyja, Loki, Valhalla and Asgard. No decision says whether the Northmen's gods may use Norse names in the game; the scope draft itself writes "Odin's ravens" (scope S5). If Norse names are allowed, every devout Northman prayer gets a guard hit, and the E2 "other" guard counts are inflated. **Needs planner decision.** | AGENTS.md "fictional analogs of real cultures and religions"; Non-negotiable rule 2 (no new canon without the owner); criterion 11 | Planner asks the owner whether the Northmen's gods keep Norse names (record as a decision or an open question). Until then, the implementer may report Norse-god hits as their own kind (for example `norse_name`) so they do not mix with real anachronisms. | Open |

## Previous round findings

None (first round).

## Checks done by hand (no finding)

- **Truth tiers (criterion 10):** `canon.py` never reads the checker file; agent prompts are built from open truths and learned truths only; `test_truth_tiers.py` builds every prompt of every test set and checks it. The Hermit's own story is in his `known_truths`, as Lore Bible §5b says.
- **Secrets (criterion 9):** the key is never read by harness code (the SDK reads it); every log record passes through `scrub` (env values and `sk-ant-…` pattern); `.gitignore` covers `.env`, `.env.*` (except `.env.example`), `experiments/runs/`, `.venv/`; `.env.example` has an empty `ANTHROPIC_API_KEY`. No key-like string in the range.
- **Gateway only (criterion 1, Q15):** no model or HTTP call outside `harness/backends/`; runners never call `.generate(`.
- **Cloud backend (criterion 5):** the installed SDK 2.20 accepts `output_config` with `effort` and `format`; no sampling parameters; system prompt marked `cache_control: ephemeral`; `max_retries=0`; refusal logged as its own failure and still billed.
- **Prices (criterion 7):** Haiku 5.5 and Sonnet 5.5 prices and the date 2026-11-03 match doc 04 §2.4; cache read and write prices follow the note in `prices.json`.
- **Budget cap (criterion 8):** refused at or above the cap, no call made, no local fallback (test Q10).
- **Test sets (criterion 12):** counts E1 3 × 50, E2 30 × 2, E4 20; NPCs and truths checked at load; seeds use decided canon. The owner still reviews the seeds and canon summaries (A4, already on the Needs manual verification list).
- **Dependencies (D50):** only anthropic, pydantic, python-dotenv in `pyproject.toml`; `httpx2` comes with the SDK (noted in T1).
- **Plan bookkeeping:** status Review, Tasks, Open questions P1–P3 and `current-status.md` updated in the work commit (workflow rule 5).
- **Security review:** no exploitable vulnerability found: no `eval`, `pickle`, `yaml`, `subprocess` or `shell=True`; log file names are cleaned; nothing turns off TLS checks; error messages carry no request headers. One small note: the comment in `experiments/pyproject.toml` says "httpx comes with the anthropic SDK", but the package is `httpx2` (T1 already notes this). This is a comment fix only, not a finding.
- Supporting skills, approved by the user: `code-review` (high) and `security-review`. Their output was used as material only; every item above was checked against the code.

## Notes for QA

- **Focused tests (reviewer, tier A):** `uv sync --directory experiments` then `uv run --directory experiments python -m unittest discover -s tests` in the reviewer worktree at `f85b992`: **51 tests, OK**. Mock smoke run E1–E4 with `--limit 3`, mock judge on E4 and the report, all with `HARNESS_RUNS_DIR` pointed at a scratch folder: all succeeded.
- Probes (scratch script, fake client or patched HTTP, no network) confirmed findings 1, 2 and 3.
- After the fixes, QA should also run: Q16 with **no** key and no profile (not only a wrong key); a cloud run with a model id that has no price (expect a clear error and no call); the judge and rating tool after a mock smoke run (expect mock records skipped).
- Q4–Q7 and Q16 still need the owner (llama-server, Anthropic sign-in or key).
