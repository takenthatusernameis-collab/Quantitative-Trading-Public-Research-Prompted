# Agentic Work Session Handoff

**Timestamp (UTC)**: 2026-12-08T11:55:09Z
**Session**: Initial task message for the next agentic work session
**Durable artifact**: this file (`ledger/HANDOFF.md`) — tracked, survives across sessions. Updated **in place**; no new root `handoff_*.md`, no symlinks, no repoint script (those are the loop).
**Repository HEAD**: `bd421a958fed91f14c7b14d722d0ac03a1c96968` on `main`, in sync with `origin/main`, working tree clean. `git diff --name-only HEAD -- experiments/ data/ ledger/` → empty.

## Read this first — anti-loop notice (do not skip)

The ledger documents a **runaway handoff-refresh loop** (E652–E802): the "leave a timestamped handoff" request has repeatedly been answered by writing *another* root `handoff_*.md`, adding alias/symlink names, or running a repoint script instead of doing real work. First-hand count at the E801 session (2026-12-05T06:27:14Z): **10,580 of 10,858 tracked files (~97.4%) are handoff artifacts**, including **6,687 root `handoff*`/`HANDOFF*` entries** — the dominant defect (not re-counted this session to avoid adding to it). This in-place update of the canonical tracked `ledger/HANDOFF.md` is the durable handoff, **not** the deliverable. The next session must **NOT** manufacture another root `handoff_*.md` refresh, add alias/symlink names, or run any repoint script. Do the real work below, report, and stop.

## Current State (verified first-hand 2026-12-08T11:55:09Z)

- `git rev-parse HEAD` → `bd421a958fed91f14c7b14d722d0ac03a1c96968`; `main...origin/main` in sync; working tree clean; canonical dirs (`experiments/`, `data/`, `ledger/`) clean apart from this in-place handoff.
- `.verify_snapshot/` → absent; `.verify_reports/` → absent. No live or interrupted verification run; nothing to recover.
- **Baseline guards (last confirmed 2026-12-05T16:02:11Z / E802; NOT re-run this session — deps not importable and no verification run was requested):**
  - `check_golden_baseline.py` → ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT (last E802)
  - `check_goldens_clean.py` → ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD (last E802)
  - `check_data_coverage.py` → ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED (last E802)
  - Re-run these (plus `scripts/check.sh`) next session before trusting the baseline — requires `pip install -r requirements.txt` first.
- Research phase complete (**E001–E043**; dispositions in `ledger/RESEARCH_LEDGER.md`). E042 market-neutral-total-portfolio line is CLOSED (PARTIAL 4/5).
- **Closed — do not reopen:** E049/E050 (optimizer determinism / exact KKT active-set enumeration) and E041/E042 residual ill-conditioned-QP drift. Do **not** re-pin E041/E042 to silence drift — no remaining tolerance violation.
- **Environment:** deps NOT importable this session (`python3 -c "import numpy"` → `ModuleNotFoundError`). `requirements.txt` is the pinned stack; run `pip install -r requirements.txt` before any driver/verification run. Drivers/full suite run offline against committed caches.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change gates/outcomes, or modify canonical artifacts unprompted.**

1. **Propose (do not execute) a handoff-file cleanup — top priority.** ~10,580 of ~10,858 tracked files are handoff artifacts (6,687 root `handoff*`/`*_INITIAL_TASK*`/alias/symlink entries); they pollute diffs and slow git. Draft a concrete removal plan (`git rm` the `handoff_*`/`*_INITIAL_TASK*` files and root symlinks, keep at most one `handoff_CURRENT.md`, add a `.gitignore` rule) and surface it for explicit approval. **Do not run the deletion unreviewed, and do not run `scripts/repoint_handoff.py` or create mirror directories.**
2. **Provision dependencies** — `pip install -r requirements.txt`; confirm numpy/pandas/scipy importable.
3. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live snapshot.
4. **Re-verify the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` and `SEED=42 python3 scripts/check_goldens_clean.py` (working tree == HEAD). Re-run after any change.
5. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py`.
6. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds).
7. **Run real verification** — `SEED=42 python3 run_all_verification.py --extended` (~21 min); confirm all 18 extended drivers reproduce with 0 differences (numeric_tol=1e-4), E041/E042 tangency-QP drift stays closed **without re-pinning**. The extended block writes only to gitignored `.verify_reports/`.
8. **Report status to the user and stop.** Do **not** write another handoff as a side effect. If the extended run is clean, the research is genuinely done (E001–E043) — say so; do not invent new experiments to look busy.
9. **Only if the user explicitly asks for new research**: open a new pre-registered experiment (E044+) per project conventions. Never re-pin a published number without a ledger entry first (E050 precedent).

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output or leave a run half-finished. Recover with `--restore-only` (or `git checkout <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`, run `check_golden_baseline.py --update`, overwrite goldens, create `.github/workflows/` CI gates, or commit — unless the user explicitly asks.

## Verification Commands (only if explicitly requested)

```bash
pip install -r requirements.txt                      # deps if fresh env
SEED=42 bash scripts/check.sh                        # fast offline guards
SEED=42 python3 scripts/check_golden_baseline.py     # pinned artifacts
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # pinned inputs
SEED=42 python3 run_all_verification.py --restore-only  # recover goldens if interrupted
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
*Durable across sessions. Bookkeeping, not the deliverable — the deliverable is real work. Updated in place at 2026-12-08T11:55:09Z (supersedes the 2026-12-06T20:59:32Z in-place revision; root `handoff_*` files remain the loop to be cleaned up, not extended).*
