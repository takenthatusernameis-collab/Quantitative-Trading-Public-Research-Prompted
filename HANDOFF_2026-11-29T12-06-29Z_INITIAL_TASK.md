# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-29T12:06:29Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `6d08c29e6fb707ff3cbd4ef1c1ab762d46ef47c5` (== `origin/main`)
**Working Tree:** clean for `experiments/`, `data/`, `ledger/`. No `.verify_snapshot/` (no live/interrupted verification run).

## TL;DR — the one real task

HEAD carries a **contaminated golden baseline**: **5 of 107** pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json`. The difference is **purely
floating-point drift** — JSON shape and all top-level keys are identical between HEAD and
the recovery commit (verified: 50 numeric leaf diffs, **0 structural / 0 gate / 0 string**
changes). **Recover the 5 files from commit `c5038332`; do NOT re-pin.**

The 5 drifted files (pinned sha256 == the `c5038332` blob, verified):
- `experiments/cointegration_large_liquid.json`  (pinned `a411825…`, 1 numeric diff)
- `experiments/dollar_neutral_lowbeta_large_liquid.json`  (pinned `c657c3a…`, 1 numeric diff)
- `experiments/e037_portfolio.json`  (pinned `dcaeb79…`, 28 numeric diffs)
- `experiments/e042_lead_config_confirmatory.json`  (pinned `fa06eeb…`, 19 numeric diffs)
- `experiments/pairs_large_liquid.json`  (pinned `5ab3999…`, 1 numeric diff)

## Evidence gathered this session (all read-only)

- `SEED=42 python3 scripts/check_golden_baseline.py` → **FAIL** on exactly the 5 files above.
- `git merge-base --is-ancestor c5038332 HEAD` → **ancestor**.
- `git show c5038332:experiments/<file> | sha256sum` → matches the pinned sha256 for all 5.
- Structural diff HEAD vs `c5038332` → numeric-only, no structural/gate changes.

## Initial Task (run in order)

1. Confirm no active run: `.verify_snapshot/` must be absent (it is, as of this handoff).
2. Provision deps: `python3 -m pip install -r requirements.txt`.
3. Reproduce the failure: `SEED=42 python3 scripts/check_golden_baseline.py` → expect FAIL on the 5 files above.
4. Recover the pinned blobs: `git checkout c5038332 -- experiments/` (only those 5 files differ; `c5038332` is an ancestor of HEAD and its blobs match the pinned sha256 exactly).
5. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` → expect ALL 107 MATCH.
6. Show the diff for the 5 files and **commit the recovery only if the user explicitly asks.**
7. `SEED=42 python3 scripts/check_data_coverage.py` → expect PASS.
8. `SEED=42 bash scripts/check.sh` → expect PASS (goldens clean + baseline pinned + template valid).

## Key Constraints (do not violate)

- **Never re-pin to silence drift.** Re-pinning is only for a *deliberate* code change that alters a published number, and that change must be recorded in `ledger/RESEARCH_LEDGER.md` first (E050 precedent).
- **Never commit verification output.** If a run is interrupted, restore with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout <pinned-commit> -- experiments/`; plain `git checkout -- experiments/` restores whatever HEAD holds, which is the contaminated state here — use `c5038332`).
- **Never leave a verification run half-finished.**
- Always `SEED=42`.
- **Commit only on explicit user request.**
- Do not invent new tasks, create extra handoffs unprompted, or re-open closed items (E049/E050 optimizer determinism + exact KKT enumeration; E041/E042 ill-conditioned QP drift — all closed; artifacts reproduce 0 diffs).

## Context

Research phase complete (E001–E043); surviving validated strategies are in
`ledger/RESEARCH_LEDGER.md`. Canonical artifacts are `experiments/*.json` (107 files,
SHA-256 pinned in `ledger/golden_baseline.json`). This contamination is the same class
of incident recorded in AGENTS.md (commits `d6042b0`/`9f20def`, `1623923`, `701ed78`),
where a checkpoint commit captured verification output and silently replaced the baseline.

## Handoff provenance

Supersedes the previous INITIAL_TASK handoff `HANDOFF_2026-11-29T11-10-37Z_INITIAL_TASK.md`
(which first surfaced this contamination). This file is the authoritative initial-task
message for the next session and was verified against live repo state at the timestamp above.

*Created at user request: "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff."*