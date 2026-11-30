# Handoff — Next Agentic Work Session

**Timestamp:** 2026-11-30T05:31:16Z
**Session ID:** (current)
**Working Directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

---

## Initial Task for Next Session

Run `SEED=42 bash scripts/check.sh` (or `make check`) to confirm baseline integrity before any further work. If it passes, proceed with `SEED=42 python3 run_all_verification.py` (quick tier) for regression verification. Do not modify `experiments/*.json` or re-pin `ledger/golden_baseline.json` as a side effect of verification.

## Project State Summary

**Repository:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
**Research Phase:** Complete (E001–E043)
**Validated Strategies:** Documented in `ledger/RESEARCH_LEDGER.md`

## Verification Suite Status

| Command | Duration | Purpose |
|---------|----------|---------|
| `make check` / `SEED=42 bash scripts/check.sh` | ~seconds | Fast convention-robustness + template validation (offline) |
| `make verify-quick` / `SEED=42 python3 run_all_verification.py` | ~8 min | Quick full verification (8 drivers + batch_run + validate + E042 n_sim=2) |
| `make verify-extended` / `SEED=42 python3 run_all_verification.py --extended` | ~21 min | Extended (quick + 18 more drivers, structural match) |
| `make verify-full` / `SEED=42 python3 run_all_verification.py --full` | ~15 min | Full (E042 n_sim=50 + 96-config sensitivity grid) |

**Last Known Good:** All 18 extended drivers reproduce with 0 differences (measured 2026-11-23T05:17Z, numpy 2.5.4, scipy 1.18.1)

## Critical Integrity Rules (read before running)

1. **Golden files (`experiments/*.json`)** are canonical artifacts. Verification overwrites them temporarily and restores after. **Never leave a verification run half-finished.**
2. **Recovery:** `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
3. **Golden baseline pinned in `ledger/golden_baseline.json`** — `scripts/check_golden_baseline.py` enforces SHA-256 match. Never re-pin as side effect of verification.
4. **Cache coverage enforced:** `scripts/check_data_coverage.py` requires every `data.download()` call site to have a committed, SHA-pinned cache file. Unpinned = hard fail under `QUANT_RESEARCH_OFFLINE=1`.
5. **Optimizer determinism:** `src/portfolio_opt.py` validates on problem constraints, not solver exit status (E049/E050 fix). E050 exact active-set enumeration makes E041/E042 bit-reproducible.

## Key Files to Know

- `AGENTS.md` — Project commands, conventions, reproducibility rules (this file's source of truth)
- `ledger/RESEARCH_LEDGER.md` — Experiment dispositions (ACCEPTED/REJECTED/PARTIAL) with evidence
- `ledger/golden_baseline.json` — SHA-256 fingerprints of canonical experiment outputs
- `ledger/data_baseline.json` — SHA-256 fingerprints of pinned data caches
- `data/vintages.json` — 2026-10-12 vintage pin
- `data/fundamentals_vintages.json` — E029 fundamentals pin (offline reproducible since 2026-10-20)
- `src/portfolio_opt.py` — Tangency/min-var optimizer with exact KKT active-set enumeration
- `tests/test_portfolio_opt.py` — Validates optimizer on constraints, not solver status

## Current Session Context

No active verification run detected. Working tree clean relative to HEAD (verify with `git status`).

## Suggested Next Steps

1. Run `make check` to confirm baseline integrity
2. Run `make verify-quick` for quick regression check
3. If extending research: pre-register new experiment per conventions, add driver to `experiments/`, update ledger

---

*This handoff was created automatically. Update or replace as needed for the next session.*
