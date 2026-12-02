# Agentic Work Session Handoff

**Timestamp**: 2026-12-02T12:45:12Z
**Session ID**: Initial handoff created for next agentic session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates.

**Research Phase**: Complete (E001–E043)
**Surviving Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`

## Key Verification Commands

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py --skip-slow

# Extended verification (~21 min; structural match)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
```

## Critical Baseline Integrity Notes

- `experiments/*.json` are canonical research artifacts
- Verification suite backs them up to `.verify_snapshot/` and restores after
- **Never leave a verification run half-finished** — use `--restore-only` to recover
- Golden baseline pinned in `ledger/golden_baseline.json` (SHA-256 fingerprints)
- Data cache coverage enforced via `scripts/check_data_coverage.py`

## Current State

- Repository state verified via AGENTS.md conventions
- All verification commands available and documented
- No active verification runs in progress (no stale `.verify_snapshot/ACTIVE.json`)

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy statuses
3. Review any open issues or planned experiments
4. Consider running `verify-quick` if making changes to core logic
5. Use `SEED=42` for all reproducibility-dependent runs

---

*This handoff was created automatically to provide durable context for the next agentic work session.*
