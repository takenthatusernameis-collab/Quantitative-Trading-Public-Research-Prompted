# HANDOFF — Initial Task for Next Agentic Session

**Timestamp:** 2026-11-30T11:12:51Z
**Session:** New agentic work session
**Workspace:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

---

## Project Context

This is an **independent reproducible quantitative-strategy research** project on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

---

## Quick Start Commands

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
#   or
make check

# Quick full verification (~8 min; 8 experiment drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py
#   or
make verify-quick

# Extended verification (~21 min; quick + 18 more committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended
#   or
make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
#   or
make verify-full
```

---

## Key Artifacts

| Artifact | Location | Purpose |
|----------|----------|---------|
| Research Ledger | `ledger/RESEARCH_LEDGER.md` | Documents surviving validated strategies |
| Golden Baselines | `ledger/golden_baseline.json` | SHA-256 pinned experiment artifacts |
| Data Baselines | `ledger/data_baseline.json` | SHA-256 pinned data cache files |
| Experiment Outputs | `experiments/*.json` | Canonical research artifacts (committed) |
| Data Cache | `data/` | Parquet files (gitignored except pinned vintages) |

---

## Reproducibility Requirements

- **Seed**: Always use `SEED=42` (walk-forward + placebo RNG)
- **Convention**: Close-to-close is v1.2.3 primary; overnight decomposition reported alongside
- **Cache Coverage**: Enforced invariant — `scripts/check_data_coverage.py` validates all download call sites
- **Offline Mode**: Verification suite runs with `QUANT_RESEARCH_OFFLINE=1`

---

## Current State (as of this handoff)

- Research phase complete (E001–E043)
- All experiment drivers committed
- Verification suite operational (`run_all_verification.py`)
- Golden baselines pinned in `ledger/golden_baseline.json`
- Data baselines pinned in `ledger/data_baseline.json`
- E029 fundamentals snapshot pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`
- E030 16-ETF panel committed and golden re-pinned
- E041/E042 optimizer determinism fixed via E050 exact active-set enumeration (commit `72dc947`)

---

## Suggested Next Steps

1. **Run quick verification** to confirm environment integrity:
   ```bash
   SEED=42 python3 run_all_verification.py --skip-slow
   ```

2. **Review research ledger** for surviving strategies:
   ```bash
   cat ledger/RESEARCH_LEDGER.md
   ```

3. **Check for any pending tasks** in the workspace (uncommitted changes, new experiments, etc.)

4. **If extending research**: Follow pre-registration protocol — every new experiment needs a `pre_registered` JSON block with gates, falsification expectations, and sensitivity grid before execution.

---

## Important Notes

- **Never commit verification output** — `run_all_verification.py` backs up goldens before re-running and restores them afterward
- **If verification interrupted**: Run `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- **Golden integrity**: `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` are first-class steps in `scripts/check.sh` — run `make check` before committing
- **No CI workflow creation** — the controller restores `.github/workflows/` at checkpoints; maintainer must create via GitHub UI using template at `.github/workflow-templates/verification-gate.yml`

---

**End of Handoff** — Next session should start by running `make check` or `SEED=42 bash scripts/check.sh` to verify baseline integrity.