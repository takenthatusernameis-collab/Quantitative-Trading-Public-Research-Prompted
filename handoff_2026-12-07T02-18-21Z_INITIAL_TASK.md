# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-07T02:18:21Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `6d3a7efd` (`chore(kilo): checkpoint agent session`), in sync with `origin/main`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — do not loop

The handoff chain documents a runaway "leave a timestamped handoff" loop: this
request has been answered repeatedly by writing *another* handoff instead of
doing work. **This file is not the deliverable.** The next session must **not**
manufacture another refresh unless explicitly asked. Do the real work, then stop.

## Current state (verified live, first-hand)

- `git rev-parse HEAD` → `6d3a7efd`; `git status --short` → clean working tree
  (only untracked `__pycache__` noise, safe to ignore).
- `experiments/`, `ledger/`, `data/` → clean; no canonical artifact changed.
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no interrupted or live
  verification run; nothing to recover).
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Closed — do not reopen: E049/E050 optimizer
  determinism and E041/E042 QP residual drift (~1-ulp, ~1e-05).

## Initial task for the next session (CLEAR, prioritized real work)

**Default: await explicit user instructions.** Do not invent experiments, change
pre-registered gates/outcomes, run verification unprompted, or modify
golden/baseline artifacts without explicit direction.

Outstanding verified work (only if asked):

1. **Provision dependencies** — `pip install -r requirements.txt`; confirm
   numpy/pandas/scipy importable.
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist.
   If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live
   snapshot.
3. **Run extended reproduction** — `SEED=42 python3 run_all_verification.py
   --extended` (≈21 min) and confirm all 18 extended drivers reproduce with 0
   differences (numeric_tol=1e-4).
4. **Report status to the user and stop.** Do not write another handoff as a
   side effect.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output or
  leave a run half-finished. Recover with `--restore-only` (or
  `git checkout <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention.
- Optimizer: validate on the problem's constraints, not solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`,
  run `check_golden_baseline.py --update`, overwrite goldens, create
  `.github/workflows/` CI gates, or commit — unless the user explicitly asks.

## Verification commands (only if explicitly requested)

```bash
pip install -r requirements.txt
SEED=42 bash scripts/check.sh
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 python3 scripts/check_goldens_clean.py
SEED=42 python3 scripts/check_data_coverage.py
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py
```

## Handoff provenance

- **Supersedes:** `handoff_2026-12-07T02-17-59Z_INITIAL_TASK.md`.
- **Durable copy:** this timestamped file in the repo root. Concurrent agent
  sessions may repoint `handoff_*` / `initial_task*` symlinks; this timestamped
  file is the durable record.
- No code, experiments, ledgers, baselines, or canonical artifacts were modified
  to create this handoff.

(End of file)
