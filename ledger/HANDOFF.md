# Agentic Handoff — Quantitative-Trading-Public-Research-Prompted

**Created:** 2026-12-21T23:46:46Z
**Session:** New session — ses_d64ffe7c1ffeOttfI5f0pEu5Kt
**Branch/state:** clean working tree; latest commit `d59a47ca` (`chore(kilo): checkpoint agent session`)

## Project
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043); surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Key conventions (read AGENTS.md fully before acting)
- Always use `SEED=42` for reproducibility.
- `experiments/*.json` are committed golden artifacts; verification drivers back them up and restore them — never commit verification output.
- Cache coverage is enforced: `scripts/check_data_coverage.py` requires every `data.download()` call site's cache file to exist, be git-tracked, and match `ledger/data_baseline.json`. Offline mode `QUANT_RESEARCH_OFFLINE=1`.
- Lint: run `python3 -m py_compile` on changed files (no separate linter configured).
- Dependencies: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance); cvxpy/cvxopt optional.

## Verification commands
```
SEED=42 bash scripts/check.sh          # fast convention check (~seconds, offline)
SEED=42 python3 run_all_verification.py --skip-slow   # convention only
SEED=42 python3 run_all_verification.py               # quick full (~8 min)
SEED=42 python3 run_all_verification.py --restore-only # recover goldens if interrupted
```

## Known gotchas
- Do not create `.github/workflows/verification-gate.yml` — CI gate cannot be created by automated agents; template at `.github/workflow-templates/verification-gate.yml` requires maintainer via GitHub UI.
- `scripts/check_goldens_clean.py` fails if a tracked artifact under `experiments/` differs from HEAD; restore with `run_all_verification.py --restore-only` or `git checkout -- experiments/`.

## Pending next steps / open items
- None identified in this session (no active task, board empty).

## Handoff instruction
Next agentic session: open `AGENTS.md`, run `SEED=42 bash scripts/check.sh`, then act on the user's next request. Update this HANDOFF.md with any new open items before ending the session.