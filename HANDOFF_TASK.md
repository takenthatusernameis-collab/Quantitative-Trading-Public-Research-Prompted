# Handoff Task — Initial Task Message

**Created:** 2026-12-20T14:47:42Z
**Session:** Kilo agentic work session

## Task

Run the verification suite on the quantitative-trading research repo and confirm all experiments reproduce cleanly against the committed golden baselines.

## Working Directory

`/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Recommended Next Steps (in order)

1. **Restore any pending verification snapshot** (if an interrupted run exists):
   ```
   SEED=42 python3 run_all_verification.py --restore-only
   ```
   Or `git checkout -- experiments/` to restore canonical goldens.

2. **Run convention robustness + template validation (fast, offline):**
   ```
   SEED=42 bash scripts/check.sh
   # or
   make check
   ```

3. **Run quick full verification (8 drivers, ~8 min):**
   ```
   SEED=42 python3 run_all_verification.py
   # or
   make verify-quick
   ```

4. **Verify changed files compile:**
   ```
   python3 -m py_compile <changed files>
   ```

## Key Conventions to Keep

- Always run with `SEED=42`.
- `experiments/*.json` are canonical committed goldens — never commit verification output.
- The suite backs up and restores goldens automatically; never leave a run half-finished.
- Any new `data.download()` input must be committed to `data/` and re-pinned via `python3 scripts/check_data_coverage.py --update`.
- Re-pinning a golden requires `python3 scripts/check_golden_baseline.py --update` and must be recorded in `ledger/RESEARCH_LEDGER.md`.
- All drivers run offline under `QUANT_RESEARCH_OFFLINE=1` during verification.

## Research Status

- Research phase complete (E001–E043). Surviving strategies documented in `ledger/RESEARCH_LEDGER.md`.
- Repo is bit-reproducible for all 18 extended drivers (n_drivers=18, n_failed_drivers=0, numeric_tol=1e-4) as of 2026-11-23T05:17Z.

## Blockers / Notes

- None identified at session end 2026-12-20T14:47:42Z.
