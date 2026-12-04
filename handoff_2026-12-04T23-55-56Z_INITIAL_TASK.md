# Agentic Work Session Handoff

**Timestamp**: 2026-12-04T23:55:56Z
**Session ID**: Initial handoff for next agentic work session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Key Commands
```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min; 8 drivers in block 5a)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min; quick + 18 committed drivers)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full

# Convention robustness only (reads JSONs, no writes)
SEED=42 python3 verify_convention_robustness.py
```

## Baseline Integrity Notes
- `experiments/*.json` are the canonical research artifacts
- Verification suite overwrites them while re-running drivers and restores afterward
- Backup lives in repo-local `.verify_snapshot/` with `ACTIVE.json` marker holding owning pid
- Never leave a verification run half-finished (SIGKILL/OOM leaves it recoverable)
- Recovery: `SEED=42 python3 run_all_verification.py --restore-only`
- `scripts/check_goldens_clean.py` fails if a tracked artifact under `experiments/` differs from HEAD or a stale snapshot is pending
- `scripts/check_golden_baseline.py` compares every tracked artifact with the SHA-256 pinned in `ledger/golden_baseline.json`; re-pinning requires `--update` and puts the replacement in the diff

## Reproducibility
- **Seed**: Always use `SEED=42`
- **Convention**: Close-to-close is the v1.2.3 primary convention; overnight decomposition reported alongside
- **Data**: Cached parquet in `data/` (gitignored except pinned 2026-10-12 and 2026-10-11 vintages); coverage enforced by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json`
- **Offline**: Verification suite re-executes every driver with `QUANT_RESEARCH_OFFLINE=1`; missing cache fails hard
- Optimizer: `src/portfolio_opt.py` validates solver answers on problem constraints, never solver exit status (see ledger E049/E050)

## Current State
- Research phase complete (E001–E043)
- All experiments have pre-registered falsification expectations and sensitivity grids
- Verified strategies documented in `ledger/RESEARCH_LEDGER.md`
- No active verification run in progress (snapshot clean)

## Next Steps for New Session
1. Run `SEED=42 bash scripts/check.sh` to verify environment
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy status
3. Review any open issues or planned experiments
4. Consider running verification suite to confirm baseline integrity

---
*This handoff was created to provide durable context for the next agentic work session.*
