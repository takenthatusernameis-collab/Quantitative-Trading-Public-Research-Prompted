# Agentic Work Session Handoff

**Timestamp**: 2026-12-01T16:07:36Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Session**: Initial task message for next agentic work session

## Project Context

Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Session Status (as of this handoff)

- **No verification run in progress**: `.verify_snapshot/` does not exist — no owning pid / no stale snapshot pending.
- **Git working tree clean except `__pycache__`**: only compiled Python cache files show as modified; no source or artifact changes are pending.
- **Baseline intact**: `experiments/*.json` match HEAD; no golden files captured by an interrupted run.

## Quick Start Commands

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
# or
make check

# Quick full verification (~8 min; 8 experiment drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min; quick + 18 more committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full

# Recover the golden artifacts after an interrupted verification run
SEED=42 python3 run_all_verification.py --restore-only
```

## Key Artifacts

- **Golden files**: `experiments/*.json` — canonical research artifacts (never modified by verification)
- **Ledger**: `ledger/RESEARCH_LEDGER.md` — surviving validated strategies
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Verification**: `run_all_verification.py` backs up goldens before re-running and restores after

## Critical Rules

1. **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores afterwards
2. **Always use `SEED=42`** for reproducibility
3. **Do not commit verification output** — restore goldens first with `--restore-only`
4. **Cache coverage is enforced** — all data inputs must be pinned per `ledger/data_baseline.json`
5. **No separate linter** — run `python3 -m py_compile` on changed files

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy status
3. Determine if new experiments or verification runs are needed
4. Follow pre-registration discipline for any new experiments

---
*This handoff was created automatically at session start. Update as needed for subsequent sessions.*
