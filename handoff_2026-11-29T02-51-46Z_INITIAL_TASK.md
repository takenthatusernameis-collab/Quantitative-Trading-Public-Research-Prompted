# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T02:51:46Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `09197b6c052e4ade586db92715d3b25d3a14b93a` (== `origin/main`, `0 0` ahead/behind)
**Working tree:** clean except ignored `src/__pycache__/cache_keys.cpython-312.pyc` bytecode. `.verify_snapshot/` and `.verify_reports/` absent (no interrupted verification run).

> Every fact below was **re-verified live this session** at `2026-11-29T02:51:46Z` against
> HEAD `09197b6c`. HEAD advanced past the previous handoff (`40eb3655`) via another
> `chore(kilo): checkpoint agent session` commit that only adds handoff files;
> `git diff 40eb3655 09197b6c -- experiments/` is empty, so the real state is unchanged and is
> re-confirmed here. **Change since the 02:50:41Z handoff: `numpy`/`pandas` are now importable
> (numpy 2.5.4, pandas 3.0.6) — the dependency gap is closed.**

## TL;DR — the one real task

**HEAD carries a contaminated golden baseline.** 5 of the 107 pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json`. This is a verification-run capture
(last-digit float drift only — no structural, string, or gate-flag changes), exactly the
checkpoint-capture failure mode AGENTS.md warns about. **Recover the 5 files from commit
`c5038332`; do NOT re-pin.**

## Verified state (2026-11-29T02:51:46Z)

- **HEAD** `09197b6c052e4ade586db92715d3b25d3a14b93a` == `origin/main`; branch `main`; `0 0` ahead/behind.
- **Golden baseline: BROKEN at HEAD.** `SEED=42 python3 scripts/check_golden_baseline.py` → **FAIL (5 files)**:
  - `experiments/cointegration_large_liquid.json`
  - `experiments/dollar_neutral_lowbeta_large_liquid.json`
  - `experiments/e037_portfolio.json`
  - `experiments/e042_lead_config_confirmatory.json`
  - `experiments/pairs_large_liquid.json`
  The other 102 pinned artifacts match. Diff is pure floating-point drift.
- **`check_goldens_clean.py` → PASS** ("ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD") — the working
  tree equals HEAD, so the contamination is *committed into HEAD*, not a dirty working tree.
- **Recovery source verified this session**: `c5038332` is an **ancestor of HEAD**;
  `git diff --stat c5038332 HEAD -- experiments/` shows **only those 5 files** differ; and the
  `c5038332` blob for each of the 5 hashes (SHA-256) to the **exact** pinned value in
  `ledger/golden_baseline.json`:
  - cointegration → `a411825…4120e2` ✓
  - dollar_neutral_lowbeta → `c657c3a…38b2aa3` ✓
  - e037_portfolio → `dcaeb79…d2d7adde7` ✓
  - e042_lead_config_confirmatory → `fa06eeb…79f3c901921` ✓
  - pairs → `5ab3999…f64ac95d` ✓
  Restoring from it is correct.
- **Data coverage: PASS.** `SEED=42 python3 scripts/check_data_coverage.py` → "ALL 35 PINNED
  DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED".
- **No interrupted run**: `.verify_snapshot/` and `.verify_reports/` are absent; no live run owns the snapshot.
- **Environment: deps present** — `import numpy, pandas` works (numpy 2.5.4, pandas 3.0.6). No
  install step needed before running drivers / `scripts/check.sh` / the verification suite.

## Initial Task (do these in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write
another handoff as a side effect. Do **not** commit unless the user explicitly asks.

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live
   `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`;
   do NOT delete a live snapshot.
2. **Reproduce the baseline failure** — `SEED=42 python3 scripts/check_golden_baseline.py`
   (expect FAIL on the 5 files listed above).
3. **Recover the canonical baseline (surgical, 5 files):**
   ```bash
   git checkout c5038332 -- \
     experiments/cointegration_large_liquid.json \
     experiments/dollar_neutral_lowbeta_large_liquid.json \
     experiments/e037_portfolio.json \
     experiments/e042_lead_config_confirmatory.json \
     experiments/pairs_large_liquid.json
   ```
   (Broad equivalent, safe because only these 5 differ: `git checkout c5038332 -- experiments/`.)
4. **Re-verify the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect
   "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".
5. **Surface the diff to the user and commit ONLY if asked.** After step 3 the working tree holds
   the clean baseline while HEAD still holds the capture, so `check_goldens_clean.py` will report
   a working-tree-vs-HEAD difference *until the recovery is committed*. That is expected. Commit
   the 5 restored files (message noting it reverts a verification-run capture, per AGENTS.md) only
   on explicit user approval; then `check_goldens_clean.py` returns to PASS.
6. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (passes).
7. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds).

## Real-work task list (do these instead of refreshing the handoff)

1. **Fix the baseline (above) and commit the recovery** — restoring the 5 files from `c5038332`
   reverts a verification-run capture. Surface the diff; commit only if the user asks.
2. **Run real verification** — deps are installed, so `SEED=42 python3 run_all_verification.py
   --extended` (~21 min) can run now. Confirm E041/E042 tangency-QP drift stays closed (0 differences)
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
state is **unchanged** since the 02:50:41Z handoff (still broken, same 5 files, same recovery
source `c5038332`) but re-verified at the new HEAD `09197b6c`. The only material change is that
`numpy`/`pandas` are now importable. No golden/data baseline re-pinned, no verification suite run,
no verification output committed, no new research performed, no commit made (recovery left
uncommitted pending explicit direction). It leads with the broken baseline so the next session
fixes real state instead of writing another handoff.

*This handoff was created for the next agentic work session at 2026-11-29T02:51:46Z.*