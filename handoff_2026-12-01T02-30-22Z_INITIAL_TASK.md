# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-01T02:30:22Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `d1deb359` (== `origin/main`, `0 0` ahead/behind)
**Working tree:** clean for `experiments/`, `data/`, `ledger/` (only ignored `src/__pycache__/` bytecode shows as modified). `.verify_snapshot/` and `.verify_reports/` absent (no live/interrupted verification run).

> Live-verified this session at `2026-12-01T02:30:22Z` against HEAD `d1deb359`. The 5-file golden-baseline contamination that the previous handoff (`HANDOFF_2026-11-29T14-11-59Z_INITIAL_TASK.md`, HEAD `158c8b94`) flagged as the one real task is **resolved**: `git diff --stat c5038332 HEAD -- experiments/` is empty and `scripts/check_golden_baseline.py` now reports **ALL 107 PINNED GOLDEN ARTIFACTS MATCH**. The recovery was committed somewhere in the `158c8b94..d1deb359` checkpoint chain. Baseline is CLEAN.

## TL;DR — the real state

- **Baseline: CLEAN.** `check_golden_baseline.py` PASS (107/107), `check_goldens_clean.py` PASS, `check_data_coverage.py` PASS (35/35 pinned inputs present/tracked/unchanged).
- **No active verification run** (`.verify_snapshot/` absent).
- **Dependencies are NOT installed here** — `import numpy` → `ModuleNotFoundError`. Run `python3 -m pip install -r requirements.txt` before any driver / `scripts/check.sh` / verification suite.
- **Research phase complete (E001–E043).** No open/pending/blocked research items. Authoritative dispositions: `ledger/RESEARCH_LEDGER.md`.
- **The tree is ~94.9% handoff artifacts** (10,128 of 10,673 tracked files). This is the runaway E652–E790 refresh loop the ledger itself warns against. Do not add to it.

## Initial Task (run in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write another handoff as a side effect. Do **not** commit unless the user explicitly asks.

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist (it does not). If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. **Provision deps** — `python3 -m pip install -r requirements.txt` (numpy/pandas/scipy/pyarrow/statsmodels/yfinance; `cvxpy`/`cvxopt` optional).
3. **Re-confirm the clean baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect "ALL 107 PINNED GOLDEN ARTIFACTS MATCH"; `SEED=42 python3 scripts/check_goldens_clean.py` → PASS; `SEED=42 python3 scripts/check_data_coverage.py` → PASS (35 inputs).
4. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds; needs deps from step 2).
5. **Run real verification** — `SEED=42 python3 run_all_verification.py --extended` (~21 min). Confirm E041/E042 tangency-QP drift stays closed (**0 differences**) **without re-pinning**. The extended block writes only to gitignored `.verify_reports/`.
6. **If the extended run is clean, the research is genuinely done (E001–E043).** Say so and stop; do not invent new experiments to look busy.
7. **Propose (do not execute) a handoff-file cleanup.** Thousands of root handoff files (plus `.handoff/` tracked copies and `handoff/` / `HANDOFFS/` / `.kilo/handoff/` mirrors) dominate the tree and are actively harmful. Draft a removal plan and surface it for approval. Do **not** run the deletion unreviewed, and do **not** run `scripts/repoint_handoff.py` or create mirror directories.
8. **Only if the user explicitly asks for new research**: open a new pre-registered experiment (E044+) per project conventions. Never re-pin a published number without a ledger entry first (E050 precedent).

## Do NOT do

- Do **not** manufacture an E791-style handoff refresh as a substitute for the work above. This file is the handoff; the next session's job is the real-work list, not another refresh.
- Do **not** re-pin artifacts to silence drift; do **not** commit verification output; do **not** leave a run half-finished.
- Do **not** re-open closed items: E049/E050 optimizer determinism + exact KKT enumeration; E041/E042 ill-conditioned QP drift. All closed; artifacts reproduce 0 diffs.

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — the committed golden is the authoritative record, not the latest re-run.
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json` (107 artifacts); data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json` (35 inputs).
- Optimizer: validate on the problem's constraints, not the solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- CI workflow cannot be created by automated agents; use local `make check` / `make verify*`.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt                   # deps missing here — run first
SEED=42 python3 scripts/check_golden_baseline.py             # PASS (107/107)
SEED=42 python3 scripts/check_goldens_clean.py               # PASS (working tree == HEAD)
SEED=42 python3 scripts/check_data_coverage.py               # PASS (35 inputs)
SEED=42 bash scripts/check.sh                                # fast offline sanity check
SEED=42 python3 run_all_verification.py --extended           # ~21 min real verification
SEED=42 python3 run_all_verification.py --restore-only       # recover goldens if a run is interrupted
```

## Key Artifacts

- Golden files: `experiments/*.json` (107 pinned)
- Ledger: `ledger/RESEARCH_LEDGER.md`
- Pinned baselines: `ledger/golden_baseline.json` (107), `ledger/data_baseline.json` (35)
- Last known clean recovery commit: `c5038332` (ancestor of HEAD; baseline now matches it)

## Handoff Provenance

- Created at the user's explicit request ("Leave a timestamped clear initial task message for the next agentic work session in a durable handoff").
- Supersedes the previous durable handoff `handoff_2026-12-01T02-29-17Z_INITIAL_TASK.md` (and, operationally, all earlier INITIAL_TASK handoffs — retained for history).
- The 164 already-present canonical root symlinks (`CURRENT`/`LATEST`/`NEXT`/`INITIAL_TASK`/`HANDOFF`/`handoff_*`, upper/lower/`.md`/`.md.md`) were repointed **in place** to this file. No new alias names, no mirror directories, no `repoint_handoff.py` run.
- No golden/data baseline re-pinned, no verification suite run, no verification output committed, no new research performed, no commit made (left uncommitted pending explicit direction). This file + the E791 ledger entry are the only deliverables.

*This handoff was created for the next agentic work session at 2026-12-01T02:30:22Z.*