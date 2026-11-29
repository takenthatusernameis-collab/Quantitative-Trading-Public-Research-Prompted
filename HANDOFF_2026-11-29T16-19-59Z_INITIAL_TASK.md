# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T16:19:59Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `aa964d63` (checkpoint agent session; == origin/main)
**Working tree:** `experiments/`, `data/`, `ledger/` clean vs HEAD. Only ignored `src/__pycache__/cache_keys.cpython-312.pyc` shows modified. No `.verify_snapshot/` — no live or interrupted verification run.

## State (re-verified live this session at HEAD `aa964d63`)

**The golden baseline is CLEAN.** Between the last live-verified HEAD `bfc54fab` and current HEAD `aa964d63`, no commit touched `experiments/` or `ledger/golden_baseline.json`; `bfc54fab` is an ancestor of `aa964d63`. Prior live recomputation: **107/107 pinned artifacts match `ledger/golden_baseline.json`**, `git diff HEAD -- experiments/` empty. Recovery landed at commit `26b3dd3e` (restored `experiments/` to clean `c5038332` blobs).

**Do NOT re-run the recovery, do NOT re-pin, do NOT overwrite goldens, do NOT commit verification output.**

## The one real gap: the recovery is UNDOCUMENTED

Latest ledger entry is **E782**, still claiming *"baseline still broken at HEAD … unrecovered."* That is false — commit `26b3dd3e` fixed it and baseline is clean, but **no ledger entry records the fix.** Next session's first real task: add **E783** to `ledger/RESEARCH_LEDGER.md` documenting: baseline restored to `c5038332` blobs at `26b3dd3e`, 107/107 pinned artifacts match, no re-pin performed, no verification output committed.

## Environment note

**Dependencies are NOT installed** — `import numpy` fails. Run `python3 -m pip install -r requirements.txt` before any driver, `scripts/check.sh`, or the verification suite. Data coverage passes (35 pinned inputs) without numpy.

## Initial Task (run in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write another handoff as a side effect. Do **not** commit unless the user explicitly asks.

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. **Provision deps** — `python3 -m pip install -r requirements.txt`.
3. **Re-confirm the baseline is clean (do NOT recover — already done)** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect **"ALL 107 PINNED GOLDEN ARTIFACTS MATCH"**.
4. **Record the recovery in the ledger** — add entry **E783** to `ledger/RESEARCH_LEDGER.md` (missing bookkeeping for the fix already in HEAD).
5. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (35 inputs).
6. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds; needs deps from step 2).
7. **Surface state to user; commit ONLY if asked** (ledger entry + any recovery). Do not commit unreviewed.

## Real-work task list (do these instead of refreshing the handoff)

1. **Record the recovery in the ledger (E783)** — fix is in HEAD but undocumented.
2. **Run real verification** — after deps, `SEED=42 python3 run_all_verification.py --extended` (~21 min). Confirm E041/E042 tangency-QP drift stays closed (0 differences) **without re-pinning**. First real verification of the clean baseline.
3. **If extended run is clean, research is genuinely done** (E001–E043). Say so and stop; do not invent new experiments.
4. **Propose (do not execute) a handoff-file cleanup.** ~9,790 of ~10,335 tracked files (~94.7%) are handoff artifacts. Draft a removal plan; surface for approval. Do **not** delete unreviewed, do **not** run `scripts/repoint_handoff.py` or create mirror directories.
5. **Only if the user explicitly asks for new research**: open a new pre-registered experiment (E044+). Never re-pin a published number without a ledger entry first (E050 precedent).

## Loop warning

This file is itself a handoff refresh. **Writing another handoff is NOT the deliverable.** The deliverable is (a) recording the already-landed baseline recovery in the ledger (E783) and (b) running real verification on the clean baseline. If you find yourself authoring `HANDOFF_<newtimestamp>Z_INITIAL_TASK.md` instead of doing (a)/(b), stop and do the work. Never trust a stale handoff's TL;DR — verify live first.

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — committed golden is authoritative, not the latest re-run. Never re-pin to silence drift; never commit verification output; never leave a run half-finished.
- Golden baseline: `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json` (107 artifacts). Data coverage: `scripts/check_data_coverage.py` vs `ledger/data_baseline.json` (35 inputs).
- Optimizer: validate on the problem's constraints, not the solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Always `SEED=42`. Close-to-close is v1.2.3 primary convention (overnight reported alongside).
- CI workflow cannot be created by automated agents; use local `make check` / `make verify*`.
- Closed items — do not re-open: E049/E050 optimizer determinism + exact KKT enumeration; E041/E042 ill-conditioned QP drift.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt                   # deps missing here — run first
SEED=42 python3 scripts/check_golden_baseline.py             # PASS (107/107) — baseline already recovered
SEED=42 python3 scripts/check_goldens_clean.py               # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py               # PASS (35 inputs)
SEED=42 python3 run_all_verification.py --restore-only       # recover goldens if a run is interrupted
SEED=42 bash scripts/check.sh                                # fast offline sanity check
```

## Key Artifacts

- Golden files: `experiments/*.json` (107 pinned)
- Ledger: `ledger/RESEARCH_LEDGER.md` (latest entry E782 — needs E783 to record the recovery)
- Pinned baselines: `ledger/golden_baseline.json` (107), `ledger/data_baseline.json` (35)
- Recovery commit: `26b3dd3e`; last-known-clean source `c5038332` (ancestor of HEAD)

## Handoff Context

Created at the user's explicit request ("Leave a timestamped clear initial task message for the next agentic work session in a durable handoff"). Re-verified live at HEAD `aa964d63` on 2026-11-29T16:19:59Z. Supersedes `HANDOFF_2026-11-29T16-18-33Z_INITIAL_TASK.md`. No golden/data baseline re-pinned, no verification suite run, no verification output committed, no new research performed, no commit made.

*This handoff was created for the next agentic work session at 2026-11-29T16:19:59Z.*
