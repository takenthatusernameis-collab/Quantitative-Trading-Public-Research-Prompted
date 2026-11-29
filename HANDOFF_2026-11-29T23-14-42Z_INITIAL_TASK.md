# INITIAL TASK — Handoff for Next Agentic Work Session

**Timestamp (UTC): 2026-11-29T23:14:42Z**
**Repository:** Quantitative-Trading-Public-Research-Prompted
**Branch/HEAD:** main — 252271dcb64fc8a642feca1bd2c1d50f6509eede
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Working Tree:** clean except `scripts/__pycache__/` and `src/`/`tests/__pycache__/` bytecode (`.pyc`, gitignored). No `.verify_snapshot/`. `experiments/`, `data/`, `ledger/` match HEAD.

## Session Summary

- Responded to user request: *"Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"*.
- Verified live state before writing: HEAD == origin/main == `252271dcb64fc8a642feca1bd2c1d50f6509eede`; canonical artifacts unmodified; no interrupted verification run pending (no `.verify_snapshot/`); `ledger/golden_baseline.json` pins **107** goldens.
- **Env gap (re-confirmed):** `numpy`/`pandas` are NOT importable in this environment — run `pip install -r requirements.txt` before executing any driver or check that imports them.

## CLEAR INITIAL TASK

**Await explicit user instructions; do not modify canonical artifacts unprompted.**

The next agentic work session must:

1. Confirm canonical state: `git log -1 --format="%H"` (expect `252271dc…`), `git status --short experiments/ data/ ledger/` (expect empty), confirm HEAD == origin/main, confirm no `.verify_snapshot/`.
2. `pip install -r requirements.txt` (numpy/pandas currently missing).
3. Run `SEED=42 python3 scripts/check_golden_baseline.py` (expect 107 pinned goldens match `ledger/golden_baseline.json`) and `SEED=42 python3 scripts/check_data_coverage.py` (expect pinned inputs present/tracked/unchanged).
4. Read `ledger/RESEARCH_LEDGER.md` for surviving validated strategies and open items (research phase closed, E001–E043; see also `ledger/PRIORITIZATION.md` for the v1.2.x procedure).
5. Optionally run `SEED=42 bash scripts/check.sh` (or `make check`) to confirm goldens + data coverage + JSON guards are green — only if the user directs it.
6. If this session itself hands off, create its own timestamped durable handoff following the established pattern (`HANDOFF_YYYY-MM-DDTHH-MM-SSZ_INITIAL_TASK.md` at repo root) and update `ledger/HANDOFF.md`.

Do **not** re-run the full verification suite, modify `experiments/`, re-pin baselines, or commit verification output without explicit direction. Do **not** invent new tasks, create additional handoffs unprompted, or re-open closed items (E049/E050 optimizer determinism + exact KKT enumeration; E041/E042 ill-conditioned QP drift — all closed, artifacts reproduce 0 diffs).

## First Steps (verify state)

- `git log -1 --format="%H"` and `git status --short experiments/ data/` — confirm HEAD == origin/main and canonical artifacts unmodified.
- Confirm no `.verify_snapshot/` directory exists (no interrupted run left to recover).
- `pip install -r requirements.txt` (env gap), then `SEED=42 python3 scripts/check_golden_baseline.py` and `SEED=42 python3 scripts/check_data_coverage.py`.
- Read `ledger/RESEARCH_LEDGER.md` for the surviving validated strategies and open items.

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — verification backs them up and restores them; never commit verification output or leave a run half-finished. Recover with `SEED=42 python3 run_all_verification.py --restore-only`.
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json` (107 files); data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json`.
- Optimizer: validate on problem constraints, not solver exit status (see `tests/test_portfolio_opt.py`, ledger E049/E050; exact KKT active-set enumeration).
- Always use `SEED=42`. Close-to-close is the v1.2.3 primary convention; overnight decomposition reported alongside.

## Key Commands

```bash
pip install -r requirements.txt
SEED=42 bash scripts/check.sh
SEED=42 python3 run_all_verification.py            # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended # ~21 min
SEED=42 python3 run_all_verification.py --restore-only  # recover goldens if interrupted
```

---
*Durable across sessions. Bookkeeping, not the deliverable — the deliverable is real work.*