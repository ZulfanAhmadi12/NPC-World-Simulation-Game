# Review 001-r2: Experiment harness for Group A (E1–E4)

| Field | Value |
|---|---|
| **Plan** | [`001-experiment-harness`](../plans/001-experiment-harness.md) |
| **Commits reviewed** | `c993407..b2d39af` (branch `claude/plan-001-experiment-harness`, tip `b2d39af`, one fix commit). `c993407` is the r1 commit `f85b992` rebased on `develop` `aa6b84e`; `git range-diff` shows that only the plan's Open questions table changed (P1 answered by D52, old P1–P3 now P2–P4). |
| **Date** | 2026-12-11 |
| **Role** | Reviewer (Claude Opus 5.5, new session started by the lead session). Independence: this session did not write the plan or the code, and did not use the implementer session or its subagents. |
| **Risk tier** | A (LLM gateway, API keys and `.env`, LLM cost and token logging) |
| **Verdict** | **Go to QA** (no Critical or High finding open; Low findings 1–3 may be carried) |

## Summary

The fix commit closes all four r1 findings with focused changes and 11 regression tests. Every cloud run now checks for credentials and a model price before the first call. Any unexpected backend error still produces one log record. The judge and the rating tool skip mock outputs. No new security problem was found. The three new findings are small: two test-quality gaps and one cost-ledger edge case with no known trigger.

## Findings

| # | Severity | File:line | Problem | Rule / requirement | Suggested fix | Status |
|---|---|---|---|---|---|---|
| 1 | Low | `experiments/harness/backends/anthropic_cloud.py:87–96`; `experiments/harness/gateway.py:114–118` | A paid call can return successfully and then raise an unexpected error, for example a content block with an odd shape while the `BackendResponse` is built. The new last-resort catch then logs `api_error` with cost 0, so the tokens that were billed never reach the ledger. `api_error` is not fatal, so the run goes on. Before this commit the run crashed at this point. No realistic trigger was found: SDK parse errors are `AnthropicError`, which is mapped to `auth` and stops the run. | Criterion 8 (the ledger keeps the total cloud spend); config § Risk tier A (cost logging) | In the cloud backend, build `BackendResponse` inside a `try`. On an error, raise `BackendError(API_ERROR, …)` and attach `response` with the token counts from `msg.usage`, as the refusal path already does, so the gateway adds the cost. | Open |
| 2 | Low | `experiments/tests/test_review_r1.py:50–81` | The new check `client.api_key or client.auth_token or client.credentials` is tested only when nothing is set. No test shows that an `ant auth login` profile (credentials set, no key) still passes `check_ready()`. If a later SDK version renames `credentials`, a signed-in owner gets "No Anthropic credentials found" and the tests stay green. The code is correct today: SDK 2.20 sets `client.credentials` from the active profile (`_client.py:248–251`). | Plan edge case "no API key and no profile"; README: `ant auth login` is a supported way to sign in | Add a test that writes a minimal profile into the temporary config folder, or passes a stub `credentials` provider, and asserts that `check_ready()` does not raise. | Open |
| 3 | Low | `experiments/tests/test_review_r1.py:100`, `:137`, `:196` | Three tests set `ANTHROPIC_API_KEY` to the fake key and then remove it with `os.environ.pop`. They do not restore the earlier value. If the test process already had a key (for example loaded from `.env` by a runner), the key is gone for the rest of the run, so results can depend on test order. | Workflow rules § 8.5 (reliable tests) | Save the earlier value and restore it in `finally`, or use `unittest.mock.patch.dict(os.environ, …)`. The `NoCredentials` helper in the same file already does this. | Open |

## Previous round findings

| r1 # | Severity | Verified result |
|---|---|---|
| 1 | High | **Closed.** `client()` refuses a client with no key, no token and no credentials provider (`anthropic_cloud.py:52–53`). `check_ready()` runs before the first call in the runners (`common.py:67–74`, exit 2, no log file) and in the gateway (`gateway.py:88–93`, one `auth` record, no call). A `TypeError` with "authentication" in its message is mapped to `auth`; I checked the SDK message text at `_client.py:398`. `CredentialsError` from a broken profile is an `AnthropicError` and is mapped to `auth` too. The test uses a real `anthropic.Anthropic` client in an empty config folder. |
| 2 | High | **Closed.** `prices.has_price` is checked before any call and fails as `config`, which is fatal (`gateway.py:188`). Probe: `runners.e4 --backend cloud --model claude-no-such-model` printed a clear `ERROR (config)` message, exited with 2, and wrote no file. Opus 5.5 input and output prices ($4 / $20) match doc 04 §2.4. Its cache prices (0.05× read, 1.25× write) follow the same price-list note as Sonnet 5.5; doc 04 does not list cache prices, so the owner checks them with the other prices before deciding (the `_note` already says so). |
| 3 | Medium | **Closed.** The last-resort catch writes one `api_error` record with a one-line, scrubbed message. The local backend maps a non-JSON body, or JSON that is not an object, to `api_error`. Tested with a real local HTTP server returning HTML. See new finding 1 for a remaining cost edge case. |
| 4 | Medium | **Closed.** `judge.candidates` and `rate.candidates` drop mock records unless the judge runs on mock or `--include-mock` is given. Probe after a mock smoke run: the cloud judge printed "Nothing to judge" and made no call; the mock judge judged 3 of 3. |
| 5 | Low | **Closed by decision D52** (plan P1): the Northmen's gods use fictional analog names, so the guard keeps flagging the real Norse names. No code change needed. Checked: `anachronisms.json` is unchanged, which matches D52. |

## Checks done by hand (no finding)

- **Status columns:** the implementer changed only the Status column of the r1 file. The plan's Status and Implementation commits fields and `current-status.md` were updated in the fix commit (workflow rule 5).
- **Dependencies (D50):** unchanged. The `pyproject.toml` comment now says `httpx2` (the r1 note).
- **Secrets:** no key-like string in the range. New messages use fixed text or the exception type name. The `.env` file was not read.
- **Gateway only (criterion 1):** no new model or HTTP call outside `harness/backends/`.
- **Supporting skills (approved by the user):** `code-review` (medium, one commit) and `security-review`. Their output was used as material only. The security review found nothing at confidence 8 or higher: scrubbing covers the new messages, SDK credential errors are mapped to `auth`, and no paid call can skip the price check or the budget cap. Its one lower-confidence item became finding 1. The code review's three items became findings 1–3 after I checked each against the code and the installed SDK.

## Notes for QA

- **Focused tests (reviewer, tier A):** in a detached worktree at `b2d39af`, `uv sync --directory experiments` and then `uv run --directory experiments python -m unittest discover -s tests`: **62 tests, OK**. Mock smoke run E1–E4 with `--limit 3`, mock judge on E4 and the report, all with `HARNESS_RUNS_DIR` set to a scratch folder: all succeeded.
- **Q16 with the owner:** run once with **no** key and no profile (expect the `auth` error and exit 2, no call), then once signed in with `ant auth login` and no key in `.env`. The second run must pass the credentials check; this covers finding 2 by hand.
- **Unpriced model:** a cloud run with a model id that is not in `config/prices.json` stops with `ERROR (config)` and makes no call (checked by probe).
- **Judge and rating after the mock smoke run:** mock outputs are skipped (checked by probe for the judge; the rating tool is covered by unit tests).
- Q4–Q7 and Q16 still need the owner (llama-server, Anthropic sign-in or key).
