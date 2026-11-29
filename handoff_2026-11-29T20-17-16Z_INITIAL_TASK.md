# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T21:20:18Z
**Session ID**: Initial handoff for next agentic session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

This is an independent reproducible quantitative-strategy research project on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. Research phase complete (E001–E043). Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands Reference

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
```

## Key Integrity Notes

- **Never leave verification half-finished**: The verification suite overwrites `experiments/*.json` and restores them afterwards. A run that is killed stays recoverable via `.verify_snapshot/`.
- **Recovery**: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- **Golden baseline**: Compare with `ledger/golden_baseline.json` SHA-256 fingerprints. Never re-pin as side effect of verification.
- **Data cache**: Pinned vintages in `data/vintages.json` (2026-10-12) and `data/fundamentals_vintages.json` for E029. Cache coverage is enforced invariant.

## Current State

- Research phase: **COMPLETE** (E001–E043)
- Ledger: `ledger/RESEARCH_LEDGER.md` contains surviving validated strategies
- Verification suite: Ready to run with `SEED=42`
- No active verification run in progress (check `.verify_snapshot/ACTIVE.json` if uncertain)

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity
2. Choose verification tier based on time budget:
   - `make check` — fast offline check
   - `make verify-quick` — 8 min full driver re-execution
   - `make verify-extended` — 21 min with all 26 drivers
   - `make verify-full` — 15 min with full sensitivity grid
3. Check `ledger/RESEARCH_LEDGER.md` for current dispositions and any open items

## Important Files

- `AGENTS.md` — Project commands & conventions (this file's source of truth)
- `ledger/RESEARCH_LEDGER.md` — Experiment dispositions and evidence
- `ledger/golden_baseline.json` — SHA-256 pinned artifact fingerprints
- `ledger/data_baseline.json` — SHA-256 pinned data cache fingerprints
- `scripts/check_goldens_clean.py` — Working tree vs HEAD artifact check
- `scripts/check_golden_baseline.py` — Artifacts vs pinned baseline check
- `scripts/check_data_coverage.py` — Data cache coverage enforcement

---

*This handoff was created automatically at session initialization.*