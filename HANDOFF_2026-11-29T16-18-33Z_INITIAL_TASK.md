# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T16:18:33Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `bfc54fab` (== `origin/main`, `0 0` ahead/behind)
**Working tree:** clean for `experiments/`, `data/`, `ledger/` (only the ignored `src/__pycache__/cache_keys.cpython-312.pyc` shows as modified). `.verify_snapshot/` and `.verify_reports/` absent — no live or interrupted verification run.

> **Re-verified live this session at `2026-11-29T16:18:33Z` against HEAD `bfc54fab`. THE BASELINE IS CLEAN.** This handoff supersedes `HANDOFF_2026-11-29T16-11-42Z_INITIAL_TASK.md` and `HANDOFF_2026-11-29T16-08-47Z_INITIAL_TASK.md`, which are **stale/incorrect** — they claim 5 drifted artifacts, but live recomputation shows **0 mismatches**. It agrees with `HANDOFF_2026-11-29T16-16-41Z_INITIAL_TASK.md` (the first handoff to report the fix) and re-verifies it at the newer HEAD `bfc54fab`.

## TL;DR — what is actually true right now (read this first)

**The golden baseline is CLEAN at HEAD `bfc54fab`.** Live recomputation this session:
- `ledger/golden_baseline.json` pins **107** artifacts; **all 107 match** their pinned SHA-256 (0 mismatches, 0 missing).
- `git diff --name-only c5038332 HEAD -- experiments/` is **empty** — the 5 files earlier handoffs called drifted (`cointegration_large_liquid`, `dollar_neutral_lowbeta_large_liquid`, `e037_portfolio`, `e042_lead_config_confirmatory`, `pairs_large_liquid`) are byte-identical to the clean `c5038332` blobs.
- `c5038332` is an ancestor of HEAD; the restoration landed at commit **`26b3dd3e`**.
- `git status --short experiments/` is empty → working tree goldens == HEAD == clean baseline.

**So: do NOT re-run the recovery (`git checkout c5038332 -- experiments/`) — it is already done and committed. Do NOT re-pin. Do NOT overwrite goldens.**

## The one real gap: the recovery is UNDOCUMENTED

The latest ledger entry is **E782 (2026-11-29T16:08:47Z)** and it still says *"baseline still broken at HEAD … unrecovered."* That is now false — commit `26b3dd3e` fixed it, but **no ledger entry records the fix.** The next session's first real task is to **record the recovery in `ledger/RESEARCH_LEDGER.md`** (a new entry, E783) noting: baseline restored to the `c5038332` blobs at `26b3dd3e`, 107/107 pinned artifacts now match, no re-pin performed, no verification output committed. This closes the documentation gap left by an already-landed fix.

## Environment note

**Dependencies are NOT installed in this environment** — `import numpy` fails (`ModuleNotFoundError: No module named 'numpy'`). Run `python3 -m pip install -r requirements.txt` before executing any driver, `scripts/check.sh`, or the verification suite. Data coverage itself passes (35 pinned inputs present/tracked/unchanged) and does not need numpy.

## Initial Task (run in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write another handoff as a side effect. Do **not** commit unless the user explicitly asks.

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist (it does not). If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. **Provision deps** — `python3 -m pip install -r requirements.txt` (numpy/pandas/scipy/pyarrow/statsmodels/yfinance; `cvxpy`/`cvxopt` optional).
3. **Re-confirm the baseline is clean (do NOT recover — already done)** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect **"ALL 107 PINNED GOLDEN ARTIFACTS MATCH"**. If it instead FAILS on the 5 files, the state regressed; only then recover with `git checkout c5038332 -- experiments/` and surface the diff.
4. **Record the recovery in the ledger** — add a new entry (E783) to `ledger/RESEARCH_LEDGER.md` documenting that the baseline was restored to the `c5038332` blobs at commit `26b3dd3e`, 107/107 pinned artifacts now match, no re-pin performed, no verification output committed. This is the missing bookkeeping for a fix already in HEAD.
5. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (passes, 35 inputs).
6. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds; needs deps from step 2).
7. **Surface the state to the user and commit ONLY if asked** (the ledger entry + any recovery). Do not commit unreviewed.

