# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T19:20:43Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `93bb82fb` (chore(kilo): checkpoint agent session; == `origin/main`, `0 0`)
**Working tree:** clean for `experiments/`, `data/`, `ledger/`. Only ignored `src/__pycache__/cache_keys.cpython-312.pyc` shows modified. No `.verify_snapshot/` / `.verify_reports/` — no live or interrupted verification run.

## TL;DR — read this first

The golden baseline is **CLEAN and live-verified** at HEAD `93bb82fb`. Do **not** re-pin, do
**not** recover, do **not** overwrite goldens, do **not** commit verification output. This
project is in the **E652–E784 runaway handoff-refresh loop**: **9,801** git-tracked files are
`handoff`-named artifacts. The single most valuable thing the next session can do is **real work
or a cleanup proposal — not another refresh**. This file is itself the requested refresh; it is
bookkeeping, not the deliverable.

## Verified state (live, 2026-11-29T19:20:43Z)

- HEAD `93bb82fb` == `origin/main` (`0 0`); tree clean for `experiments/`/`data/`/`ledger/`.
  (One checkpoint commit `93bb82fb` ahead of the previous handoff's `44fb6c5e`.)
- `.verify_snapshot/` and `.verify_reports/` absent (no interrupted verification run).
- `SEED=42 python3 scripts/check_golden_baseline.py` → **PASS: ALL 107 PINNED GOLDEN ARTIFACTS MATCH**.
- `SEED=42 python3 scripts/check_goldens_clean.py` → **PASS: ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD**.
- `SEED=42 python3 scripts/check_data_coverage.py` → **PASS (35 pinned inputs present/tracked/unchanged)**.
- `git diff --name-only HEAD -- experiments/ ledger/ data/` → **empty**.
- **Environment gap**: `numpy`/`pandas` NOT importable (`ModuleNotFoundError`). Run
  `python3 -m pip install -r requirements.txt` before any driver, `scripts/check.sh`, or suite.

## Prioritized real-work task list (do these, in order)

1. **Provision deps**: `python3 -m pip install -r requirements.txt` (numpy, pandas, scipy,
   pyarrow, statsmodels, yfinance). Nothing else can run until this is done.
2. **Confirm reproducibility end-to-end**: `SEED=42 python3 run_all_verification.py --extended`
   (~21 min). Expect 0 differences on all 18 extended drivers (E050 exact-solver fix keeps
   E041/E042 bit-reproducible). Do **not** re-pin goldens to silence any drift.
3. **Confirm the E041/E042 tangency-QP drift stays closed** without re-pinning (ledger E049/E050).
   A 1-ulp input perturbation still moves `min_var` ~1e-05 in principle; the exact active-set
   enumeration has no build-dependent branch, so artifacts must stay bit-reproducible.
4. **Propose (do NOT execute) a handoff-file cleanup.** The tree is ~94.7% handoff artifacts
   (9,801 files). Draft a plan (e.g. collapse to `ledger/HANDOFF.md` + one dated file + canonical
   aliases; `git rm` the rest) and surface it for explicit maintainer approval. Do not delete in-session.
5. Only after 1–4: pick the next genuinely-untested candidate via `ledger/PRIORITIZATION.md`
   (v1.2.7) and pre-register a falsifiable experiment. Do not re-run closed lines
   (market-neutral total portfolio is CLOSED per E042; variance-risk-premium is DATA-INFEASIBLE).

## Do NOT

- Do NOT create a new `HANDOFF_*`/`handoff_*` file or alias as the deliverable (that is the loop).
- Do NOT run `scripts/repoint_handoff.py` or create mirror directories / new alias names.
- Do NOT re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` as a side effect.
- Do NOT commit verification output; if a run is interrupted, `SEED=42 python3 run_all_verification.py --restore-only`.
- Do NOT commit anything unless the user explicitly asks.

## Key commands

```bash
python3 -m pip install -r requirements.txt              # deps missing here — run first
SEED=42 bash scripts/check.sh                            # fast convention + template + integrity (~s)
SEED=42 python3 scripts/check_golden_baseline.py         # PASS (107/107) — baseline already clean
SEED=42 python3 scripts/check_goldens_clean.py           # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py           # PASS (35 inputs)
SEED=42 python3 run_all_verification.py                  # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended       # +18 drivers (~21 min)
SEED=42 python3 run_all_verification.py --full           # E042 n_sim=50 + 96-config grid (~15 min)
SEED=42 python3 run_all_verification.py --restore-only   # recover goldens if a run is interrupted
```

## Important files

- `AGENTS.md` — commands & conventions (source of truth)
- `ledger/RESEARCH_LEDGER.md` — validated strategies + E001–E784 history
- `ledger/PRIORITIZATION.md` — ranking procedure (v1.2.7)
- `ledger/golden_baseline.json` / `ledger/data_baseline.json` — SHA-256 pins (107 / 35)
- `ledger/HANDOFF.md` — durable handoff companion (repointed to this file)
- `scripts/check.sh`, `run_all_verification.py`, `src/batch_run.py`, `src/validate.py`

## Handoff Context

Created at the user's explicit request ("Leave a timestamped clear initial task message for the
next agentic work session in a durable handoff"). Re-verified live at HEAD `93bb82fb` on
2026-11-29T19:20:43Z. Supersedes `HANDOFF_2026-11-29T19-13-16Z_INITIAL_TASK.md` (E783). No
golden/data baseline re-pinned, no verification suite run, no verification output committed, no
new research performed, no commit made. Canonical symlinks repointed in place; no mirror dirs.

*This handoff is durable across sessions. It is bookkeeping, not the deliverable — the
deliverable is real work (deps → `--extended` verification → cleanup proposal).*