# Handoff: Initial Task for Next Agentic Work Session

**Timestamp:** 2026-11-29T23:18:47Z
**Session ID:** handoff_2026-11-29T23-18-47Z_INITIAL_TASK.md
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

---

## Project Context

This is an independent reproducible quantitative-strategy research repository covering 2014–2026 US equities, futures, and macro data. All experiments (E001–E043) are pre-registered with falsification expectations and promotion gates. Research phase is complete; surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

---

## Verification Commands (run with `SEED=42`)

| Command | Purpose | Duration |
|---------|---------|----------|
| `make check` / `bash scripts/check.sh` | Fast convention-robustness + template validation | ~seconds |
| `make verify` / `python3 verify_convention_robustness.py` | Convention robustness only (reads JSONs, no writes) | ~seconds |
| `make verify-quick` / `python3 run_all_verification.py` | Quick full verification (8 drivers + batch_run + validate + E042 n_sim=2) | ~8 min |
| `make verify-extended` / `python3 run_all_verification.py --extended` | Extended verification (26 drivers + structural match) | ~21 min |
| `make verify-full` / `python3 run_all_verification.py --full` | Full verification (E042 n_sim=50 + 96-config sensitivity grid) | ~15 min |

---

## Current State

- **Golden artifacts:** `experiments/*.json` are canonical baselines (pinned SHA-256 in `ledger/golden_baseline.json`)
- **Data cache:** Parquet in `data/` (gitignored except pinned 2026-10-12/2026-10-11 vintages)
- **E029 fundamentals:** Pinned in `data/fundamentals/` per `data/fundamentals_vintages.json` (offline-reproducible)
- **Dependencies:** `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)

---

## Key Integrity Rules

1. **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores after. If interrupted, run `python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
2. **Never commit verification output** — restore goldens before committing
3. **Golden baseline integrity:** `scripts/check_golden_baseline.py` compares tracked artifacts to pinned SHA-256. Re-pinning requires deliberate ledger entry first
4. **Cache coverage invariant:** `scripts/check_data_coverage.py` enforces all driver download sites have pinned cache files matching `ledger/data_baseline.json`

---

## Suggested Next Steps for New Session

1. **Run fast check:** `SEED=42 make check` — validates conventions, templates, golden cleanliness, data coverage, optimizer determinism
2. **Run quick verification:** `SEED=42 make verify-quick` — re-executes 8 core drivers, compares to goldens
3. **Review ledger:** `ledger/RESEARCH_LEDGER.md` — documents all E001–E043 outcomes (REJECTED/PARTIAL/VALIDATED)
4. **Check for drift:** Extended drivers (E011, E013, E015–E022, E025, E026, E028–E030, E034, E036, E041) currently show 0 differences at numeric_tol=1e-4

---

## Notable Ledger Entries

- **E029:** Offline-reproducible since 2026-10-20 (fundamentals pinned)
- **E030:** Reproduces with 0 differences since 2026-10-20 (16-ETF panel committed)
- **E041/E042:** Ill-conditioned QP fixed by E050 exact active-set enumeration (commit 72dc947) — now bit-reproducible
- **E042:** Min-var confirmatory (PARTIAL) — lead artifact in quick verification
- **E025/E041:** Cointegration stat-arb / Market-neutral portfolio — both REJECTED

---

## Environment

- **Python:** 3.x (see `requirements.txt`)
- **OS:** Linux
- **Git repo:** Yes (clean working tree expected before verification)
- **Offline mode:** Set `QUANT_RESEARCH_OFFLINE=1` to enforce cache-only execution

---

## Quick Reference Files

- `AGENTS.md` — Project commands & conventions (this file's source)
- `ledger/RESEARCH_LEDGER.md` — Experiment dispositions & evidence
- `ledger/golden_baseline.json` — SHA-256 pins for `experiments/*.json`
- `ledger/data_baseline.json` — SHA-256 pins for `data/` cache files
- `data/vintages.json` — Pinned data vintage (2026-10-12)
- `data/fundamentals_vintages.json` — Pinned fundamentals vintage
- `scripts/check.sh` — Aggregated fast checks (run first)
- `run_all_verification.py` — Main verification orchestrator
- `verify_convention_robustness.py` — Convention-only check

---

**Next session should start with `SEED=42 make check` to validate environment integrity before any verification run.**