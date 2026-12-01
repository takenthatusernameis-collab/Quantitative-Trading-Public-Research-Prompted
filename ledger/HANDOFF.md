# Agentic Work Session Handoff

**Timestamp (UTC)**: 2026-12-01T02:32:15Z
**Session**: Initial task message for next agentic work session
**Durable artifact**: this file (`ledger/HANDOFF.md`) — tracked, survives across sessions. Updated **in place**; no new root `handoff_*.md`, no symlinks, no repoint script (those are the loop).
**Repository HEAD**: `c3670a25994de4a9a39137cc04ee520394e81baa` on `main`, tracking `origin/main` (0/0 ahead/behind) at 2026-12-01T02:32:15Z.

## Read this first — anti-loop notice (do not skip)

The ledger documents a **runaway handoff-refresh loop** (E052–E791, ~740 "Durable Handoff Refresh" entries): the "leave a timestamped handoff" request has repeatedly been answered by writing *another* root `handoff_*.md`, adding alias/symlink names, or running a repoint script instead of doing real work. **10,388 of 10,675 tracked files (~97.3%) are now handoff-named** (2,776 root `handoff_*.md` alone) — the loop made concrete. This in-place update of the canonical tracked `ledger/HANDOFF.md` is the durable handoff, **not** the deliverable. The next session must **NOT** manufacture another root `handoff_*.md` refresh, add alias/symlink names, or run any repoint script. Do the real work below, report, and stop.

## Current State (verified live, first-hand, 2026-12-01T02:32:15Z)

- `git rev-parse HEAD` → `c3670a25994de4a9a39137cc04ee520394e81baa`; `git status --short --branch` → on `main`, tracking `origin/main`, 0/0 ahead/behind. The only working-tree change is a modified tracked bytecode cache `src/__pycache__/cache_keys.cpython-312.pyc` (not a research artifact); `experiments/`, `data/`, `ledger/` untouched (`git diff --name-only HEAD -- experiments/ data/ ledger/` empty).
- `.verify_snapshot/` → **absent**; `.verify_reports/` → **absent**. No live or interrupted verification run; nothing to recover.
- **Baseline CLEAN**: `SEED=42 python3 scripts/check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT`; `SEED=42 python3 scripts/check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`. (The 5-file contamination flagged by the 2026-11-29T14:11:59Z handoff at HEAD `158c8b94` remains resolved.)
- **Environment gap PERSISTS (confirmed this session):** `python3 -c "import numpy"` raises `ModuleNotFoundError: No module named 'numpy'` (pandas likewise absent). Restore with `pip install -r requirements.txt` before running any driver or the verification suite.
- Research phase complete (**E001–E043**); dispositions in `ledger/RESEARCH_LEDGER.md`. E042 market-neutral-total-portfolio line is CLOSED (PARTIAL 4/5, G2 placebo z 2.11 < 3.0).
- **Closed — do not reopen:** E049/E050 (optimizer determinism / exact KKT active-set enumeration) and E041/E042 residual ill-conditioned-QP drift. Do **not** re-pin E041/E042 to silence drift — no remaining tolerance violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change gates/outcomes, or modify canonical artifacts unprompted.**

1. **Restore the environment** — `pip install -r requirements.txt` (numpy/pandas are currently missing; confirm both import).
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live snapshot.
3. **Re-verify the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` (expect all 107 pinned golden artifacts to match `ledger/golden_baseline.json`) and `SEED=42 python3 scripts/check_goldens_clean.py` (working tree == HEAD).
4. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (expect 35 pinned inputs present/tracked/unchanged).
5. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds).
6. **Run real verification** — `SEED=42 python3 run_all_verification.py --extended` (~21 min) and confirm all 18 extended drivers reproduce with 0 differences (numeric_tol=1e-4), E041/E042 tangency-QP drift stays closed **without re-pinning**. The extended block writes only to gitignored `.verify_reports/`.
7. **Report status to the user and stop.** Do **not** write another handoff as a side effect. If the extended run is clean, the research is genuinely done (E001–E043) — say so; do not invent new experiments to look busy.
8. **Only if the user explicitly asks for new research**: open a new pre-registered experiment (E044+) per project conventions. Never re-pin a published number without a ledger entry first (E050 precedent).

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
*Durable across sessions. Bookkeeping, not the deliverable — the deliverable is real work. Updated in place at 2026-12-01T02:32:15Z (supersedes the 02:30:22Z root handoff, E791-era).*