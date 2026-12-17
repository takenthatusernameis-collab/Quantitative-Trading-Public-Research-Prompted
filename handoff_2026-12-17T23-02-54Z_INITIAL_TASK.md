# Agentic Work Session Handoff

**Timestamp**: 2026-12-17T23:02:54Z
**Session ID**: Initial session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands Reference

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

# Convention robustness only (reads JSONs, no writes)
SEED=42 python3 verify_convention_robustness.py
#   or
make verify

# Recover the golden artifacts after an interrupted verification run
SEED=42 python3 run_all_verification.py --restore-only
```

## Key Notes for Next Session

- **Golden artifacts**: `experiments/*.json` are canonical research artifacts. The verification suite backs them up before re-running and restores them afterward — never leave a run half-finished.
- **Never commit verification output**: if interrupted, restore with `run_all_verification.py --restore-only` (or `git checkout -- experiments/`).
- **Reproducibility**: Always use `SEED=42` (walk-forward + placebo RNG).
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages). E029 fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`. Cache coverage enforced via `scripts/check_data_coverage.py`.
- **Baseline integrity**: `scripts/check_golden_baseline.py` compares tracked artifacts with SHA-256 fingerprints in `ledger/golden_baseline.json`. Never re-pin as a side effect of verification.
- **CI gate**: Template at `.github/workflow-templates/verification-gate.yml` — must be created manually via GitHub UI (controller cannot create it; `GITHUB_TOKEN` lacks workflows push permission).
- **Optimizer determinism**: `src/portfolio_opt.py` validates solver answers on constraints, never exit status (E050 exact KKT active-set enumeration, commit `72dc947`). Pinned by `tests/test_portfolio_opt.py`.

## Initial Task for Next Session

1. Run `SEED=42 bash scripts/check.sh` to verify the environment and convention robustness.
2. Review `ledger/RESEARCH_LEDGER.md` for current strategy status (REJECTED / PARTIAL / surviving).
3. Run `SEED=42 python3 run_all_verification.py --verify-quick` (or `make verify-quick`) to confirm the 8 drivers in block 5a reproduce against committed goldens.
4. Refer to `AGENTS.md` for the full command reference and project conventions.
