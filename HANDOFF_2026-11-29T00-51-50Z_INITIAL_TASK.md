# INITIAL TASK — Handoff for Next Agent Session

**Timestamp (UTC): 2026-11-29T01:55:42Z**
**Repository:** Quantitative-Trading-Public-Research-Prompted
**Branch/HEAD:** main — `370f4232d6708bca2e06eb980c165c535b192c7b` (== origin/main)
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Working Tree:** clean of tracked changes (only ignored `src/__pycache__/` bytecode differs). No `.verify_snapshot/` and no `.verify_reports/` — no interrupted verification run pending. `experiments/`, `data/`, `ledger/` match HEAD (golden baseline is *committed-contaminated*: 5 drifted files, see below).

## Session Summary

- Responded to user request: *"Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"*.
- Verified live state before writing: HEAD == origin/main == `370f4232d6708bca2e06eb980c165c535b192c7b`; no interrupted verification run pending; deps importable (`numpy, pandas, scipy, pyarrow, statsmodels`).
- **Golden baseline: BROKEN at HEAD.** `SEED=42 python3 scripts/check_golden_baseline.py` FAILs on exactly 5 pinned artifacts (pure floating-point drift; no structural/string/gate changes):
  - experiments/cointegration_large_liquid.json
  - experiments/dollar_neutral_lowbeta_large_liquid.json
  - experiments/e037_portfolio.json
  - experiments/e042_lead_config_confirmatory.json
  - experiments/pairs_large_liquid.json
- Recovery source verified: `c5038332` is an ancestor of HEAD; only those 5 files differ vs HEAD; `c5038332` blobs match the pinned SHA-256 values exactly.

## CLEAR INITIAL TASK

**Await explicit user instructions; do not modify canonical artifacts unprompted.**

The next agentic work session must:

1. Confirm canonical state: `git log -1 --format="%H"`, `git status --short experiments/ data/ ledger/ src/ scripts/ tests/`, confirm HEAD == origin/main, confirm no `.verify_snapshot/`.
2. Reproduce: `SEED=42 python3 scripts/check_golden_baseline.py` (expect FAIL on the 5 files above).
3. Recover the canonical baseline (surgical, 5 files): `git checkout c5038332 -- experiments/<the 5 files>` (or `git checkout c5038332 -- experiments/` since only these 5 differ).
4. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` → expect "ALL 107 PINNED GOLDEN ARTIFACTS MATCH"; `SEED=42 python3 scripts/check_goldens_clean.py`.
5. Commit the 5 restored files ONLY on explicit user approval (message noting it reverts a verification-run capture, per AGENTS.md).
6. Confirm data coverage: `SEED=42 python3 scripts/check_data_coverage.py`.
7. Optionally run `SEED=42 bash scripts/check.sh` — only if the user directs it.

Do **not** re-run the full verification suite, modify `experiments/`, change baselines, re-pin artifacts, or commit without explicit direction. Do **not** invent new tasks, create additional handoffs unprompted, or re-open closed items (E049/E050 optimizer determinism + exact KKT enumeration; E041/E042 ill-conditioned QP drift — all closed, artifacts reproduce 0 diffs).

## First Steps (verify state)

- `git log -1 --format="%H"` and `git status --short experiments/ data/` — confirm HEAD == origin/main and canonical artifacts unmodified.
- Confirm no `.verify_snapshot/` directory exists (no interrupted run left to recover).
- Confirm deps importable; `check_golden_baseline.py` / `check_goldens_clean.py` are stdlib-only.
- Quick check before any change: `SEED=42 bash scripts/check.sh` (or `make check`) to confirm goldens + data coverage + JSON guards are green.

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — verification backs them up and restores them; never commit verification output or leave a run half-finished.
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json`; data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json`.
- Optimizer: validate on the problem's constraints, not solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention.
- CI workflow cannot be created by automated agents; use local `make check/verify/*`.
- Never re-pin artifacts to silence drift unless following the re-pinning process; the committed golden is the authoritative record.

## Handoff provenance

Supersedes previous INITIAL_TASK handoff `HANDOFF_2026-11-29T01-52-51Z_INITIAL_TASK.md`. This file is the authoritative initial-task message for the next session.

Handoff written by agent at 2026-11-29T01:55:42Z.
