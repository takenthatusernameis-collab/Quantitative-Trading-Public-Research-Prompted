# INITIAL TASK — Handoff for Next Agent Session

**Timestamp (UTC): 2026-11-28T19:19:55Z**
**Repository:** Quantitative-Trading-Public-Research-Prompted
**Branch/HEAD:** `main` — `c98365bd7eab3fbb10b077416cf7d5c55abea503` (2026-11-28 19:19:03 +0000; == `origin/main`)
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Working Tree:** clean vs HEAD for `experiments/`, `data/`, `ledger/` (`git status --short` empty; `check_goldens_clean.py` → "ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD"). No `.verify_snapshot/` and no `.verify_reports/` (no interrupted run to recover).

> Every fact below was **re-verified live this session** at `2026-11-28T19:19:55Z` against HEAD `c98365bd` — not copied from older handoffs.

## ⚠️ Correction to the previous handoff

The immediately prior handoff `HANDOFF_2026-11-28T19-18-15Z_INITIAL_TASK.md` (what `handoff_CURRENT.md` pointed to) claims the baseline is **clean** and there is **no open task**. **That is wrong.** It only ran `git status` (working tree vs HEAD) and listed `check_golden_baseline.py` as a *to-do*; it never ran it. `check_golden_baseline.py` compares the working tree against the **pinned SHA-256 in `ledger/golden_baseline.json`**, which is a different check. Run live this session, it **FAILS on 5 files**. Do not trust the 19:18:15Z "all clean" message — trust this file.

## TL;DR — the one real task

**HEAD carries a contaminated golden baseline.** 5 of the 107 pinned artifacts under `experiments/` differ from `ledger/golden_baseline.json`. This is a verification-run capture (last-digit float drift only — no structural, string, or gate-flag changes), exactly the checkpoint-capture failure mode AGENTS.md warns about. **Recover the 5 files from commit `c5038332`; do NOT re-pin.**

## Verified state (live, 2026-11-28T19:19:55Z)

- **HEAD** `c98365bd7eab3fbb10b077416cf7d5c55abea503` == `origin/main`; branch `main`; working tree clean for `experiments/`/`data/`/`ledger/`.
- **Golden baseline: BROKEN at HEAD.** `SEED=42 python3 scripts/check_golden_baseline.py` → **FAIL (5 files)**:
  - `experiments/cointegration_large_liquid.json`
  - `experiments/dollar_neutral_lowbeta_large_liquid.json`
  - `experiments/e037_portfolio.json`
  - `experiments/e042_lead_config_confirmatory.json`
  - `experiments/pairs_large_liquid.json`
  The other 102 pinned artifacts match. Diff is pure floating-point drift (e.g. `pairs` `corr_spy` `0.027642293446303687`→`...673`; `e042` `oos_sharpe` `0.8008743219518774`→`...816`) — no key/string/gate changes.
- **`check_goldens_clean.py` → PASS** ("ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD") — working tree equals HEAD, so the contamination is *committed into HEAD*, not a dirty working tree.
- **Recovery source verified this session**: `c5038332` **is an ancestor of HEAD**; `git diff c5038332 HEAD -- experiments/` touches **exactly these 5 files** (nothing else); and the `c5038332` blob for each of the 5 hashes to the **exact** pinned SHA-256 in `ledger/golden_baseline.json`. Restoring from it is correct and surgical.
- **Data coverage: PASS.** `SEED=42 python3 scripts/check_data_coverage.py` → "ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED".
- **No interrupted run**: `.verify_snapshot/` and `.verify_reports/` absent; no live run owns the snapshot.
- **Environment gap**: `numpy` / `pandas` are **NOT importable** here (`ModuleNotFoundError: No module named 'numpy'`). Run `python3 -m pip install -r requirements.txt` before any driver, `scripts/check.sh`, or the verification suite. The guard scripts above are stdlib-only and run without deps.

## Initial Task (do these in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write another handoff as a side effect. Do **not** commit unless the user explicitly asks.

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. **Provision environment** — `python3 -m pip install -r requirements.txt`; confirm `python3 -c "import numpy, pandas"`.
3. **Reproduce the baseline failure** — `SEED=42 python3 scripts/check_golden_baseline.py` (expect FAIL on the 5 files listed above).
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
5. **Re-verify the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".
6. **Surface the diff to the user and commit ONLY if asked.** After step 4 the working tree holds the clean baseline while HEAD still holds the capture, so `check_goldens_clean.py` will report a working-tree-vs-HEAD difference *until the recovery is committed*. That is expected. Commit the 5 restored files (message noting it reverts a verification-run capture, per AGENTS.md) only on explicit user approval; then `check_goldens_clean.py` returns to PASS.
7. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (passes).
8. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds; needs deps from step 2).

## Real-work task list (do these instead of refreshing the handoff)

1. **Fix the baseline (above) and commit the recovery** — restoring the 5 files from `c5038332` reverts a verification-run capture. Surface the diff; commit only if the user asks.
2. **Run real verification** — after deps are installed, `SEED=42 python3 run_all_verification.py --extended` (~21 min). Confirm E041/E042 tangency-QP drift stays closed (0 differences) **without re-pinning**.
3. **If the extended run is clean, the research is genuinely done** (E001–E043). Say so and stop; do not invent new experiments to look busy.
4. **Propose (do not execute) a handoff-file cleanup.** ~2,700+ root handoff files (plus `.kilo/handoff/` tracked copies and `handoff/` / `HANDOFFS/` mirrors) dominate the tree and are actively harmful. Draft a removal plan and surface it for approval. Do **not** run the deletion unreviewed, and do **not** run `scripts/repoint_handoff.py` or create mirror directories.
5. **Only if the user explicitly asks for new research**: open a new pre-registered experiment (E044+) per project conventions. Never re-pin a published number without a ledger entry first (E050 precedent).

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — the committed golden is the authoritative record, not the latest re-run. Never re-pin to silence drift; never commit verification output; never leave a run half-finished.
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json` (107 artifacts); data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json` (35 inputs).
- Optimizer: validate on the problem's constraints, not the solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- CI workflow cannot be created by automated agents; use local `make check` / `make verify*`.
- Closed items — do not re-open: E049/E050 optimizer determinism + exact KKT enumeration; E041/E042 ill-conditioned QP drift. All closed; artifacts reproduce 0 diffs.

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
- Recovery commit: `c5038332` (last known clean baseline; ancestor of HEAD; only the 5 files differ; blobs match pinned SHA-256 exactly)
- Superseded (misleading) handoff: `HANDOFF_2026-11-28T19-18-15Z_INITIAL_TASK.md`

## Handoff provenance

Created at the user's explicit request ("leave a timestamped clear initial task message for the next agentic work session in a durable handoff"). Baseline state re-verified live at HEAD `c98365bd` (advanced past the 19:18:15Z handoff's `fea43a0a` via `chore(kilo): checkpoint agent session` commits that only add handoff files; `experiments/` content unchanged). No golden/data baseline re-pinned, no verification suite run, no verification output committed, no new research performed, no commit made (recovery left uncommitted pending explicit direction). Leads with the broken baseline so the next session fixes real state instead of writing another handoff.

*This handoff was created for the next agentic work session at 2026-11-28T19:19:55Z.*