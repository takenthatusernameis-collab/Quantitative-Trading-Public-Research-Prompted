# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-28T23:47:35Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `775838687b213c759b87b8aa55b8e307606dde11` (== `origin/main`, `0 0` ahead/behind)

> Every fact below was **re-verified live this session** at `2026-11-28T23:47:35Z` against
> HEAD `77583868`. HEAD advanced past the previous handoff (`a2b90a72`) via another
> `chore(kilo): checkpoint agent session` commit that only adds handoff files;
> `git diff a2b90a72 77583868 -- experiments/` is empty, so the real state is unchanged and is
> re-confirmed here.

## TL;DR — the one real task

**HEAD carries a contaminated golden baseline.** 5 of the 107 pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json`. This is a verification-run capture
(last-digit float drift only — no structural, string, or gate-flag changes), exactly the
checkpoint-capture failure mode AGENTS.md warns about. **Recover the 5 files from commit
`c5038332`; do NOT re-pin.**

The 5 files:
- `experiments/cointegration_large_liquid.json`
- `experiments/dollar_neutral_lowbeta_large_liquid.json`
- `experiments/e037_portfolio.json`
- `experiments/e042_lead_config_confirmatory.json`
- `experiments/pairs_large_liquid.json`

## Verified state (2026-11-28T23:47:35Z)

- **HEAD** `775838687b213c759b87b8aa55b8e307606dde11` == `origin/main`; branch `main`; `0 0` ahead/behind.
- **Golden baseline: BROKEN at HEAD.** `SEED=42 python3 scripts/check_golden_baseline.py` → **FAIL (5 files)** (the 5 listed above). The other 102 pinned artifacts match. Diff is pure floating-point drift.
  - cointegration pinned `a411825…120e2` / actual `33a35b1…402a6`
  - dollar_neutral pinned `c657c3a…2aa3` / actual `d946bdd…4a67b6`
  - e037 pinned `dcaeb79…dde7` / actual `4eedc52…d6834`
  - e042 pinned `fa06eeb…1921` / actual `71c0454…f951`
  - pairs pinned `5ab3999…c95d` / actual `07f258d…51b850b`
- **`check_goldens_clean.py` → PASS** ("ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD") — the working tree equals HEAD, so the contamination is *committed into HEAD*, not a dirty working tree.
- **Recovery source verified this session**: `c5038332` is an **ancestor of HEAD** (`git merge-base --is-ancestor` confirms); `git diff --stat c5038332 HEAD -- experiments/` shows **only those 5 files** differ; and the `c5038332` blob for each of the 5 files hashes (SHA-256) to the **exact** pinned value in `ledger/golden_baseline.json`:
  - cointegration `a411825…120e2`, dollar_neutral `c657c3a…2aa3`, e037 `dcaeb79…dde7`, e042 `fa06eeb…1921`, pairs `5ab3999…c95d`. Restoring from it is correct.
- **Data coverage: PASS.** `SEED=42 python3 scripts/check_data_coverage.py` → "ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED".
- **No interrupted run**: `.verify_snapshot/` and `.verify_reports/` are absent; no live run owns the snapshot.
- **Environment gap**: `numpy` / `pandas` were **NOT importable** in the prior session. Run `python3 -m pip install -r requirements.txt` before any driver, `scripts/check.sh`, or the verification suite. The guard scripts above are stdlib-only and run without deps.
- Working tree clean of tracked source except ignored `src/__pycache__/cache_keys.cpython-312.pyc`.

## Initial Task (do these in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write
another handoff as a side effect. Do **not** commit unless the user explicitly asks.

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live
   `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`;
   do NOT delete a live snapshot.
2. **Provision environment** — `python3 -m pip install -r requirements.txt`; confirm
   `python3 -c "import numpy, pandas"`.
3. **Reproduce the baseline failure** — `SEED=42 python3 scripts/check_golden_baseline.py`
   (expect FAIL on the 5 files listed above).
4. **Recover the canonical baseline (surgical, 5 files):**
   ```bash
   git checkout c5038332 -- \
     experiments/cointegration_large_liquid.json \
     experiments/dollar_neutral_lowbeta_large_liquid.json \
     experiments/e037_portfolio.json \
     experiments/e042_lead_config_confirmatory.json \
     experiments/pairs_large_liquid.json
   ```
   (Broad equivalent, safe because only these 5 differ: `git checkout c5038332 -- experiments/`)
5. **Re-verify the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect
   "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".
6. **Surface the diff to the user and commit ONLY if asked.** After step 4 the working tree holds
   the clean baseline while HEAD still holds the capture, so `check_goldens_clean.py` will report
   a working-tree-vs-HEAD difference *until the recovery is committed*. That is expected. Commit
   the 5 restored files (message noting it reverts a verification-run capture, per AGENTS.md) only
   on explicit user approval; then `check_goldens_clean.py` returns to PASS.
7. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (passes).
8. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds).

## Real-work task list (do these instead of refreshing the handoff)

1. **Fix the baseline (above) and commit the recovery** — restoring the 5 files from `c5038332`
   reverts a verification-run capture. Surface the diff; commit only if the user asks.
2. **Run real verification** — after deps are installed, `SEED=42 python3 run_all_verification.py
   --extended` (~21 min). Confirm E041/E042 tangency-QP drift stays closed (0 differences)
   **without re-pinning**.
3. **If the extended run is clean, the research is genuinely done** (E001–E043). Say so and stop;
   do not invent new experiments to look busy.
4. **Propose (do not execute) a handoff-file cleanup.** ~2,700+ root handoff files (plus `.handoff/`
   tracked copies and `handoff/` / `HANDOFFS/` / `.kilo/handoff/` mirrors) dominate the tree and
   are actively harmful. Draft a removal plan and surface it for approval. Do **not** run the
   deletion unreviewed, and do **not** run `scripts/repoint_handoff.py` or create mirror directories.
5. **Only if the user explicitly asks for new research**: open a new pre-registered experiment
   (E044+) per project conventions. Never re-pin a published number without a ledger entry first
   (E050 precedent).

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — the committed golden is the authoritative record,
  not the latest re-run. Never re-pin to silence drift; never commit verification output; never
  leave a run half-finished.
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json`
  (107 artifacts); data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json`
  (35 inputs).
- Optimizer: validate on the problem's constraints, not the solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- CI workflow cannot be created by automated agents; use local `make check` / `make verify*`.
- Closed items — do not re-open: E049/E050 optimizer determinism + exact KKT enumeration;
  E041/E042 ill-conditioned QP drift. All closed; artifacts reproduce 0 diffs.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt                # deps missing here
SEED=42 python3 scripts/check_golden_baseline.py          # FAIL (5) now; MUST pass after recovery
SEED=42 python3 scripts/check_goldens_clean.py            # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py            # PASS (35 inputs)
git checkout c5038332 -- experiments/                     # recover canonical baseline (5 files differ)
SEED=42 python3 run_all_verification.py --restore-only    # recover goldens if a run is interrupted
SEED=42 bash scripts/check.sh                             # fast offline sanity check
```

## Key Artifacts

- Golden files: `experiments/*.json` (107 pinned)
- Ledger: `ledger/RESEARCH_LEDGER.md`
- Pinned baselines: `ledger/golden_baseline.json` (107), `ledger/data_baseline.json` (35)
- Recovery commit: `c5038332` (last known clean baseline; ancestor of HEAD, blobs match pinned)

## Handoff Context

Created at the user's explicit request ("leave a timestamped clear initial task message for the
next agentic work session in a durable handoff"). This file is the timestamped record. Baseline
state is **unchanged** since the 23:46:32Z handoff (still broken, same 5 files, same recovery
source `c5038332`, blobs re-verified) but re-confirmed at the new HEAD `77583868`. No golden/data
baseline re-pinned, no verification suite run, no verification output committed, no new research
performed, no commit made (recovery left uncommitted pending explicit direction). It leads with the
broken baseline so the next session fixes real state instead of writing another handoff.

*This handoff was created for the next agentic work session.*