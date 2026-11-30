# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T00:18:06Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `83a7c61cc0f2630a26bd67bbb84ac8b7a30e899c` (`chore(kilo): checkpoint agent session`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (verified live at creation, 2026-11-30T00:18:06Z)

- `git status --short --branch`: clean except tracked `__pycache__/*.pyc` bytecode noise (not research artifacts). `experiments/`, `data/`, `ledger/` unmodified vs HEAD.
- `.verify_snapshot/`: **absent** — no interrupted or live verification run, nothing to recover.
- **Environment gap (real, blocking verification):** `numpy`/`pandas` are **not importable** here (`ModuleNotFoundError: No module named 'numpy'`). JSON-only guards may still run, but drivers, `run_all_verification.py`, and `scripts/check.sh` steps that import numpy/pandas will fail until deps are installed.
- Research phase complete (**E001–E043**); surviving validated strategies and dispositions in `ledger/RESEARCH_LEDGER.md`.
- Closed — **do not reopen**: E049/E050 optimizer determinism; E041/E042 ill-conditioned-QP drift (all closed, artifacts reproduce with 0 diffs). Do **not** re-pin E041/E042 to silence drift (no remaining tolerance violation).

## Initial Task for Next Session (CLEAR)

**Default action: wait for explicit user instructions.** Do not invent experiments, run the full verification suite unprompted, change promotion gates/outcomes, or modify golden/baseline artifacts without direction. Do not write another handoff as a side effect of this one.

**Real work (fix real state, then stop) — only if directed:**

1. **Provision dependencies** — `pip install -r requirements.txt` (numpy/pandas currently missing; this is the one real blocker). Confirm numpy/pandas/scipy importable.
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live snapshot.
3. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds) — only after deps are installed.
4. **Optionally** re-verify baseline: `SEED=42 python3 scripts/check_golden_baseline.py` (expect all pinned goldens match `ledger/golden_baseline.json`) and `SEED=42 python3 scripts/check_data_coverage.py` (expect all pinned inputs present/tracked/unchanged).
5. **Report status to the user and await direction.**

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output or leave a run half-finished. Recover with `--restore-only` (or `git checkout <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`, run `check_golden_baseline.py --update`, overwrite goldens, create `.github/workflows/` CI gates, or commit — unless the user explicitly asks.

## Verification Commands (only if explicitly requested)

```bash
pip install -r requirements.txt
SEED=42 bash scripts/check.sh
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 python3 scripts/check_goldens_clean.py
SEED=42 python3 scripts/check_data_coverage.py
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 run_all_verification.py --extended
SEED=42 python3 verify_convention_robustness.py
```

## Handoff Provenance

- **Supersedes (most recent prior handoff seen at creation):** `handoff_2026-11-30T00-16-56Z_INITIAL_TASK.md`.
- **Durable copy:** this timestamped file in the repo root (`handoff_YYYY-MM-DDTHH-MM-SSZ_INITIAL_TASK.md`).
- Multiple concurrent agent sessions write handoffs; `handoff_CURRENT.md` / `handoff_LATEST.md` pointers may be repointed by those sessions. This timestamped file is the durable record.
- This session deliberately did **not** touch the ledger, modify any canonical artifact, or commit.

(End of file)