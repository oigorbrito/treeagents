# Anna — PsychAgent exact-pin smoke check

- Date: 2026-10-26
- Source: `SRC-PA`
- Repository/pin: `ECNU-ICALK/PsychAgent@469f45ef468b968b3fccd1936d7e6a0a574e4c5c`
- Adoption mode: external research clone; no source code copied into Atento.
- Environment: Python `3.12.10`; temporary clone outside the Atento worktree.
- Status: CLI/import smoke passed; end-to-end counseling run not executed.

## Procedure and result

Executed without credentials or user data:

```bash
python -m src.sample --help
```

Result: process exited successfully and displayed the standalone multi-session sample CLI, including configuration for mode, baseline/runtime, dataset, concurrency, resume, output directory and strict-config. This establishes that the exact pin's CLI entry point imports and initializes in this environment.

Follow-up checks in the external clone:

- `python -m compileall -q src` passed (syntax compilation only).
- No standard `test_*.py` / `*_test.py` files were found.
- No model or embedding credentials were present (`SGLANG_API_KEY`, `API_KEY`, `PSYCHAGENT_EMBEDDING_API_KEY`); values were not inspected. The configured baseline and runtime need model and embedding services, and backend startup explicitly requires the embedding key. Therefore no startup/E2E request was attempted, avoiding requests to configured external/private endpoints.
- Static web-surface review found `hash_password()` uses unsalted SHA-256 and CORS is configured with wildcard origins and credentials enabled. These are unqualified upstream hardening risks, not runtime exploit tests; resolve/review before any production exposure.

## Evidence boundary

This is **not** evidence that:

- model/provider inference works;
- a conversation or multi-session counseling flow completed;
- the web UI/backend starts end-to-end;
- an upstream test suite passed;
- safety/crisis, privacy, or authorization behavior passed;
- Python 3.12 is a supported environment (upstream recommends Python 3.10+ and does not provide a fully pinned environment file).

No API keys, model endpoint, database, or synthetic conversation was supplied. The README documents external model-service credentials and configuration as prerequisites. The repository README also states that there is no root license file; code copying into Atento remains blocked pending terms review.

## Outcome

```text
EXACT_PIN = 469f45ef468b968b3fccd1936d7e6a0a574e4c5c
CLI_IMPORT_SMOKE = PASS
SOURCE_SYNTAX_COMPILE = PASS
COUNSELING_E2E = BLOCKED (no controlled model/embedding endpoint credentials)
UPSTREAM_TEST_SUITE = NOT_ESTABLISHED (no standard test files found)
SAFETY_PRIVACY_QUALIFICATION = NOT_RUN
WEB_AUTH_CORS_HARDENING = BLOCKING_RISKS_IDENTIFIED (static review only)
PRODUCT_QUALIFICATION = PENDING
```

This limited smoke supports continuing the selected adaptation-base investigation, but it does not satisfy the ADR's qualification gates or prove end-to-end functionality. Next execution requires a controlled model endpoint and synthetic profile/session inputs, followed by material Atento-delta tests.
