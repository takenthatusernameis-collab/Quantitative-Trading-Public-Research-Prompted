# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-01T00:32:16Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `9e8c30a6` (== `origin/main`, `0 0` ahead/behind)
**Working tree:** clean for `experiments/`, `data/`, `ledger/` (only ignored `src/__pycache__/cache_keys.cpython-312.pyc` bytecode shows as modified). `.verify_snapshot/` and `.verify_reports/` absent (no live/interrupted verification run).

> Re-verified live this session at `2026-12-01T00:32:16Z` against HEAD `9e8c30a6`. `SEED=42 python3 scripts/check_golden_baseline.py` → "ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT". The 5-file baseline contamination flagged by the prior handoff (`HANDOFF_2026-11-29T14-11-59Z_INITIAL_TASK.md`) is resolved: HEAD now carries the clean canonical baseline (recovery commit `c5038332` is an ancestor of HEAD). `git status --short` shows only the ignored `__pycache__` artifact.

## TL;DR

**Baseline is clean.** All 107 pinned golden artifacts under `experiments/` match `ledger/golden_baseline.json`. No pending recovery, no drifted files, no active verification snapshot. Research phase remains complete (E001–E043); surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Environment note

Dependencies may not be installed in this environment (`import numpy` can fail with `ModuleNotFoundError`). Run `python3 -m pip install -r requirements.txt` before executing any driver, `scripts/check.sh`, or the verification suite. Data coverage does not need numpy.

## Initial Task (run in order, then stop)

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist (it does not, as of this handoff). If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. **Confirm baseline clean** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".
3. **Confirm working tree clean vs HEAD** — `SEED=42 python3 scripts/check_goldens_clean.py`.
4. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (35 inputs).
5. **Provision deps if needed** — `python3 -m pip install -r requirements.txt`.
6. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds; needs deps).
7. **If deps present and baseline clean, run real verification** — `SEED=42 python3 run_all_verification.py --extended` (~21 min). Confirm E041/E042 tangency-QP drift stays closed (0 differences) **without re-pinning**.

## Real-work task list

1. **Run real verification** — after deps are installed, `SEED=42 python3 run_all_verification.py --extended`. Confirm 0 drift for all 18 extended drivers.
2. **If the extended run is clean, the research is genuinely done** (E001–E043). Say so and stop; do not invent new experiments to look busy.
3. **Propose (do not execute) a handoff-file cleanup.** Thousands of root handoff files dominate the tree (~94% of tracked files) and are actively harmful. Draft a removal plan and surface it for approval. Do **not** run the deletion unreviewed, and do **not** run `scripts/repoint_handoff.py` or create mirror directories.
4. **Only if the user explicitly asks for new research**: open a new pre-registered experiment (E044+) per project conventions. Never re-pin a published number without a ledger entry first (E050 precedent).

## Key Constraints (from AGENTS.md — do not violate)

- `experiments/*.json` are committed goldens — the committed golden is the authoritative record, not the latest re-run. **Never re-pin to silence drift; never commit verification output; never leave a run half-finished.**
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json` (107 artifacts); data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json` (35 inputs).
- Optimizer: validate on the problem's constraints, not the solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- CI workflow cannot be created by automated agents; use local `make check` / `make verify*`.
- Closed items — do not re-open: E049/E050 optimizer determinism + exact KKT enumeration; E041/E042 ill-conditioned QP drift. All closed; artifacts reproduce 0 diffs.

## Quick Start Commands

```bash
SEED=42 python3 scripts/check_golden_baseline.py             # MUST pass (107 match)
SEED=42 python3 scripts/check_goldens_clean.py               # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py               # PASS (35 inputs)
python3 -m pip install -r requirements.txt                  # deps if missing
SEED=42 bash scripts/check.sh                                # fast offline sanity check
SEED=42 python3 run_all_verification.py --extended           # ~21 min full check
```

## Key Artifacts

- Golden files: `experiments/*.json` (107 pinned)
- Ledger: `ledger/RESEARCH_LEDGER.md`
- Pinned baselines: `ledger/golden_baseline.json` (107), `ledger/data_baseline.json` (35)

## Handoff Context

Created at the user's explicit request ("Leave a timestamped clear initial task message for the next agentic work session in a durable handoff"). The prior handoff's broken-baseline recovery task is now resolved: HEAD `9e8c30a6` carries the clean canonical baseline and `check_golden_baseline.py` passes on all 107 artifacts. No golden/data baseline re-pinned, no verification suite run, no verification output committed, no new research performed, no commit made this session. This file is the timestamped record for the next session.

*This handoff was created for the next agentic work session at 2026-12-01T00:32:16Z.*
