# INITIAL TASK — Handoff for Next Agent Session

**Timestamp (UTC): 2026-11-29T00:54:25Z**
**Repository:** Quantitative-Trading-Public-Research-Prompted
**Branch/HEAD:** main — eadf55de18ac8f50b06eb591dd7d6073960a2084 (== origin/main)
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Working Tree:** clean of tracked changes (only ignored `src/__pycache__/` bytecode differs). No `.verify_snapshot/` and no `.verify_reports/` — no interrupted verification run pending. `experiments/`, `data/`, `ledger/` match HEAD.

## Session Summary

- Responded to user request: *"Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"*.
- Verified live state before writing: HEAD == origin/main == `eadf55de18ac8f50b06eb591dd7d6073960a2084`; canonical artifacts unmodified; no interrupted verification run pending.
- **Environment blocker (material):** `python3 -c "import numpy, pandas"` fails with `ModuleNotFoundError: No module named 'numpy'` in this environment. No driver or the verification suite can run until dependencies are installed.

## CLEAR INITIAL TASK

**Await explicit user instructions; do not modify canonical artifacts unprompted.**

The next agentic work session must:

1. Confirm canonical state: `git log -1 --format="%H"`, `git status --short experiments/ data/ ledger/ src/ scripts/ tests/`, confirm HEAD == origin/main, confirm no `.verify_snapshot/`.
2. (Environment) Confirm `python3 -c "import numpy, pandas"`; if it fails, run `python3 -m pip install -r requirements.txt` before any driver or suite run.
3. Run `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` to confirm goldens match the pinned baseline (`ledger/golden_baseline.json`).
4. Read `ledger/RESEARCH_LEDGER.md` for surviving validated strategies and open items (research phase closed, E001–E043).
5. Optionally run `SEED=42 bash scripts/check.sh` (or `make check`) to confirm goldens + data coverage + JSON guards are green — only if the user directs it.
6. If this session itself hands off, create its own timestamped durable handoff following the established pattern (`HANDOFF_YYYY-MM-DDTHH-MM-SSZ_INITIAL_TASK.md` at repo root) and repoint `handoff_CURRENT.md`, `handoff_LATEST.md`, `handoff_NEXT_SESSION.md` (and `.handoff.md`) to it.

Do **not** re-run the full verification suite, modify `experiments/`, change baselines, re-pin artifacts, or commit without explicit direction. Do **not** invent new tasks, create additional handoffs unprompted, or re-open closed items (E049/E050 optimizer determinism + exact KKT enumeration; E041/E042 ill-conditioned QP drift — all closed, artifacts reproduce 0 diffs).

## First Steps (verify state)

- `git log -1 --format="%H"` and `git status --short experiments/ data/` — confirm HEAD == origin/main and canonical artifacts unmodified.
- Confirm no `.verify_snapshot/` directory exists (no interrupted run left to recover).
- Confirm `python3 -c "import numpy, pandas"` imports cleanly; install `requirements.txt` if missing.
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

Supersedes previous INITIAL_TASK handoff `HANDOFF_2026-11-29T00-51-50Z_INITIAL_TASK.md` (HEAD `2b868a97`; the tree has since advanced to checkpoint `eadf55de`, still == origin/main). This file is the authoritative initial-task message for the next session.

Handoff written by agent at 2026-11-29T00:54:25Z.