# INITIAL TASK — Handoff for Next Agent Session

**Timestamp (UTC): 2026-11-28T17:14:34Z**
**Repository:** Quantitative-Trading-Public-Research-Prompted
**Branch/HEAD:** main — a9ee96a2acb2f9c6a4ec4646624731d545fe1fed (2026-11-28 17:13:35 +0000)
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Working Tree:** clean aside from `src/__pycache__/cache_keys.cpython-312.pyc` (compiled artifact, gitignored). No `.verify_snapshot/` pending. Canonical `experiments/`, `data/`, `ledger/` match HEAD (origin/main == HEAD).

## Session Summary

- Responded to user request: *"Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"*
- Wrote this durable initial-task handoff at repo root, superseding all prior INITIAL_TASK handoffs.
- Verified repository state against live HEAD before writing: HEAD == origin/main == `a9ee96a2acb2f9c6a4ec4646624731d545fe1fed`; no `.verify_snapshot/`; `git status --short experiments/ data/ ledger/` clean.

## CLEAR INITIAL TASK

**Await explicit user instructions; no open research task.**

The next agentic work session must:

1. Confirm canonical state: `git log -1 --format="%H"` and `git status --short experiments/ data/ ledger/`; confirm HEAD == origin/main; confirm no `.verify_snapshot/`.
2. Run `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` to confirm goldens match the pinned baseline.
3. Read `ledger/RESEARCH_LEDGER.md` for surviving validated strategies and open items (research phase closed, E001–E043).
4. Optionally run `SEED=42 bash scripts/check.sh` (or `make check`) to confirm goldens + data coverage + JSON guards are green — only if the user directs it.
5. If the session itself hands off, create its own timestamped durable handoff following the established pattern (`HANDOFF_YYYY-MM-DDTHH-MM-SSZ_INITIAL_TASK.md` at repo root) and update the `handoff_CURRENT.md` / `handoff_LATEST.md` symlinks.

Do **not** re-run verification, modify experiments, or change baselines without explicit direction. Do **not** invent new tasks, create additional handoffs unprompted, or re-open closed items (E049/E050 optimizer determinism + exact KKT enumeration; E041/E042 ill-conditioned QP drift — all closed, artifacts reproduce 0 diffs).

## First Steps (verify state)

- `git log -1 --format="%H"` and `git status --short experiments/ data/` — confirm HEAD == origin/main and canonical artifacts unmodified.
- Confirm no `.verify_snapshot/` directory exists (no interrupted run to recover).
- Read `ledger/RESEARCH_LEDGER.md` for the surviving validated strategies and open items.
- Quick check before any change: `SEED=42 bash scripts/check.sh` (or `make check`) to confirm goldens + data coverage + JSON guards are green.

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — verification backs them up and restores them; never commit verification output or leave a run half-finished.
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json`; data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json`.
- Optimizer: validate on problem constraints, not solver exit status (see `tests/test_portfolio_opt.py`, ledger E049/E050).
- Always use `SEED=42`. Close-to-close is the v1.2.3 primary convention.
- CI workflow cannot be created by automated agents. Use local `make check/verify/*`.
- Never re-pin artifacts to silence drift unless following the re-pinning process; the committed golden is the authoritative record.

## Handoff provenance

Supersedes all previous INITIAL_TASK handoffs (including `HANDOFF_2026-11-28T17-14-12Z_INITIAL_TASK.md`). This file is the authoritative initial-task message for the next session.

Handoff written by agent at 2026-11-28T17:14:34Z.
" \
filePath">
/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted/HANDOFF_2026-11-28T17-14-34Z_INITIAL_TASK.md