# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T19:12:17Z
**Session ID**: Initial task message for the next agentic work session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## TL;DR — read this first

The one real, previously-outstanding defect (broken golden baseline, ledger E777–E782) is
**RESOLVED at HEAD `57d60e50`**. Do NOT manufacture another handoff refresh as a substitute
for real work. This project is in the **E652–E783 runaway handoff-refresh loop**: 9,799 of
10,344 git-tracked files (~94.7%) are `handoff`-named artifacts. The single most valuable
thing the next session can do is **real work or a cleanup proposal — not another refresh**.

## Verified state (2026-11-29T19:12:17Z)

- HEAD `57d60e50` == `origin/main` (`0 0`); working tree clean for `experiments/`/`data/`/`ledger/`.
- `.verify_snapshot/` and `.verify_reports/` absent (no interrupted verification run).
- `SEED=42 python3 scripts/check_golden_baseline.py` → **PASS: ALL 107 PINNED GOLDEN ARTIFACTS MATCH**.
- `SEED=42 python3 scripts/check_goldens_clean.py` → **PASS: COMMITTED GOLDENS MATCH HEAD**.
- `git diff --name-only c5038332 HEAD -- experiments/` → **empty** (the 5 previously-drifted
  artifacts — `cointegration_large_liquid`, `dollar_neutral_lowbeta_large_liquid`,
  `e037_portfolio`, `e042_lead_config_confirmatory`, `pairs_large_liquid` — are restored).
- `SEED=42 python3 scripts/check_data_coverage.py` → **PASS (35 pinned inputs present/tracked/unchanged)**.
- **Environment gap**: `numpy`/`pandas` NOT importable (`ModuleNotFoundError`). Run
  `pip install -r requirements.txt` before any verification.

## Prioritized real-work task list (do these, in order)

1. **Provision deps**: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow,
   statsmodels, yfinance). Nothing else can run until this is done.
2. **Confirm reproducibility end-to-end**: `SEED=42 python3 run_all_verification.py --extended`
   (~21 min). Expect 0 differences on all 18 extended drivers (E050 exact-solver fix keeps
   E041/E042 bit-reproducible). Do NOT re-pin goldens to silence any drift.
3. **Confirm the E041/E042 tangency-QP drift stays closed** without re-pinning (ledger E049/E050).
   A 1-ulp input perturbation still moves `min_var` ~1e-05 in principle; the exact active-set
   enumeration has no build-dependent branch, so artifacts must stay bit-reproducible.
4. **Propose (do NOT execute) a handoff-file cleanup.** The tree is ~94.7% handoff artifacts.
   Draft a plan (e.g. collapse to `ledger/HANDOFF.md` + one dated file + canonical aliases;
   `git rm` the rest) and surface it for explicit maintainer approval. Do not delete in-session.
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
SEED=42 bash scripts/check.sh                       # fast convention + template + integrity (~s)
SEED=42 python3 run_all_verification.py             # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended  # +18 drivers (~21 min)
SEED=42 python3 run_all_verification.py --full       # E042 n_sim=50 + 96-config grid (~15 min)
```

## Important files

- `AGENTS.md` — commands & conventions (source of truth)
- `ledger/RESEARCH_LEDGER.md` — validated strategies + E001–E783 history
- `ledger/PRIORITIZATION.md` — ranking procedure (v1.2.7)
- `ledger/golden_baseline.json` / `ledger/data_baseline.json` — SHA-256 pins
- `ledger/HANDOFF.md` — durable handoff (this file's durable companion)
- `scripts/check.sh`, `run_all_verification.py`, `src/batch_run.py`, `src/validate.py`

---
*This handoff is durable across sessions. It is bookkeeping, not the deliverable — the
deliverable is real work (deps → `--extended` verification → cleanup proposal).*