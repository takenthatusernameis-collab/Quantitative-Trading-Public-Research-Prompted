# Durable Handoff — Quantitative-Trading-Public-Research-Prompted

**Created:** 2026-12-27T20:13:46Z
**Session:** previous agentic work session ended cleanly.

## Current state

- Working tree is clean (`git status --short` returned nothing).
- HEAD commit: `64308adf chore(kilo): checkpoint agent session`.
- Repo is a quantitative-strategy research project on 2014–2026 US equities, futures, and macro data (research phase complete, E001–E043).

## Baseline integrity (read before running the suite)

`experiments/*.json` are committed research artifacts. The verification suite overwrites them while re-running drivers and restores them afterwards — **never leave a verification run half-finished**, and never commit verification output.

- `scripts/check.sh` runs `check_goldens_clean.py` (step 0.5c) and `check_golden_baseline.py` (step 0.5d).
- A live verification run is reported, not failed.
- Recovery: `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`).
- Replacing an artifact requires re-pinning (`python3 scripts/check_golden_baseline.py --update`) and recording in `ledger/RESEARCH_LEDGER.md`.

## Quick verification commands (always use `SEED=42`)

- Convention robustness only (~seconds, offline): `SEED=42 bash scripts/check.sh` or `make check`
- Quick full verification (~8 min): `SEED=42 python3 run_all_verification.py` or `make verify-quick`
- Extended (~21 min): `SEED=42 python3 run_all_verification.py --extended`
- Full (~15 min): `SEED=42 python3 run_all_verification.py --full`
- Skip slow steps: `SEED=42 python3 run_all_verification.py --skip-slow`

## Key conventions

- Use `SEED=42` for walk-forward + placebo RNG.
- Python 3; no separate linter — run `python3 -m py_compile` on changed files.
- Close-to-close is the v1.2.3 primary convention; overnight decomposition reported alongside.
- Drivers live in `experiments/`; core lib in `src/`.
- `cvxpy`/`cvxopt` optional; portfolio optimizer falls back to `scipy.optimize`.
- Data: cached parquet in `data/` (gitignored except pinned 2026-10-12 / 2026-10-11 vintages). `QUANT_RESEARCH_OFFLINE=1` in verification suite — missing cache fails hard. Add inputs by committing + `python3 scripts/check_data_coverage.py --update`.

## Next agentic work session — initial task

No task is currently queued. When ready to begin the next session:

1. Read `HANDOFF.md` and `AGENTS.md` fully.
2. Check `git status` to confirm a clean working tree.
3. Run `SEED=42 bash scripts/check.sh` to confirm baseline integrity before making changes.
4. Pick a concrete task (bug fix, refactor, new experiment driver, or verification improvement).
5. Make changes, run `python3 -m py_compile` on changed files, then run the relevant verification command.
6. Do NOT commit unless explicitly asked by the user.

**Handoff complete.** Nothing is in progress; the repo is in a clean, verifiable state.