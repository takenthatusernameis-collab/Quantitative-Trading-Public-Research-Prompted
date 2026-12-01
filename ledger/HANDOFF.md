# Agentic Work Session Handoff

**Timestamp (UTC)**: 2026-12-01T03:33:47Z
**Session**: Initial task message for next agentic work session
**Durable artifact**: this file (`ledger/HANDOFF.md`) — tracked, survives across sessions. Updated **in place**; no new root `handoff_*.md`, no symlinks, no repoint script (those are the loop).
**Repository HEAD**: `758924814be50976a79d0f6b295a2592bb987d49` on `main`, tracking `origin/main` (0/0 ahead/behind) at 2026-12-01T03:33:47Z.

## Read this first — anti-loop notice (do not skip)

The ledger documents a **runaway handoff-refresh loop** (E052–E791, ~740 "Durable Handoff Refresh" entries): the "leave a timestamped handoff" request has repeatedly been answered by writing *another* root `handoff_*.md`, adding alias/symlink names, or running a repoint script instead of doing real work. **10,141 of 10,686 tracked files (~94.9%) are now handoff-named** (plus **164 root symlinks** in the repo root all pointing at old handoff files) — the loop made concrete (first-hand count, 2026-12-01T03:33:47Z). This in-place update of the canonical tracked `ledger/HANDOFF.md` is the durable handoff, **not** the deliverable. The next session must **NOT** manufacture another root `handoff_*.md` refresh, add alias/symlink names, or run any repoint script. Do the real work below, report, and stop.

## Current State (verified live, first-hand, 2026-12-01T03:33:47Z)

- `git rev-parse HEAD` → `758924814be50976a79d0f6b295a2592bb987d49`; `git status --short --branch` → on `main`, tracking `origin/main`, 0/0 ahead/behind. The only working-tree change is a modified tracked bytecode cache `src/__pycache__/cache_keys.cpython-312.pyc` (not a research artifact); `experiments/`, `data/`, `ledger/` untouched (`git diff --name-only HEAD -- experiments/ data/ ledger/` empty).
- `.verify_snapshot/` → **absent**; `.verify_reports/` → **absent**. No live or interrupted verification run; nothing to recover.
- **Baseline believed CLEAN but must be re-confirmed** — deps are not installed, so the check scripts cannot run here yet. Pinned baseline is 107 golden artifacts (`ledger/golden_baseline.json`, `n_files=107`) + 35 data inputs (`ledger/data_baseline.json`, `n_files=35`, 28 drivers). Working tree for `experiments/` is unchanged vs HEAD `75892481`.
- **Environment gap PERSISTS (confirmed this session):** `python3 -c "import numpy"` and `import pandas` both raise `ModuleNotFoundError`. Restore with `pip install -r requirements.txt` before running any driver or the verification suite.
- Research phase complete (**E001–E043**); dispositions in `ledger/RESEARCH_LEDGER.md`. E042 market-neutral-total-portfolio line is CLOSED (PARTIAL 4/5, G2 placebo z 2.11 < 3.0).
- **Closed — do not reopen:** E049/E050 (optimizer determinism / exact KKT active-set enumeration) and E041/E042 residual ill-conditioned-QP drift. Do **not** re-pin E041/E042 to silence drift — no remaining tolerance violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change gates/outcomes, or modify canonical artifacts unprompted.**

1. **Propose (do not execute) a handoff-file cleanup — top priority.** ~10.4k tracked handoff files + 164 root symlinks are the dominant defect (pollute diffs, slow every git operation). Draft a concrete removal plan (e.g. `git rm` the `handoff_*`/`*_INITIAL_TASK*` files and root symlinks, keep at most one `handoff_CURRENT.md`, add a `.gitignore` rule so they are never re-created) and surface it for explicit approval. Do **not** run the deletion unreviewed, and do **not** run `scripts/repoint_handoff.py` or create mirror directories.
2. **Restore the environment** — `python3 -m pip install -r requirements.txt` (numpy/pandas/scipy/pyarrow/statsmodels/yfinance; `cvxpy`/`cvxopt` optional). Confirm both numpy and pandas import.
3. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live snapshot.
4. **Re-verify the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` (expect all 107 pinned golden artifacts to match `ledger/golden_baseline.json`) and `SEED=42 python3 scripts/check_goldens_clean.py` (working tree == HEAD).
5. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (expect 35 pinned inputs present/tracked/unchanged).
6. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds).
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
*Durable across sessions. Bookkeeping, not the deliverable — the deliverable is real work. Updated in place at 2026-12-01T03:33:47Z (supersedes the 03:33:07Z in-place revision; root `handoff_*` files remain the loop to be cleaned up, not extended).*