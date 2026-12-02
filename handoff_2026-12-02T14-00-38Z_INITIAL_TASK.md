# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-02T14:00:28Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

Prior handoffs document a **runaway handoff-refresh loop**: repeating "leave a
timestamped handoff" instead of doing real work. Do **not** keep this loop
alive as a side effect. Write this durable record once, then **await explicit
user instructions** and do real work only if asked.

## Current repo state

- Fast offline guard `SEED=42 bash scripts/check.sh` passes (experiment
  drivers import cleanly; golden-baseline / goldens-clean / data-coverage /
  json-artifact guards pass).
- No `.verify_snapshot/` and no `.verify_reports/` — no interrupted/live
  verification run to recover.
- `experiments/`, `data/`, `ledger/` unmodified. Dependency stack provisioned
  (numpy 2.5.4, pandas 3.0.6, scipy 1.18.1, pyarrow 26.0.0, statsmodels
  0.15.0, yfinance 1.7.0).

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments,
change gates/outcomes, modify canonical artifacts, or commit unprompted.**

Optional real work — run **only if the user explicitly asks**:

1. **Extended reproduction** — `SEED=42 python3 run_all_verification.py
   --extended` (≈21 min); confirm all 18 extended drivers reproduce with 0
   differences (numeric_tol=1e-4). Overwrites `experiments/` while running and
   restores goldens afterward; never leave it half-finished (recover with
   `--restore-only`).
2. **Report status to the user and stop.** Do **not** write another handoff as
   a side effect.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output
  or leave a run half-finished. Recover with `--restore-only`.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention
  (overnight reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`,
  run `check_golden_baseline.py --update`, overwrite goldens, create
  `.github/workflows/` CI gates, or commit — unless the user explicitly asks.
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Closed — do not reopen E049/E050 or E041/E042.

## Verification Commands (only if explicitly requested)

```bash
SEED=42 bash scripts/check.sh
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 python3 scripts/check_goldens_clean.py
SEED=42 python3 scripts/check_data_coverage.py
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py
SEED=42 python3 run_all_verification.py --extended
```

## Handoff Provenance

- **Durable record:** this timestamped file in the repo root.
- This session did not modify any source, artifact, or ledger, and did not
  commit. It left only this handoff file.
