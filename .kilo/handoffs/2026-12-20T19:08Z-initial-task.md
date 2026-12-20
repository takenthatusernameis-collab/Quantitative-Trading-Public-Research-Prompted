# Agentic Work Session Handoff

**Timestamp:** 2026-12-20T19:08:13Z
**Working directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch:** main
**Git status:** clean (no uncommitted changes)
**Last commit:** 725bf3a8 chore(kilo): checkpoint agent session

## Project context

Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## No pending task

There is no active coding task assigned. The working tree is clean and all verification goldens are committed. The next session should begin by checking for new user instructions; absent that, run the convention check to confirm nothing drifted:

```bash
SEED=42 bash scripts/check.sh
```

## Key commands (from AGENTS.md)

- Fast check (offline, seconds): `SEED=42 bash scripts/check.sh`
- Quick verify (~8 min): `SEED=42 python3 run_all_verification.py`
- Extended verify (~21 min): `SEED=42 python3 run_all_verification.py --extended`
- Recover after interrupted run: `SEED=42 python3 run_all_verification.py --restore-only`

## Baseline integrity (read before running the suite)

`experiments/*.json` are the canonical research artifacts. The verification suite overwrites them while re-running drivers and restores them afterwards — **a verification run must never be left half-finished**. If interrupted, recover with `--restore-only` (or `git checkout -- experiments/`).

Never commit verification output as a side effect of running the suite. Re-pinning an artifact requires `python3 scripts/check_golden_baseline.py --update` and must be recorded in the ledger first.

## Dependencies

`pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance). `cvxpy`/`cvxopt` optional; portfolio optimizer falls back to `scipy.optimize`.

Always use `SEED=42`. Drivers run offline with `QUANT_RESEARCH_OFFLINE=1` during verification.
