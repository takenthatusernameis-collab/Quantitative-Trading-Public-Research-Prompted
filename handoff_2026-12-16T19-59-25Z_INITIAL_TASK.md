# Durable Handoff — Initial Task Message

## Timestamp
Created: 2026-12-17T01:21:22Z

## Summary
Pending review and continuity note for the next agentic work session. No code changes have been requested; this is a handoff placeholder.

## Instructions for Next Session
1. Read `AGENTS.md` at the repo root for project commands and conventions (verification suite, golden files, seed `SEED=42`, offline mode `QUANT_RESEARCH_OFFLINE=1`).
2. Before running the verification suite, confirm no live run owns `.verify_snapshot/ACTIVE.json`; if a prior run was interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`).
3. Never commit verification output or experiment `.json` artifacts under `experiments/` unless explicitly asked; restoring goldens takes priority.
4. Preferred quick checks: `SEED=42 bash scripts/check.sh` or `make check`.
5. Use `python3 -m py_compile` on any changed Python file.

## Open Items
None explicitly requested by user.
