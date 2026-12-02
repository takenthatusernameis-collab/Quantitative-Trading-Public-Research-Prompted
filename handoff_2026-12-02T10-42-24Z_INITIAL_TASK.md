# Durable Handoff — Next Agentic Work Session

**Created:** 2026-12-02T10:42:24Z
**Session:** agentic session starting
**Repo:** Quantitative-Trading-Public-Research-Prompted
**Branch:** HEAD = 88cf5725 (chore(kilo): checkpoint agent session)

## Pending task (initial task message for next session)

No specific task was defined in this session. The next work session should:

1. Determine the user's intended task (check board messages, git history, and any open issues/PRs).
2. If resuming verification work, use `SEED=42 bash scripts/check.sh` (or `make check`) per AGENTS.md.
3. Never leave `run_all_verification.py` half-finished — restore goldens with `SEED=42 python3 run_all_verification.py --restore-only` if interrupted.
4. Never commit verification output into `experiments/`.

## Working tree state

- Uncommitted: `scripts/__pycache__/*.cpython-312.pyc` and `src/__pycache__/*.cpython-312.pyc` and `tests/__pycache__/*.cpython-312.pyc` (ignored pyc files, safe to leave).

## Relevant commands (from AGENTS.md)

```bash
SEED=42 bash scripts/check.sh
SEED=42 python3 run_all_verification.py --skip-slow
SEED=42 python3 run_all_verification.py --restore-only
```

## Notes

- AGENTS.md governs baseline integrity, reproducibility (SEED=42), offline data coverage, and golden-file rules.
- Do not commit `experiments/*.json` changes unless intentionally re-pinning goldens with `scripts/check_golden_baseline.py --update` and recording it in the ledger.

(End of file - total 32 lines)