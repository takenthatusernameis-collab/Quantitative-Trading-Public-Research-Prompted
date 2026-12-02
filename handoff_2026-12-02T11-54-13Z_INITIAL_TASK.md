# Handoff — Agentic Work Session

**Timestamp:** 2026-12-02T13:53:59Z
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

---

## Project State

- **Research Phase:** Complete (E001–E043)
- **Validated Strategies:** Documented in `ledger/RESEARCH_LEDGER.md`
- **Current Baseline:** `experiments/*.json` are canonical artifacts (pinned SHA-256 in `ledger/golden_baseline.json`)

---

## Verification Commands (SEED=42)

| Command | Purpose | Duration |
|---------|---------|----------|
| `make check` | Convention robustness + template validation | ~seconds |
| `make verify-quick` | 8 drivers + batch_run + validate + E042 n_sim=2 | ~8 min |
| `make verify-extended` | Quick + 18 more drivers, structural match | ~21 min |
| `make verify-full` | E042 n_sim=50 + 96-config sensitivity grid | ~15 min |

**Critical:** Never leave a verification run half-finished. Use `--restore-only` to recover goldens if interrupted.

---

## Key Files to Know

- `AGENTS.md` — Project commands & conventions (this file)
- `ledger/RESEARCH_LEDGER.md` — Surviving validated strategies
- `ledger/golden_baseline.json` — SHA-256 pinned artifact fingerprints
- `ledger/data_baseline.json` — SHA-256 pinned data cache fingerprints
- `scripts/check.sh` — Fast pre-commit gate (runs py_compile + convention checks)
- `scripts/check_goldens_clean.py` — Detects working-tree vs HEAD drift
- `scripts/check_golden_baseline.py` — Detects committed baseline replacement
- `scripts/check_data_coverage.py` — Enforces cache coverage invariant

---

## Reproducibility Requirements

- **Seed:** Always `SEED=42` (walk-forward + placebo RNG)
- **Convention:** Close-to-close v1.2.3 primary; overnight decomposition reported alongside
- **Data:** Cached parquet in `data/` (gitignored except pinned vintages)
- **Offline Mode:** `QUANT_RESEARCH_OFFLINE=1` enforced during verification
- **Dependencies:** `pip install -r requirements.txt` (cvxpy/cvxopt optional)

---

## Optimizer Determinism (Ledger E049/E050)

- `src/portfolio_opt.py` validates on **problem constraints**, never solver exit status
- SLSQP status 8 ("Positive directional derivative") can occur at constrained optimum — do not gate on it
- E050 fix: exact KKT active-set enumeration as primary tangency solver (bit-reproducible)
- **Do not re-pin E041/E042** to silence tolerance violations — no violation remains

---

## Next Session Suggested Starting Points

1. Run `make check` to verify working tree integrity
2. Run `make verify-quick` for fast regression check
3. Review `ledger/RESEARCH_LEDGER.md` for surviving strategies
4. Check `experiments/*.json` for canonical artifacts

---

## Notes

- CI gate template at `.github/workflow-templates/verification-gate.yml` (maintainer must create via GitHub UI)
- No separate linter configured; use `python3 -m py_compile` on changed files
- Negative results recorded honestly (REJECTED / PARTIAL) with evidence