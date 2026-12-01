# Handoff — Agentic Work Session

**Timestamp:** 2026-12-01T01:32:41Z
**Workspace:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

---

## Current State

- **Research phase:** Complete (E001–E043 executed)
- **Surviving strategies:** Documented in `ledger/RESEARCH_LEDGER.md`
- **Golden artifacts:** `experiments/*.json` (canonical, committed)
- **Data vintage:** 2026-10-12 (pinned in `data/vintages.json`), 2026-10-11 (committed for E026/E028/E029/E030/E034/E036/E037)
- **E029 fundamentals:** Pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`

---

## Verification Commands (SEED=42)

| Command | Duration | Scope |
|---------|----------|-------|
| `make check` / `bash scripts/check.sh` | ~seconds | Convention robustness + template validation (offline) |
| `make verify` / `python3 verify_convention_robustness.py` | ~seconds | Convention only (reads JSONs, no writes) |
| `make verify-quick` / `python3 run_all_verification.py` | ~8 min | 8 drivers + batch_run + validate + E042 n_sim=2 |
| `make verify-extended` / `python3 run_all_verification.py --extended` | ~21 min | Quick + 18 more drivers, structural match |
| `make verify-full` / `python3 run_all_verification.py --full` | ~15 min | E042 n_sim=50 + 96-config sensitivity grid |
| `python3 run_all_verification.py --skip-slow` | ~fast | Convention only, skip batch/regression |
| `python3 run_all_verification.py --restore-only` | ~fast | Recover goldens after interrupted run |

---

## Critical Integrity Rules

1. **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores after. If killed, recover with `--restore-only` or `git checkout -- experiments/`.
2. **Golden baseline is pinned** in `ledger/golden_baseline.json` (SHA-256). `scripts/check_golden_baseline.py` enforces this.
3. **Data coverage is enforced** — `scripts/check_data_coverage.py` requires every `data.download()` call site to have a committed, SHA-256-pinned cache file.
4. **Do not re-pin to silence tolerance violations** — only re-pin for deliberate code changes recorded in the ledger (E050 precedent).
5. **Offline reproducibility** — `QUANT_RESEARCH_OFFLINE=1` during verification; missing cache = hard fail.

---

## Key Files to Know

| File | Purpose |
|------|---------|
| `ledger/RESEARCH_LEDGER.md` | Experiment log, decisions, falsification expectations |
| `ledger/golden_baseline.json` | SHA-256 pins for all `experiments/*.json` |
| `ledger/data_baseline.json` | SHA-256 pins for all cached data files |
| `data/vintages.json` | Pinned data vintage (2026-10-12) |
| `data/fundamentals_vintages.json` | E029 fundamentals snapshot pin |
| `src/portfolio_opt.py` | Optimizer (exact KKT active-set, bit-reproducible) |
| `tests/test_portfolio_opt.py` | Validates solver on constraints, not exit status |
| `scripts/check.sh` | First-class gate: py_compile + convention + golden clean + golden baseline + data coverage |

---

## Next Steps (Suggested)

- Run `make check` to verify working tree integrity
- Run `make verify-quick` for fast full verification
- Review `ledger/RESEARCH_LEDGER.md` for surviving strategies and open questions
- If modifying code: run `python3 -m py_compile` on changed files

---

*This handoff is durable — commit it or keep it in the workspace for the next session.*