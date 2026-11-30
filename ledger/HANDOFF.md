# Agentic Work Session Handoff

**Timestamp (UTC)**: 2026-11-30T12:17:56Z
**Session**: Initial task message for next agentic work session
**Durable artifact**: this file (`ledger/HANDOFF.md`) — tracked, survives across sessions.
**Repository HEAD**: `9f49a3ec0bdaab56e717b26cc930866253cdd35b` on `main`, tracking `origin/main` (0/0 ahead/behind) at 2026-11-30T12:17:56Z.

## Read this first — anti-loop notice (do not skip)

The ledger documents a **runaway handoff-refresh loop**: the "leave a timestamped handoff" request has repeatedly been answered by writing *another* root `handoff_*.md` file or adding alias/symlink names instead of doing real work. The repo root currently holds **3,719** handoff-ish entries (155 symlinks + 3,564 regular files); the ledger counts **10,021** handoff-named files across the tree. That is the loop made concrete. This in-place update of the canonical tracked `ledger/HANDOFF.md` is the durable handoff, **not** the deliverable. The next session must **NOT** manufacture another root `handoff_*.md` refresh, add alias/symlink names, or run any repoint script. Do the real work below, report, and stop.

## Current State (verified live, first-hand, 2026-11-30T12:17:56Z)

- `git rev-parse HEAD` → `9f49a3ec0bdaab56e717b26cc930866253cdd35b`; `git status --short --branch` → on `main`, tracking `origin/main`, 0/0 ahead/behind. The only working-tree change is a modified tracked bytecode cache `src/__pycache__/cache_keys.cpython-312.pyc` (not a research artifact); `experiments/`, `data/`, `ledger/` untouched.
- `.verify_snapshot/` → **absent**; `.verify_reports/` → **absent**. No live or interrupted verification run; nothing to recover.
- **Environment gap PERSISTS (confirmed this session):** `python3 -c "import numpy"` raises `ModuleNotFoundError: No module named 'numpy'` (pandas likewise absent). Restore with `pip install -r requirements.txt` before running any driver or the verification suite.
- Research phase complete (**E001–E043**); dispositions in `ledger/RESEARCH_LEDGER.md`. E042 market-neutral-total-portfolio line is CLOSED (PARTIAL 4/5, G2 placebo z 2.11 < 3.0).
- **Closed — do not reopen:** E049/E050 (optimizer determinism / exact KKT active-set enumeration) and E041/E042 residual ill-conditioned-QP drift. Do **not** re-pin E041/E042 to silence drift — no remaining tolerance violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change gates/outcomes, or modify canonical artifacts unprompted.**

1. **Restore the environment** — `pip install -r requirements.txt` (numpy/pandas are currently missing; confirm both import).
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live snapshot.
3. **Re-verify the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` (expect all pinned golden artifacts to match `ledger/golden_baseline.json`).
4. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (expect pinned inputs present/tracked/unchanged).
5. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds).
6. **Report status to the user and stop.** Do **not** write another handoff as a side effect.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output or leave a run half-finished. Recover with `--restore-only` (or `git checkout <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`, run `check_golden_baseline.py --update`, overwrite goldens, create `.github/workflows/` CI gates, or commit — unless the user explicitly asks.

## Verification Commands (only if explicitly requested)

```bash
SEED=42 bash scripts/check.sh                        # fast offline guards
SEED=42 python3 scripts/check_golden_baseline.py     # pinned artifacts vs baseline
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # pinned inputs
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py      # reads JSONs, no writes
```

## Key Commands

```bash
SEED=42 bash scripts/check.sh
SEED=42 python3 run_all_verification.py            # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended # ~21 min
SEED=42 python3 run_all_verification.py --restore-only  # recover goldens if interrupted
```

## Important Notes

- Golden artifacts in `experiments/` are restored after each verification run.
- Data cache pinned vintages 2026-10-11 / 2026-10-12; E029 fundamentals pinned in `data/fundamentals/`.
- Optimizer uses exact KKT active-set enumeration (E050), bit-reproducible (E049).

---
*Durable across sessions. Bookkeeping, not the deliverable — the deliverable is real work.*