# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-05T22:44:58Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main...origin/main` (in sync); HEAD `c3a274bf chore(kilo): checkpoint agent session`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first

This is the durable initial-task handoff. The previous session left a clean tree with no interrupted verification run (`.verify_snapshot/` absent). Research phase is complete (**E001–E043**); dispositions live in `ledger/RESEARCH_LEDGER.md`.

## Initial task for the next session (CLEAR, prioritized)

**Default: await explicit user instructions.** Do not invent experiments, change pre-registered gates/outcomes, run verification unprompted, or modify golden/baseline/canonical artifacts without explicit direction.

Outstanding concrete work, only if asked:

1. **Provision dependencies** — `pip install -r requirements.txt`; confirm numpy/pandas/scipy importable.
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live snapshot.
3. **Run `make check`** (fast offline guards: convention robustness + template validation).
4. **Optionally run `make verify-quick`** (~8 min, 8 drivers) if the user wants fuller confirmation.
5. **Report status to the user and stop.** Do not write another handoff as a side effect.

## Guardrails (AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output or leave a run half-finished. Recover with `--restore-only` (or `git checkout <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- Optimizer: validate on the problem's constraints, not solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`, run `check_golden_baseline.py --update`, overwrite goldens, create `.github/workflows/` CI gates, or commit — unless the user explicitly asks.

## Verification commands (only if explicitly requested)

```bash
pip install -r requirements.txt                      # first — confirm deps
SEED=42 bash scripts/check.sh                        # fast offline guards
SEED=42 python3 scripts/check_golden_baseline.py     # pinned artifacts
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # pinned inputs
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py      # reads JSONs, no writes
```

## Handoff provenance

- **Durable copy:** this timestamped file in the repo root. Concurrent sessions may repoint `.handoff.md`; this timestamped file is the durable record.
- This session created this durable handoff only. No code, experiments, ledgers, baselines, or canonical artifacts were modified.
