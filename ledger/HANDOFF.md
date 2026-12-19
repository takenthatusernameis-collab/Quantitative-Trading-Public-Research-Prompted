# Durable Handoff — Quantitative-Trading-Public-Research-Prompted

**Created:** 2026-12-19T17:52:49Z

## Context

Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Initial task for next session

No explicit task was given beyond leaving this handoff message. When the next agentic session begins:

1. Read `AGENTS.md` fully before running anything (baseline integrity, reproducibility, convention robustness rules).
2. Check `git status` and `git diff` for any uncommitted changes — verify experiments/ baseline is intact.
3. Run the convention-robustness check: `SEED=42 bash scripts/check.sh` (fast, offline, seconds).
4. If any baseline mismatch is reported, fix it **before** committing; never commit verification output.
5. Pick up whatever next experiment / research task the user assigns; respect pre-registration gates and the ledger.

## Key commands

- Fast check: `SEED=42 bash scripts/check.sh` (or `make check`)
- Quick verification (~8 min): `SEED=42 python3 run_all_verification.py` (or `make verify-quick`)
- Extended (~21 min): `SEED=42 python3 run_all_verification.py --extended`
- Full (~15 min): `SEED=42 python3 run_all_verification.py --full`
- Restore after interrupted run: `SEED=42 python3 run_all_verification.py --restore-only`
- Individual driver: `SEED=42 python3 experiments/run_e025.py` (example)

## Critical invariants

- `experiments/*.json` are committed goldens; verification overwrites then restores them — never leave a run half-finished.
- Never commit verification output; restore via `--restore-only` or `git checkout -- experiments/`.
- Offline mode: `QUANT_RESEARCH_OFFLINE=1` — missing cache entries fail hard.
- Always use `SEED=42`.
