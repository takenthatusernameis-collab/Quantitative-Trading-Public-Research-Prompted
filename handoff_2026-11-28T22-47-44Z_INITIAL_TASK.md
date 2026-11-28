# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-28T22:47:44Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `11f9cab1f243c96d6d42dcdd7f82e2eb4c207d9a` (== `origin/main`, `0 0`)

> Every fact below was **re-verified live this session** at `2026-11-28T22:47:44Z` against
> HEAD `11f9cab1`. HEAD advanced past the previous detailed handoff's HEAD (`f0754858`) only via
> `chore(kilo): checkpoint agent session` commits that add handoff/pointer files:
> `git diff f0754858 HEAD -- experiments/` is **empty**, so the real research state is unchanged
> and is re-confirmed here.

## TL;DR — the one real task

**HEAD carries a contaminated golden baseline.** 5 of the 107 pinned artifacts under
`experiments/` differ from `ledger/golden_baseline.json`. This is a verification-run capture
(last-digit float drift only — no structural, string, or gate-flag changes), exactly the
checkpoint-capture failure mode AGENTS.md warns about. **Recover the 5 files from commit
`c5038332`; do NOT re-pin.**

## Verified state (2026-11-28T22:47:44Z)

- **HEAD** `11f9cab1f243c96d6d42dcdd7f82e2eb4c207d9a` == `origin/main`; branch `main`; `0 0` ahead/behind.
- **Golden baseline: BROKEN at HEAD.** `SEED=42 python3 scripts/check_golden_baseline.py` → **FAIL (5 files)**:
  - `experiments/cointegration_large_liquid.json`
    pinned `a4118252…4120e2` / actual `33a35b18…d402a6`
  - `experiments/dollar_neutral_lowbeta_large_liquid.json`
    pinned `c657c3af…38b2aa3` / actual `d946bdd6…42c4a67b6`
  - `experiments/e037_portfolio.json`
    pinned `dcaeb797…d2d7adde7` / actual `4eedc526…3dcc5d6834`
  - `experiments/e042_lead_config_confirmatory.json`
    pinned `fa06eeb8…f3c901921` / actual `71c04548…8bfc79f951`
  - `experiments/pairs_large_liquid.json`
    pinned `5ab39998…5d22cf64ac95d` / actual `07f258de…5ce5f93b51b850b`
  The other 102 pinned artifacts match. Diff is pure floating-point drift.
- **`check_goldens_clean.py` → PASS** ("ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD") — the working
  tree equals HEAD, so the contamination is *committed into HEAD*, not a dirty working tree.
  (This is why a clean working tree does NOT mean the baseline is healthy — always run
  `check_golden_baseline.py` too.)
- **Recovery source verified this session**: `c5038332` is an **ancestor of HEAD**;
  `git diff --stat c5038332 HEAD -- experiments/` shows **only those 5 files** differ; and the
  `c5038332` blob for each of the 5 hashes (SHA-256) to the **exact** pinned value in
  `ledger/golden_baseline.json` (re-checked byte-for-byte this session). Restoring from it is correct.
- **Data coverage: PASS.** `SEED=42 python3 scripts/check_data_coverage.py` → "ALL 35 PINNED
  DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED".
- **No interrupted run**: `.verify_snapshot/` and `.verify_reports/` are absent; no live run owns the snapshot.
- **Environment gap**: `numpy` / `pandas` are **NOT importable** here
  (`ModuleNotFoundError: No module named 'numpy'`). Run `python3 -m pip install -r requirements.txt`
  before any driver, `scripts/check.sh`, or the verification suite. The guard scripts above are
  stdlib-only and run without deps.
- Working tree clean of tracked source except ignored `src/__pycache__/cache_keys.cpython-312.pyc`.

## ⚠️ Note on a stale/inaccurate handoff

The minimal-style pointer files `handoff_CURRENT.md` / `handoff_LATEST.md` /
`handoff_NEXT_SESSION.md` (timestamp `2026-11-28T22:44:59Z`, HEAD `7c5297ec`) state the working
tree is clean and imply goldens match the pinned baseline. The clean-working-tree part is true, but
**the golden baseline is in fact BROKEN at HEAD** (5 files, above) — those files only ran/quoted
`check_goldens_clean.py`, not `check_golden_baseline.py`. Trust this handoff's verified state over
those pointers. Do not "confirm goldens match the pinned baseline" from a clean tree alone.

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
   (Broad equivalent, safe because only these 5 differ: `git checkout c5038332 -- experiments/`.)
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
SEED=42 python3 scripts/check_goldens_clean.py            # working tree == HEAD (passes, but insufficient alone)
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
state is **unchanged** since the 21:46:02Z / 21:48:37Z detailed handoffs (still broken, same 5
files, same recovery source `c5038332`) but re-verified at the newer HEAD `11f9cab1`. No
golden/data baseline re-pinned, no verification suite run, no verification output committed, no new
research performed, no commit made (recovery left uncommitted pending explicit direction). It leads
with the broken baseline so the next session fixes real state instead of writing another handoff.

*This handoff was created for the next agentic work session.*