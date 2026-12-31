# Durable Handoff — Initial Task

## Timestamp
2026-12-31T18:20:03Z

## Context
Repository: `Quantitative-Trading-Public-Research-Prompted`
Working directory: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Initial task for next session
Run the convention-robustness check + template validation and confirm the golden baselines are clean:

```bash
SEED=42 bash scripts/check.sh
#   or
make check
```

This runs `py_compile`, `check_goldens_clean.py` (working tree vs HEAD), and `check_golden_baseline.py` (every tracked artifact under `experiments/` vs the SHA-256 pinned in `ledger/golden_baseline.json`).

## Verification suite (if deeper validation is needed)
Quick full verification (~8 min):
```bash
SEED=42 python3 run_all_verification.py
```

Extended (~21 min):
```bash
SEED=42 python3 run_all_verification.py --extended
```

Full (~15 min):
```bash
SEED=42 python3 run_all_verification.py --full
```

## Critical constraints (read AGENTS.md fully before running)
- `experiments/*.json` are canonical research artifacts. Verification overwrites them while re-running drivers and restores them afterwards — **never leave a verification run half-finished**.
- If interrupted, recover: `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`).
- **Do not commit verification output** — if a run is interrupted, the working tree holds driver output instead of goldens. Restore before committing.
- Replacing an artifact requires re-pinning it (`python3 scripts/check_golden_baseline.py --update`), which puts the replacement in the diff. Never re-pin as a side effect of running the suite.
- Data coverage is an enforced invariant: `scripts/check_data_coverage.py` resolves every `data.download()` call site statically and requires each cache file exists, is git-tracked, and matches the SHA-256 pinned in `ledger/data_baseline.json`. The suite re-executes every driver with `QUANT_RESEARCH_OFFLINE=1`.
- Lint/format: no separate linter; run `python3 -m py_compile` on changed files.

## CI gate note
The intended CI gate (`.github/workflows/verification-gate.yml`) cannot be created by automated agents — a maintainer must create it via the GitHub UI. Template at `.github/workflow-templates/verification-gate.yml` with instructions in `VERIFICATION_GATE_TEMPLATE.md`.

## Dependencies
`pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance). cvxpy/cvxopt optional; portfolio optimizer falls back to scipy.optimize when absent.

## Relevant files
- `AGENTS.md` — project commands & conventions (read before acting)
- `ledger/RESEARCH_LEDGER.md` — surviving validated strategies
- `ledger/golden_baseline.json` — SHA-256 fingerprints of committed artifacts
- `ledger/data_baseline.json` — SHA-256 fingerprints of pinned data caches
- `scripts/check.sh` — convention-robustness check + template validation
- `scripts/check_goldens_clean.py` — working tree vs HEAD
- `scripts/check_golden_baseline.py` — artifacts vs pinned fingerprints
- `scripts/check_data_coverage.py` — data cache coverage invariant
- `run_all_verification.py` — full verification suite
- `experiments/*.json` — committed experiment artifacts (do not modify directly)
