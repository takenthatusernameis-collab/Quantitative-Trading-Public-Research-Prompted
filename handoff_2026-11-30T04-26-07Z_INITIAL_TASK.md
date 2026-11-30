# Handoff — Next Agentic Work Session

**Timestamp:** 2026-11-30T04:27:08Z
**Session ID:** (auto-generated)
**Project:** Quantitative-Trading-Public-Research-Prompted

---

## Project State Summary

**Research Phase:** Complete (E001–E043)
**Validated Strategies:** Documented in `ledger/RESEARCH_LEDGER.md`
**Current Baseline:** Golden artifacts in `experiments/*.json` are canonical and pinned to `ledger/golden_baseline.json` (SHA-256 fingerprints)

---

## Quick Commands Reference

| Command | Purpose | Duration |
|---------|---------|----------|
| `SEED=42 make check` | Convention robustness + template validation | ~seconds |
| `SEED=42 make verify-quick` | 8 drivers + batch + validate + E042 (n_sim=2) | ~8 min |
| `SEED=42 make verify-extended` | +18 more drivers, structural match | ~21 min |
| `SEED=42 make verify-full` | E042 n_sim=50 + 96-config sensitivity grid | ~15 min |
| `SEED=42 make verify` | Convention only (reads JSONs, no writes) | ~seconds |

---

## Critical Guardrails (Must Read Before Running)

1. **Never leave a verification run half-finished** — it overwrites `experiments/*.json` and restores after. If killed, recover with:
   ```bash
   SEED=42 python3 run_all_verification.py --restore-only
   # or
   git checkout -- experiments/
   ```

2. **Golden baseline integrity:** `scripts/check_golden_baseline.py` compares `experiments/` against SHA-256 in `ledger/golden_baseline.json`. Never re-pin as side effect of verification — only deliberate code changes recorded in ledger warrant re-pin.

3. **Cache coverage is invariant:** `scripts/check_data_coverage.py` requires every `data.download()` call site to have a committed, SHA-256-pinned cache file. Offline mode (`QUANT_RESEARCH_OFFLINE=1`) fails hard on missing cache.

4. **Optimizer determinism (ledger E049/E050):** `src/portfolio_opt.py` validates on problem constraints, not solver exit status. Exact KKT active-set enumeration (E050 fix, commit `72dc947`) makes E041/E042 bit-reproducible. Do not re-pin to silence tolerance — no violation remains.

---

## Recommended Next Steps

- [ ] Run `SEED=42 make check` to verify convention robustness
- [ ] If clean, run `SEED=42 make verify-quick` for fast regression check
- [ ] Review `ledger/RESEARCH_LEDGER.md` for surviving strategies and promotion gates
- [ ] Consider extending sensitivity grids per multiple-testing discipline (reported, not gated)

---

## Key Files to Inspect

- `ledger/RESEARCH_LEDGER.md` — canonical experiment log with dispositions
- `ledger/golden_baseline.json` — SHA-256 pins for all `experiments/*.json`
- `ledger/data_baseline.json` — SHA-256 pins for all cached data files
- `scripts/check.sh` — consolidated pre-flight checks (run first)
- `run_all_verification.py` — main verification orchestrator

---

**Note:** This handoff is durable across sessions. Update it when project state changes materially.