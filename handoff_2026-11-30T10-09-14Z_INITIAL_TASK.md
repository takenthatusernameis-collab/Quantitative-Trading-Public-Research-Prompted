# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T10:09:14Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `d468384182d5d9bdd40d4f4fc32888eda6b3014d` (== `origin/main`, 0 ahead / 0 behind)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (verified live, 2026-11-30T10:09:14Z)

- Working tree clean (git status empty). main == origin/main, 0/0.
- Golden baseline CLEAN (107/107 artifacts hash-match ledger/golden_baseline.json).
- No .verify_snapshot/ or .verify_reports/ (no live/interrupted run).
- Dependencies NOT installed (numpy missing) — install before any driver/check.
- Research phase complete (E001–E043); dispositions in ledger/RESEARCH_LEDGER.md.
- Closed, do not reopen: E049/E050 optimizer determinism + exact KKT; E041/E042 drift. Do not re-pin.

## Initial Task for Next Session (CLEAR, prioritized real work)

Default: await explicit user instructions. Do not invent experiments, change gates/outcomes, modify canonical artifacts, or commit unprompted.

1. Provision dependencies: `python3 -m pip install -r requirements.txt`; confirm `python3 -c "import numpy, pandas, scipy"`.
2. Confirm no active verification run (.verify_snapshot absent); recover only if live ACTIVE.json owner.
3. Fast sanity: `SEED=42 bash scripts/check.sh` (offline, seconds) → expect PASS incl. golden-baseline and data-coverage guards.
4. Extended reproduction: `SEED=42 python3 run_all_verification.py --extended` (~21 min); confirm 18 extended drivers reproduce with 0 differences (numeric_tol=1e-4), no re-pinning.
5. Report status to user and stop. Do NOT write another handoff as a substitute for work; only create a new timestamped handoff if explicitly requested.

## Loop warning

Prior sessions repeatedly created handoff files instead of doing work. This file is a handoff only; real work is steps 1–4 above. Do not manufacture another refresh.
