# Agentic Handoff — Quantitative-Trading-Public-Research-Prompted

**Created:** 2026-12-22T04:16:26Z
**Session:** Handoff session (user-requested initial task)
**Branch/state:** clean working tree (0 modified/untracked); HEAD `main` @ `e0ebd20bcfeddfa44d0879f15991f961d89a6ffc`, equal to `origin/main` (`## main...origin/main`, 0 ahead / 0 behind); `.verify_snapshot/ACTIVE.json` absent (no live verification run).
**Durable artifacts:** canonical copy at `ledger/HANDOFF.md`; identical timestamped root artifact at `handoff_2026-12-22T04-16-26Z_INITIAL_TASK.md`. This handoff supersedes `handoff_2026-12-22T04-15-04Z_INITIAL_TASK.md` (the immediately preceding handoff of the same task).

## Project
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043); surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Key conventions (read AGENTS.md fully before acting)
- Always use `SEED=42` for reproducibility.
- `experiments/*.json` are committed golden artifacts; verification drivers back them up and restore them — never commit verification output.
- Cache coverage is enforced: `scripts/check_data_coverage.py` requires every `data.download()` call site's cache file to exist, be git-tracked, and match `ledger/data_baseline.json`. Offline mode `QUANT_RESEARCH_OFFLINE=1`.
- Lint: run `python3 -m py_compile` on changed files (no separate linter configured).
- Dependencies: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance); cvxpy/cvxopt optional; system Python 3.12.3 has no numpy — provision an isolated venv first.

## Verification commands
```
SEED=42 bash scripts/check.sh          # fast convention check (~seconds, offline)
SEED=42 python3 run_all_verification.py --skip-slow   # convention only
SEED=42 python3 run_all_verification.py               # quick full (~8 min)
SEED=42 python3 run_all_verification.py --restore-only # recover goldens if interrupted
```

## Guards verified at handoff time (all passing)
- `python3 scripts/check_golden_baseline.py` — ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT
- `python3 scripts/check_goldens_clean.py` — ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD
- `python3 scripts/check_data_coverage.py` — ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED

## Known gotchas
- Do not create `.github/workflows/verification-gate.yml` — CI gate cannot be created by automated agents; template at `.github/workflow-templates/verification-gate.yml` requires maintainer via GitHub UI.
- `scripts/check_goldens_clean.py` fails if a tracked artifact under `experiments/` differs from HEAD; restore with `run_all_verification.py --restore-only` or `git checkout -- experiments/`.
- Do not re-pin goldens or data baselines to silence a verification failure; a deliberate published-number change must be recorded in the ledger first (see E050 precedent).

## Pending next steps / open items
- Initial task only: this handoff request itself is the task for the next session. Re-confirm clean tree + the three guards above, report handoff written, stop. No new research or verification unless explicitly requested by the user.

## Handoff instruction
Next agentic session: open `AGENTS.md`, then read `handoff_2026-12-22T04-16-26Z_INITIAL_TASK.md` (or `ledger/HANDOFF.md`, identical). If the only task supplied is this handoff, report completion and stop; otherwise act on the user's substantive request. Update `ledger/HANDOFF.md` with any new open items before ending the session.
