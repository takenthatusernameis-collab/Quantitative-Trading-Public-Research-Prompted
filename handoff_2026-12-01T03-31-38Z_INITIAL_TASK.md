# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-01T03:31:38Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `3c77cd6d` (== `origin/main`, `0 0` ahead/behind)
**Working tree:** clean for `experiments/`, `data/`, `ledger/`. Only ignored `src/__pycache__/` bytecode shows as modified. `.verify_snapshot/` and `.verify_reports/` absent — **no live or interrupted verification run.**

> Carried forward from prior handoff `handoff_2026-12-01T03-30-38Z_INITIAL_TASK.md` (HEAD `ddc40bbd`). HEAD has since advanced `ddc40bbd -> 3c77cd6d` via another "chore(kilo): checkpoint agent session" commit; `experiments/` is unchanged vs HEAD, so the golden baseline is believed still clean but **must be re-confirmed** (deps are not installed here, so the check scripts cannot run yet).

## TL;DR — the real state

- **#1 problem — handoff-file explosion.** `git ls-files` shows **10,372 tracked handoff / `*INITIAL_TASK*` files out of 10,684 total tracked files (~97%)**, plus **164 root symlinks** in the repo root all pointing at old handoff files. This is actively harmful (dominates the tree, pollutes diffs, slows every git operation) and is the single most material issue to fix. See Initial Task step 1.
- **Baseline: believed CLEAN, re-confirm required.** `experiments/` working tree clean vs HEAD `3c77cd6d`; pinned baseline is 107 golden artifacts (`ledger/golden_baseline.json`) + 35 data inputs (`ledger/data_baseline.json`).
- **No active verification run** (`.verify_snapshot/` absent) — nothing to recover.
- **Dependencies are NOT installed** — `import numpy` → `ModuleNotFoundError`. Run `python3 -m pip install -r requirements.txt` before any driver / `scripts/check.sh` / verification suite.
- **Research phase complete (E001–E043).** No open/pending/blocked research items. Authoritative dispositions: `ledger/RESEARCH_LEDGER.md`. Do not invent new experiments to look busy.

## Initial Task (run in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write another handoff as a side effect. Do **not** commit unless the user explicitly asks.

1. **Propose (do not execute) a handoff-file cleanup — this is now the top priority.** ~10.4k tracked handoff files + 164 root symlinks are the dominant defect. Draft a concrete removal plan (e.g. `git rm` the `handoff_*`/`*_INITIAL_TASK*` files and root symlinks, keep at most one `handoff_CURRENT.md`, add a `.gitignore` rule so they are never re-created) and surface it for explicit approval. Do **not** run the deletion unreviewed, and do **not** run `scripts/repoint_handoff.py` or create mirror directories.
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist (it does not). If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
3. **Provision deps** — `python3 -m pip install -r requirements.txt` (numpy/pandas/scipy/pyarrow/statsmodels/yfinance; `cvxpy`/`cvxopt` optional).
4. **Re-confirm the clean baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect "ALL 107 PINNED GOLDEN ARTIFACTS MATCH"; `SEED=42 python3 scripts/check_goldens_clean.py` → PASS; `SEED=42 python3 scripts/check_data_coverage.py` → PASS (35 inputs).
5. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds; needs deps from step 3).
6. **Run real verification** — `SEED=42 python3 run_all_verification.py --extended` (~21 min). Confirm E041/E042 tangency-QP drift stays closed (**0 differences**) **without re-pinning**. The extended block writes only to gitignored `.verify_reports/`.
7. **If the extended run is clean, the research is genuinely done (E001–E043).** Say so and stop.
8. **Only if the user explicitly asks for new research**: open a new pre-registered experiment (E044+) per project conventions. Never re-pin a published number without a ledger entry first (E050 precedent).

## Do NOT do

- Do **not** manufacture a handoff refresh as a substitute for the work above. This file is the handoff; the next session's job is the real-work list (cleanup + verification), not another refresh.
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
SEED=42 python3 scripts/check_golden_baseline.py             # expect 107/107 MATCH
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
- Last known clean baseline: HEAD `d1deb359` (check_golden_baseline.py 107/107); HEAD now `3c77cd6d`, re-confirm

## Handoff Provenance

- Created at the user's explicit request ("Leave a timestamped clear initial task message for the next agentic work session in a durable handoff").
- Supersedes `handoff_2026-12-01T03-30-38Z_INITIAL_TASK.md` (retained for history).
- No golden/data baseline re-pinned, no verification suite run, no verification output committed, no new research performed, no commit made (left uncommitted pending explicit direction).

*This handoff was created for the next agentic work session at 2026-12-01T03:31:38Z.*