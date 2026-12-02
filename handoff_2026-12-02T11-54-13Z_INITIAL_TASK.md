# Agentic Work Session Handoff

**Timestamp**: 2026-12-02T14:52:56Z
**Session ID**: Initial handoff for next agentic session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

This is an independent reproducible quantitative-strategy research project on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043)**. Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Key Verification Commands

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
```

## Critical Baseline Integrity Notes

1. **`experiments/*.json` are canonical research artifacts** - The verification suite overwrites them while re-running drivers and restores them afterwards. A verification run must never be left half-finished.

2. **Backup location**: `.verify_snapshot/` (gitignored) with `ACTIVE.json` marker holding owning PID. A killed run stays recoverable.

3. **Recovery**: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`

4. **Golden baseline**: Pinned in `ledger/golden_baseline.json` - never re-pin as side effect of verification.

5. **Data cache**: Pinned vintages in `data/vintages.json` and `data/fundamentals_vintages.json`. Cache coverage is enforced invariant.

## Current State

- Research phase: **COMPLETE** (E001–E043)
- Verification suite: **Operational**
- All golden artifacts: **Committed and pinned**
- No active verification run in progress

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity
2. Run `SEED=42 python3 run_all_verification.py` for quick verification
3. Check `ledger/RESEARCH_LEDGER.md` for surviving validated strategies
4. Review `AGENTS.md` for full project conventions and commands

## Important Files

- `AGENTS.md` - Project commands & conventions
- `ledger/RESEARCH_LEDGER.md` - Validated strategies
- `ledger/golden_baseline.json` - Pinned artifact fingerprints
- `ledger/data_baseline.json` - Pinned data cache fingerprints
- `scripts/check.sh` - Fast convention-robustness check
- `run_all_verification.py` - Main verification suite