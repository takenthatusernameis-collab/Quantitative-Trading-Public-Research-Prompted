# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T19:19:00Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `033be3a0` == `origin/main` (clean, 0 ahead/behind).
**Working tree:** `experiments/`, `ledger/`, `data/` all clean vs HEAD (no diff). Only ignored `src/__pycache__/cache_keys.cpython-312.pyc` shows modified. No `.verify_snapshot/` / `.verify_reports/` — no live or interrupted verification run.
**Supersedes:** `HANDOFF_2026-11-29T19-17-34Z_INITIAL_TASK.md` (that file references stale HEAD `291a2afa`; real HEAD is `033be3a0`).

## TL;DR — read this first

The golden baseline appears clean at HEAD `033be3a0` (experiments/ledger/data match HEAD). Do **not** re-pin, do **not** recover, do **not** overwrite goldens, do **not** commit verification output. This project is in a handoff-refresh loop (~9,801 tracked `handoff`-named files). The single most valuable thing the next session can do is **real work or a cleanup proposal — not another refresh**. This file is bookkeeping, not the deliverable.

## Verified state (cheap, live, 2026-11-29T19:19:00Z)

- HEAD `033be3a0` == `origin/main`; tree clean for `experiments/`/`data/`/`ledger/`.
- `.verify_snapshot/` and `.verify_reports/` absent (no interrupted verification run).
- `git diff --name-only HEAD -- experiments/ ledger/ data/` → empty.
- **Environment gap**: `numpy`/`pandas` NOT importable (`ModuleNotFoundError`). Run `python3 -m pip install -r requirements.txt` before any driver, `scripts/check.sh`, or the verification suite.
- Not yet re-verified: `scripts/check_golden_baseline.py`, `scripts/check_goldens_clean.py`, `scripts/check_data_coverage.py`, `run_all_verification.py` (require numpy/pandas).

## Prioritized real-work task list (do these, in order)

1. **Provision deps**: `python3 -m pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance). Nothing else can run until this is done.
2. **Confirm baseline integrity**: `SEED=42 python3 scripts/check_golden_baseline.py` and `SEED=42 python3 scripts/check_goldens_clean.py` and `SEED=42 python3 scripts/check_data_coverage.py`.
3. **Confirm reproducibility end-to-end**: `SEED=42 python3 run_all_verification.py --extended` (~21 min). Expect 0 differences on all 18 extended drivers. Do **not** re-pin goldens to silence drift.
4. **Propose (do NOT execute) a handoff-file cleanup.** The tree is ~94.7% handoff artifacts. Draft a plan (collapse to `ledger/HANDOFF.md` + one dated file + canonical aliases; `git rm` the rest) and surface for explicit maintainer approval. Do not delete in-session.
5. Only after 1–4: pick the next genuinely-untested candidate via `ledger/PRIORITIZATION.md` (v1.2.7) and pre-register a falsifiable experiment. Do not re-run closed lines (market-neutral total portfolio is CLOSED per E042; variance-risk-premium is DATA-INFEASIBLE).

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
SEED=42 python3 scripts/check_golden_baseline.py         # baseline integrity (107 pins)
SEED=42 python3 scripts/check_goldens_clean.py           # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py           # pinned inputs present/tracked
SEED=42 python3 run_all_verification.py                  # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended       # +18 drivers (~21 min)
SEED=42 python3 run_all_verification.py --full           # E042 n_sim=50 + 96-config grid (~15 min)
SEED=42 python3 run_all_verification.py --restore-only   # recover goldens if a run is interrupted
```

## Important files

- `AGENTS.md` — commands & conventions (source of truth)
- `ledger/RESEARCH_LEDGER.md` — validated strategies + history
- `ledger/PRIORITIZATION.md` — ranking procedure (v1.2.7)
- `ledger/golden_baseline.json` / `ledger/data_baseline.json` — SHA-256 pins
- `ledger/HANDOFF.md` — durable handoff companion
- `scripts/check.sh`, `run_all_verification.py`, `src/batch_run.py`, `src/validate.py`

## Handoff Context

Created at the user's explicit request ("Leave a timestamped clear initial task message for the next agentic work session in a durable handoff"). Re-verified cheap state at HEAD `033be3a0` on 2026-11-29T19:19:00Z. Supersedes `HANDOFF_2026-11-29T19-17-34Z_INITIAL_TASK.md` (stale HEAD `291a2afa`). No golden/data baseline re-pinned, no verification suite run, no verification output committed, no new research performed, no commit made.

*This handoff is durable across sessions. It is bookkeeping, not the deliverable — the deliverable is real work (deps → baseline checks → `--extended` verification → cleanup proposal).*
