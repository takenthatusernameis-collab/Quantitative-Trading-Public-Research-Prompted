# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T00:16:56Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `71d367a131870fdbdb2c1039ba01ea742779af42` (`chore(kilo): checkpoint agent session`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (verified live at creation time)

- `git status --short` → only tracked `__pycache__/*.pyc` bytecode noise is modified; `experiments/`, `data/`, `ledger/` are clean and unmodified vs HEAD.
- No `.verify_snapshot/` directory present (no interrupted or live verification run; nothing to recover).
- Research phase complete (**E001–E043**); dispositions in `ledger/RESEARCH_LEDGER.md`. Closed — **do not reopen**: E049/E050 optimizer determinism, E041/E042 ill-conditioned-QP drift (all closed, artifacts reproduce with 0 diffs).

## Initial Task for Next Session (CLEAR)

**Default: await explicit user instructions.** Do **not** invent experiments, change gates/outcomes, or modify canonical artifacts unprompted. Do **not** write another handoff as a side effect of this one.

Outstanding verified work (small and concrete), only if directed:

1. **Provision dependencies** — `pip install -r requirements.txt` (confirm numpy/pandas/scipy importable).
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live snapshot.
3. **Run `SEED=42 bash scripts/check.sh`** (fast convention-robustness + template validation) to confirm goldens + data coverage + JSON guards are green.
4. **Optionally run `SEED=42 python3 run_all_verification.py --extended`** (~21 min) to re-execute the 18 extended drivers against committed goldens (numeric_tol=1e-4), then report status to the user.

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

- **Durable copy:** this timestamped file in the repo root (`handoff_YYYY-MM-DDTHH-MM-SSZ_INITIAL_TASK.md`).
- This session deliberately did **not** touch the ledger, modify any canonical artifact, or commit.
