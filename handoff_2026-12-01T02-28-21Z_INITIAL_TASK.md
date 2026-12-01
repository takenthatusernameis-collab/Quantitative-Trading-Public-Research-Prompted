# Durable Handoff — Initial Task Message

**Created:** 2026-12-01T02:28:21Z
**Workspace:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch/HEAD:** (not inspected)

## Purpose
This is the initial handoff message for the next agentic work session. No specific task was assigned beyond leaving this durable, timestamped marker.

## Repo context (quantitative-strategy research)
- Research phase complete (E001–E043); validated strategies documented in `ledger/RESEARCH_LEDGER.md`.
- Canonical artifacts: `experiments/*.json` (committed goldens). Verification re-runs drivers and restores them afterwards — never leave a verification run half-finished.
- Seed: `SEED=42`.

## Common commands
```bash
# Convention-robustness check (~seconds, offline)
SEED=42 bash scripts/check.sh   # or: make check

# Quick verification (~8 min)
SEED=42 python3 run_all_verification.py   # or: make verify-quick

# Individual driver example
SEED=42 python3 experiments/run_e025.py
```

## Verification guards (read before touching `experiments/`)
- `scripts/check_goldens_clean.py` fails when a tracked artifact under `experiments/` differs from HEAD or a stale snapshot is pending.
- `scripts/check_golden_baseline.py` compares `experiments/` against SHA-256 fingerprints pinned in `ledger/golden_baseline.json`. Re-pin only via `--update` after a deliberate code change recorded in the ledger.
- `scripts/check_data_coverage.py` requires every `data.download()` cache file to exist, be git-tracked, and match `ledger/data_baseline.json`. Runs offline (`QUANT_RESEARCH_OFFLINE=1`).

## Recovery
If a verification run was interrupted: `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`).

## Next steps
No pending task. When a real task arrives, inspect `AGENTS.md`, run `python3 -m py_compile` on changed files, and do not commit unless explicitly asked.
