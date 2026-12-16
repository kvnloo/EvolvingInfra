# Warmup cutoff lifecycle schema — session excerpt

## Root cause audit

Audited `benchmarks/trie/src/trie/client.py` comparing `_run_replay_trace` and `_send_warmup` on `main` (`5312a68`).
- `_run_replay_trace` sets `active_lifecycle_request` only after `_check_benchmark_admission("lifecycle_admission")` succeeds and maps `BenchmarkWindowClosed` to `"CancelledError"` when emitting `REQUEST_FAILED`.
- `_send_warmup` created `lifecycle_request` before admission and emitted `REQUEST_FAILED` with `type(exc).__name__` for any exception other than `PhaseEnded`.

## Regression tests on main (`5312a68`)

```text
.venv-trie/bin/python -m pytest -q benchmarks/trie/tests/test_benchmark_cutoff.py -k warmup_stopped

FAILED benchmarks/trie/tests/test_benchmark_cutoff.py::test_warmup_stopped_before_admission_emits_no_request_failed
  AssertionError: Left contains one more item:
    {"event": "REQUEST_FAILED", "attrs": {"agent_id": "warm-1", "error_class": "BenchmarkWindowClosed", "prompt_tokens": 4, "warmup": true}}

FAILED benchmarks/trie/tests/test_benchmark_cutoff.py::test_admitted_warmup_stopped_before_send_keeps_cancellation_schema
  AssertionError: 'BenchmarkWindowClosed' == 'CancelledError'
2 failed, 8 deselected
```

## Change

- Added `admitted = False` / `admitted = True` after `CLIENT_ADMIT` in `Client._send_warmup`.
- Gated `REQUEST_FAILED` emission on `admitted` and mapped `BenchmarkWindowClosed` to `"CancelledError"`.

## Verification and removal controls (`2d38d43`)

```text
# Patched Trie suite
.venv-trie/bin/python -m pytest -q benchmarks/trie/tests
247 passed, 2 skipped in 18.58s

# Full removal control (revert benchmarks/trie/src/trie/client.py)
2 failed, 8 deselected (both new tests fail)

# Partial removal control 1 (drop admitted guard)
1 failed, 1 passed (test_warmup_stopped_before_admission_emits_no_request_failed fails)

# Partial removal control 2 (drop BenchmarkWindowClosed -> CancelledError mapping)
1 failed, 1 passed (test_admitted_warmup_stopped_before_send_keeps_cancellation_schema fails)

# Non-engine Python test suite + repo checks
uv run --locked --extra client --extra frontend --extra indexer --extra planner --extra test pytest -q tests --ignore=tests/engine
572 passed, 6 skipped, 55 subtests passed in 53.91s

python3 tools/check_agent_files.py  # exit 0
uv lock --check                     # exit 0
```