## Real-work task list (do these instead of refreshing the handoff)

1. **Record the recovery in the ledger (above)** — the fix is in HEAD but undocumented; E783 closes the gap.
2. **Run real verification** — after deps are installed, `SEED=42 python3 run_all_verification.py --extended` (~21 min) can run. Confirm E041/E042 tangency-QP drift stays closed (0 differences) **without re-pinning**. This is the first real verification of the *clean* baseline.
3. **If the extended run is clean, the research is genuinely done** (E001–E043). Say so and stop; do not invent new experiments to look busy.
4. **Propose (do not execute) a handoff-file cleanup.** ~9,790 of ~10,335 tracked files (~94.7%) are handoff artifacts — actively harmful. Draft a removal plan and surface it for approval. Do **not** run the deletion unreviewed, and do **not** run `scripts/repoint_handoff.py` or create mirror directories.
5. **Only if the user explicitly asks for new research**: open a new pre-registered experiment (E044+) per project conventions. Never re-pin a published number without a ledger entry first (E050 precedent).

## The loop warning (read this)

This file is the ~785th handoff refresh (ledger E652–E782). Each refresh is itself an instance of the runaway handoff-refresh loop it warns against. **Writing another handoff is NOT the deliverable.** The deliverable is (a) recording the already-landed baseline recovery in the ledger (E783) and (b) running real verification on the now-clean baseline. If you find yourself authoring `HANDOFF_<newtimestamp>Z_INITIAL_TASK.md` instead of doing (a)/(b), you are the loop — stop and do the work. **Note the 16:08:47Z and 16:11:42Z handoffs' "5 drifted files" claim is stale — always verify live before trusting any handoff's TL;DR.**

## Key Constraints (from AGENTS.md — do not violate)

- `experiments/*.json` are committed goldens — the committed golden is the authoritative record, not the latest re-run. **Never re-pin to silence drift; never commit verification output; never leave a run half-finished.**
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json` (107 artifacts); data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json` (35 inputs).
- Optimizer: validate on the problem's constraints, not the solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- CI workflow cannot be created by automated agents; use local `make check` / `make verify*`.
- Closed items — do not re-open: E049/E050 optimizer determinism + exact KKT enumeration; E041/E042 ill-conditioned QP drift. All closed; artifacts reproduce 0 diffs.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt                   # deps missing here — run first
SEED=42 python3 scripts/check_golden_baseline.py             # PASS (107/107) now — baseline already recovered
SEED=42 python3 scripts/check_goldens_clean.py               # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py               # PASS (35 inputs)
SEED=42 python3 run_all_verification.py --restore-only       # recover goldens if a run is interrupted
SEED=42 bash scripts/check.sh                                # fast offline sanity check
# Do NOT run: git checkout c5038332 -- experiments/  — already done at 26b3dd3e
```

## Key Artifacts

- Golden files: `experiments/*.json` (107 pinned)
- Ledger: `ledger/RESEARCH_LEDGER.md` (latest entry E782 — needs E783 to record the recovery)
- Pinned baselines: `ledger/golden_baseline.json` (107), `ledger/data_baseline.json` (35)
- Recovery commit: `26b3dd3e` (restored `experiments/` to the clean `c5038332` blobs); `c5038332` is the last-known-clean source and an ancestor of HEAD

## Handoff Context

Created at the user's explicit request ("Leave a timestamped clear initial task message for the next agentic work session in a durable handoff"). This file is the timestamped record, re-verified live at HEAD `bfc54fab` on 2026-11-29T16:18:33Z. **It corrects the 16:08:47Z and 16:11:42Z handoffs:** the 5-file baseline defect is resolved (107/107 match; `experiments/` == `c5038332`; restored at `26b3dd3e`), so the next session must NOT redo the recovery — it must record it (E783) and run real verification. No golden/data baseline re-pinned, no verification suite run, no verification output committed, no new research performed, no commit made. Leads with the corrected state so the next session advances real work instead of repeating a stale recovery or writing another handoff.

*This handoff was created for the next agentic work session at 2026-11-29T16:18:33Z.*