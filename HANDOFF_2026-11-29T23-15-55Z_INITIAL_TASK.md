# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T23:15:55Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `e6f7d69d` (== `origin/main`, 0 ahead/behind)
**Snapshot state:** no `.verify_snapshot/` (no live/interrupted verification run)

## State

Golden baseline: **ALL 107 PINNED ARTIFACTS MATCH** (`scripts/check_golden_baseline.py` → PASS).
Working tree clean except ignored `src/__pycache__/`.

Data coverage: **ALL 35 PINNED DATA INPUTS PRESENT, TRACKED AND UNCHANGED** (`scripts/check_data_coverage.py` → PASS).

Note: `scripts/check.sh` shows some pre-existing test fixture failures (experiments/d.json, b.json, x.json, e2.json, badlist.json, u.json are intentional malformed test fixtures) and 3 test errors from missing `pandas` dependency. These are pre-existing and do not affect the golden baseline or data coverage.

## Initial Task (run in order)

1. Confirm no active run: `.verify_snapshot/` must be absent (it is, as of this handoff).
2. `SEED=42 python3 scripts/check_golden_baseline.py` → expect ALL 107 MATCH.
3. `SEED=42 python3 scripts/check_data_coverage.py` → expect PASS.
4. `SEED=42 bash scripts/check.sh` → expect PASS (goldens clean + baseline pinned + template valid).
5. If any step fails, follow AGENTS.md recovery rules; do NOT re-pin to silence drift.

## Key Constraints (do not violate)

- **Never re-pin to silence drift.** Re-pinning is only for a *deliberate* code change that alters a published number, recorded in `ledger/RESEARCH_LEDGER.md` first (E050 precedent).
- **Never commit verification output.** Restore with `SEED=42 python3 run_all_verification.py --restore-only` if interrupted.
- **Never leave a verification run half-finished.**
- Always `SEED=42`.
- **Commit only on explicit user request.**

## Context

Research phase complete (E001–E043); surviving validated strategies in `ledger/RESEARCH_LEDGER.md`. Canonical artifacts are `experiments/*.json` (107 files, SHA-256 pinned in `ledger/golden_baseline.json`).

*Created at user request: "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff."*