# Agentic Work Session Handoff — INITIAL TASK

**Timestamp**: 2026-12-04T23:57:01Z
**Session ID**: Initial handoff for next agentic work session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Git state at handoff**: branch `main`, working tree clean, HEAD `f782a3d1`

## INITIAL TASK (do this first)

Run the fast convention-robustness check to confirm the environment is healthy,
then verify the committed golden baseline reproduces:

```bash
SEED=42 bash scripts/check.sh
```

If `scripts/check.sh` reports a golden mismatch or a stale `.verify_snapshot/`
is pending, STOP and recover before doing anything else:

```bash
SEED=42 python3 run_all_verification.py --restore-only
```

Only after `scripts/check.sh` is green, confirm the extended baseline
reproduces (bounded, ~21 min, writes only to gitignored `.verify_reports/`):

```bash
SEED=42 python3 run_all_verification.py --extended
```

Expected: `n_drivers=18`, `n_failed_drivers=0`, all 18 extended drivers
reproduce with 0 differences at `numeric_tol=1e-4`. Record the observed
result in the next handoff. Do NOT re-pin any artifact to silence a
tolerance violation; re-pinning is only for a deliberate, ledger-recorded
code change (see E050 precedent).

## Project Context

Independent reproducible quantitative-strategy research on 2014–2026 US
equities, futures, and macro data. Research phase complete (E001–E043). All
experiments are pre-registered with falsification expectations and promotion
gates. Surviving validated strategies are documented in
`ledger/RESEARCH_LEDGER.md`.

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

- `experiments/*.json` are the canonical research artifacts.
- The verification suite overwrites them while re-running drivers and restores
  them afterward. A run must never be left half-finished.
- Backup lives in repo-local `.verify_snapshot/` with an `ACTIVE.json` marker
  holding the owning pid; a killed run stays recoverable.
- Recovery: `SEED=42 python3 run_all_verification.py --restore-only`
  (or `git checkout <commit> -- experiments/<file>` if HEAD already carries a
  captured run — see `ledger/golden_baseline.json` for the pinned SHA-256).
- `scripts/check_goldens_clean.py` fails if a tracked artifact under
  `experiments/` differs from HEAD or a stale snapshot is pending.
- `scripts/check_golden_baseline.py` compares every tracked artifact with the
  SHA-256 pinned in `ledger/golden_baseline.json`; re-pinning requires
  `--update` and puts the replacement in the diff.

## Reproducibility

- **Seed**: Always use `SEED=42`.
- **Convention**: Close-to-close is the v1.2.3 primary convention; overnight
  decomposition reported alongside.
- **Data**: Cached parquet in `data/` (gitignored except pinned 2026-10-12 and
  2026-10-11 vintages); coverage enforced by
  `scripts/check_data_coverage.py` vs `ledger/data_baseline.json`.
- **Offline**: Verification re-executes every driver with
  `QUANT_RESEARCH_OFFLINE=1`; a missing cache entry fails hard.
- **Optimizer**: `src/portfolio_opt.py` validates solver answers on the
  problem's constraints, never the solver exit status (ledger E049/E050).

## Current State

- Research phase complete (E001–E043).
- Working tree clean; no active verification run in progress (snapshot clean).
- Verified strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Next Steps

1. Execute the INITIAL TASK above and record the observed result.
2. Review `ledger/RESEARCH_LEDGER.md` for current strategy dispositions.
3. Pick one bounded, high-value, verifiable improvement; avoid control-marker
   only commits and infrastructure redesign.
4. End the session by refreshing this handoff with what changed, what was
   verified, what remains unresolved, and one precise next task.

---
*This handoff provides durable, timestamped context for the next agentic work session.*