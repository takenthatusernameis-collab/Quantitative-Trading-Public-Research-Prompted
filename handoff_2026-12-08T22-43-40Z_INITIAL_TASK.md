# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-08T22:43:40Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `b9057b6771e81326c16996e1f7e71a6049b0e6b4` (in sync with `origin/main`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## State

No work performed since `handoff_2026-12-08T22-37-08Z_INITIAL_TASK.md` (2026-12-08T22:37:08Z); that handoff remains current:
- Working tree clean, HEAD in sync with `origin/main`.
- `experiments/`, `ledger/`, `data/` clean — no canonical artifact changed.
- `.verify_snapshot/` and `.verify_reports/` absent — no interrupted or live run to recover.
- Research complete (E001–E043); E049/E050 optimizer determinism closed. Do not re-pin E041/E042 or re-run verification unprompted.

## Initial task for next session

Default: await explicit user instructions. Do not invent experiments, change pre-registered gates/outcomes, run verification, or modify golden/baseline artifacts without explicit direction.

If asked:
1. `pip install -r requirements.txt`; confirm numpy/pandas/scipy importable.
2. Confirm no live `.verify_snapshot/` owner; recover with `SEED=42 python3 run_all_verification.py --restore-only` if needed — never delete a live snapshot.
3. `SEED=42 python3 run_all_verification.py --extended` (≈21 min); confirm 0 differences across 18 extended drivers (numeric_tol=1e-4).
4. Report status and stop. Do not write another handoff as a side effect.

## Verification commands (only if explicitly requested)

```bash
SEED=42 bash scripts/check.sh
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 python3 scripts/check_goldens_clean.py
SEED=42 python3 scripts/check_data_coverage.py
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 run_all_verification.py --extended
```

Never commit; do not create `.github/workflows/` CI gates; no `.github/workflows/` modification.

---

Refreshed at explicit user request; no code, experiments, ledgers, baselines, or canonical artifacts modified.
