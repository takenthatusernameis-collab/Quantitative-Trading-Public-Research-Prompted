# Agentic Work Session Handoff — Initial Task Message

**Timestamp (UTC):** 2026-12-08T01:10:10Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Session:** Initial task message for next agentic work session

## Project State

- **Research Phase**: Complete (E001–E043 per AGENTS.md; ledger last entry E051). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.
- **Golden Artifacts**: `experiments/*.json` (canonical baseline, pinned by `ledger/golden_baseline.json`).
- **Data Cache**: `data/` (gitignored except pinned 2026-10-11/2026-10-12 vintages; fundamentals pinned per `data/fundamentals_vintages.json`).
- **Verification snapshot/reports**: `.verify_snapshot/` and `.verify_reports/` — confirm absent before work.
- **Working tree at handoff**: no source, experiment, ledger, baseline, or data files changed by this handoff session.

## Quick Commands

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
#   or
make check

# Quick verification (~8 min)
SEED=42 python3 run_all_verification.py
#   or
make verify-quick

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended
#   or
make verify-extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
#   or
make verify-full

# Recover goldens after interrupted run
SEED=42 python3 run_all_verification.py --restore-only
```

## Critical Notes

1. **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores afterwards. Use `--restore-only` if interrupted.
2. **Golden baseline integrity**: `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` guard against accidental baseline replacement. Never re-pin as a side effect of verification.
3. **Data coverage invariant**: All `data.download()` call sites must have committed, SHA-256-pinned cache files (`scripts/check_data_coverage.py`).
4. **Optimizer determinacy**: `src/portfolio_opt.py` validates on constraints, not solver exit status (ledger E049/E050).

## Initial Task for Next Session (CLEAR)

**Default: await explicit user instructions.** Do not invent new experiments, run verification unprompted, change pre-registered gates/outcomes, or modify golden/baseline artifacts without explicit direction.

### Before any substantive work (if requested)

1. `git status --short --branch` — confirm HEAD/remote alignment and note uncommitted files.
2. Confirm `.verify_snapshot/` is absent. If stale/interrupted: `SEED=42 python3 run_all_verification.py --restore-only` (or restore pinned goldens per `AGENTS.md`) **before** other work.
3. Install deps if needed: `pip install -r requirements.txt`.
4. Run `SEED=42 bash scripts/check.sh` (or `make check`) before committing any substantive change.

### If verification / reproduction is explicitly requested

- Always use **`SEED=42`**.
- Scopes (see `AGENTS.md`): `make check` (fast guards), `verify_convention_robustness.py` (read-only), `run_all_verification.py` (quick / `--extended` / `--full`).
- Verification overwrites and restores `experiments/*.json`; **never leave a run half-finished** and **never commit verification output** over goldens. Restore if interrupted: `--restore-only`.
- Do **not** re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` to silence drift. Re-pin only with explicit direction, deliberate update commands, and ledger justification.

## Guardrails

- Always use **SEED=42** for reproducibility/verification runs.
- Never commit driver verification output over canonical goldens (`experiments/*.json`).
- Never re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` without explicit, intentional re-baseline instruction and ledger justification.
- Do not reopen closed E049/E050 or E041/E042 drift items.
- Do not create `.github/workflows/` CI gates as an automated agent (template: `.github/workflow-templates/verification-gate.yml`; maintainer action required via GitHub UI).
- Do not change pre-registered gates, sensitivity grids, falsification expectations, or outcomes without explicit justification and a ledger update.
- Never commit secrets/keys; never log secrets.

## Key References

- `AGENTS.md` — commands, reproducibility, baseline/guard invariants
- `ledger/RESEARCH_LEDGER.md` — dispositions and open items
- `ledger/golden_baseline.json`, `ledger/data_baseline.json` — pinned fingerprints
- `experiments/*.json` — canonical research artifacts
- `scripts/check.sh`, `run_all_verification.py`

## Handoff Provenance

- **Durable artifact (this session):** `handoff_2026-12-08T01-10-10Z_INITIAL_TASK.md` (repo root).
- **Supersedes operationally:** prior `HANDOFF_*` / `handoff_*` artifacts (retained for history).
- This session created this durable handoff only. No code, experiments, ledgers, baselines, or canonical artifacts were modified.
