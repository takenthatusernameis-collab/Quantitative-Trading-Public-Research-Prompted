# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T11:04:34Z
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status

- **Research Phase**: Complete (Experiments E001–E043)
- **Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`
- **Canonical Artifacts**: `experiments/*.json` (golden baseline)

## Quick Verification Commands

```bash
# Fast convention-robustness check (~seconds, offline)
SEED=42 bash scripts/check.sh
# or
make check

# Quick full verification (~8 min; 8 experiment drivers)
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min; 26 drivers + structural match)
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full

# Convention robustness only (reads JSONs, no writes)
SEED=42 python3 verify_convention_robustness.py
# or
make verify
```

## Critical Integrity Notes

1. **Golden files** (`experiments/*.json`) are canonical research artifacts. Verification suite backs them up to `.verify_snapshot/` and restores after re-running. **Never leave a verification run half-finished**.

2. **Baseline integrity checks** (run via `scripts/check.sh`):
   - `check_goldens_clean.py`: Fails if tracked artifacts differ from HEAD or stale snapshot pending
   - `check_golden_baseline.py`: Compares artifacts with SHA-256 fingerprints in `ledger/golden_baseline.json`
   - `check_data_coverage.py`: Enforces cache coverage invariant (all data inputs pinned)

3. **Recovery**: If interrupted, run `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`

4. **Reproducibility**: Always use `SEED=42`. Close-to-close is v1.2.3 primary convention.

## Key Files to Reference

- `AGENTS.md` — Project commands & conventions (this file's source)
- `ledger/RESEARCH_LEDGER.md` — Surviving validated strategies
- `ledger/golden_baseline.json` — SHA-256 pinned artifact fingerprints
- `ledger/data_baseline.json` — SHA-256 pinned data cache fingerprints
- `data/vintages.json` — Pinned data vintage (2026-10-12)
- `data/fundamentals_vintages.json` — E029 fundamentals snapshot

## Next Session Guidance

Start with `make check` to verify baseline integrity before any experimental work. The research phase is complete; remaining work would be:
- Promoting surviving strategies to production
- Running confirmatory experiments for sensitivity-grid configs that cleared gates
- Documenting deployment-ready artifacts

---
*Generated automatically for durable handoff between agentic sessions.*