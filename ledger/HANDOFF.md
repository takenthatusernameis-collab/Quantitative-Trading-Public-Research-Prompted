# Agentic Work Session Handoff

**Created:** 2026-12-21T23:44:46Z
**Working tree:** clean (no uncommitted changes)
**HEAD:** 5f2c9c15 chore(kilo): checkpoint agent session

## Project state
- Quantitative-strategy research repo on 2014–2026 US equities/futures/macro.
- Research phase complete (E001–E043). Surviving strategies documented in `ledger/RESEARCH_LEDGER.md`.
- Canonical artifacts: `experiments/*.json` (committed goldens). Verification never modifies them permanently.
- Dependencies: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance).

## Next session — recommended initial task
Run the fast convention-robustness check + template validation (offline, seconds):
```
SEED=42 bash scripts/check.sh
# or: make check
```
Then, if green, run quick verification (~8 min):
```
SEED=42 python3 run_all_verification.py
# or: make verify-quick
```

## Critical constraints (read AGENTS.md fully before acting)
- `experiments/*.json` are overwritten by verification runs and restored afterwards — never leave a verification run half-finished; restore with `SEED=42 python3 run_all_verification.py --restore-only` if interrupted.
- Never commit verification output as a side effect of running the suite.
- Data coverage invariant: every `data.download()` call site must resolve to a committed, SHA-256-pinned cache file in `ledger/data_baseline.json`; runs use `QUANT_RESEARCH_OFFLINE=1`.
- Lint: run `python3 -m py_compile` on changed Python files (no separate linter).
- CI workflow cannot be created by automated agents; template at `.github/workflow-templates/verification-gate.yml`.

## No open blockers
