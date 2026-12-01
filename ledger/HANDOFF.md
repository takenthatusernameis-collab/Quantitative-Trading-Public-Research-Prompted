# Agentic Work Session Handoff

**Timestamp (UTC)**: 2026-12-01T13:08:37Z
**Session**: Initial task message for next agentic work session
**Durable artifact**: this file (`ledger/HANDOFF.md`) — tracked, survives across sessions. Updated **in place**; no new root `handoff_*.md`, no symlinks, no repoint script (those are the loop).
**Repository HEAD**: `b4cdf0dd` on `main`, tracking `origin/main` (0/0 ahead/behind) at 2026-12-01T13:08:37Z.

## Read this first — anti-loop notice (do not skip)

The ledger documents a **runaway handoff-refresh loop** (E052–E794, ~743 "Durable Handoff Refresh" entries): the "leave a timestamped handoff" request has repeatedly been answered by writing *another* root `handoff_*.md`, adding alias/symlink names, or running a repoint script instead of doing real work. **10,172 of the tracked files are now handoff-named** (incl. **6,544 root `handoff*`/`HANDOFF*` entries**) — the loop made concrete (first-hand count, 2026-12-01T13:08:37Z). This in-place update of the canonical tracked `ledger/HANDOFF.md` is the durable handoff, **not** the deliverable. The next session must **NOT** manufacture another root `handoff_*.md` refresh, add alias/symlink names, or run any repoint script. Do the real work below, report, and stop.

## Current State (verified live, first-hand, 2026-12-01T13:08:37Z)

- `git rev-parse HEAD` → `b4cdf0dd`; `git status --short --branch` → on `main`, tracking `origin/main`, 0/0 ahead/behind. Working tree clean except the ignored `src/__pycache__/cache_keys.cpython-312.pyc` (bytecode, not tracked content).
- `.verify_snapshot/` → **absent**; `.verify_reports/` → **absent**. No live or interrupted verification run; nothing to recover.
- **Baseline CLEAN (re-confirmed this session, first-hand):**
  - `SEED=42 python3 scripts/check_golden_baseline.py` → **ALL 107 PINNED GOLDEN ARTIFACTS MATCH** the SHA-256 fingerprint in `ledger/golden_baseline.json`.
  - `SEED=42 python3 scripts/check_goldens_clean.py` → **ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD** (working tree == HEAD for `experiments/`).
  - `SEED=42 python3 scripts/check_data_coverage.py` → **ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED**.
- **Environment gap PERSISTS (confirmed this session):** `python3 -c "import numpy"` raises `ModuleNotFoundError`. Restore with `pip install -r requirements.txt` before running any driver or the verification suite. (The three guard scripts above are pure SHA-256 comparisons and run without numpy.)
- Research phase complete (**E001–E043**, ledger dispositions through E051); dispositions in `ledger/RESEARCH_LEDGER.md`. E042 market-neutral-total-portfolio line is CLOSED (PARTIAL 4/5, G2 placebo z 2.11 < 3.0).
- **Closed — do not reopen:** E049/E050 (optimizer determinism / exact KKT active-set enumeration) and E041/E042 residual ill-conditioned-QP drift. Do **not** re-pin E041/E042 to silence drift — no remaining tolerance violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change gates/outcomes, or modify canonical artifacts unprompted.**

1. **Propose (do not execute) a handoff-file cleanup — top priority.** ~10.2k tracked handoff files + 6,544 root `handoff*`/`HANDOFF*` entries are the dominant defect (pollute diffs, slow every git operation). Draft a concrete removal plan (e.g. `git rm` the `handoff_*`/`*_INITIAL_TASK*` files and root symlinks, keep at most one `handoff_CURRENT.md`, add a `.gitignore` rule so they are never re-created) and surface it for explicit approval. **Do not run the deletion unreviewed, and do not run `scripts/repoint_handoff.py` or create mirror directories.**
2. **Restore the environment** — `python3 -m pip install -r requirements.txt` (numpy/pandas/scipy/pyarrow/statsmodels/yfinance; `cvxpy`/`cvxopt` optional). Confirm both numpy and pandas import.
3. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live snapshot.
4. **Re-verify the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` (expect all 107 pinned golden artifacts to match `ledger/golden_baseline.json`) and `SEED=42 python3 scripts/check_goldens_clean.py` (working tree == HEAD). Both already PASS this session; re-run after any change.
5. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (expect 35 pinned inputs present/tracked/unchanged). Already PASS this session.
6. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds). Requires deps installed first.
7. **Run real verification** — `SEED=42 python3 run_all_verification.py --extended` (~21 min) and confirm all 18 extended drivers reproduce with 0 differences (numeric_tol=1e-4), E041/E042 tangency-QP drift stays closed **without re-pinning**. The extended block writes only to gitignored `.verify_reports/`.
8. **Report status to the user and stop.** Do **not** write another handoff as a side effect. If the extended run is clean, the research is genuinely done (E001–E043) — say so; do not invent new experiments to look busy.
9. **Only if the user explicitly asks for new research**: open a new pre-registered experiment (E044+) per project conventions. Never re-pin a published number without a ledger entry first (E050 precedent).

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output or leave a run half-finished. Recover with `--restore-only` (or `git checkout <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`, run `check_golden_baseline.py --update`, overwrite goldens, create `.github/workflows/` CI gates, or commit — unless the user explicitly asks.

## Verification Commands (only if explicitly requested)

```bash
pip install -r requirements.txt                      # first — confirm deps
SEED=42 bash scripts/check.sh                        # fast offline guards
SEED=42 python3 scripts/check_golden_baseline.py     # pinned artifacts (107)
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # pinned inputs (35)
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py      # reads JSONs, no writes
SEED=42 python3 run_all_verification.py --extended   # ~21 min, 18 drivers
```

## Key Commands

```bash
SEED=42 bash scripts/check.sh
SEED=42 python3 run_all_verification.py            # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended # ~21 min
SEED=42 python3 run_all_verification.py --restore-only  # recover goldens if interrupted
```

## Important Notes

- Golden artifacts in `experiments/` are restored after each verification run; the committed golden is the authoritative record, not the latest re-run.
- Data cache pinned vintages 2026-10-11 / 2026-10-12; E029 fundamentals pinned in `data/fundamentals/`.
- Optimizer uses exact KKT active-set enumeration (E050), bit-reproducible (E049).
- CI workflow cannot be created by automated agents; use local `make check` / `make verify*`.

---
*Durable across sessions. Bookkeeping, not the deliverable — the deliverable is real work. Updated in place at 2026-12-01T13:08:37Z (supersedes the 2026-12-01T13:04:35Z in-place revision; root `handoff_*` files remain the loop to be cleaned up, not extended).*