# Agentic Work Session Handoff

**Timestamp**: 2026-12-02T12:47:39Z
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

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
```

## Critical Baseline Integrity Notes

- `experiments/*.json` are canonical research artifacts
- Verification suite backs them up to `.verify_snapshot/` and restores after
- **Never leave a verification run half-finished** — use `--restore-only` to recover
- Golden baseline pinned in `ledger/golden_baseline.json` (SHA-256 fingerprints)
- Data cache coverage enforced via `scripts/check_data_coverage.py`
- `scripts/check_golden_baseline.py` compares tracked artifacts to pinned fingerprints

## Current State

- Repository is at a clean state ready for next work session
- All verification commands available and documented in AGENTS.md
- No active verification runs in progress (no stale `.verify_snapshot/ACTIVE.json`)
- `python3 -m py_compile` is the lint check for changed Python files

## Initial Task for Next Session

1. Read this handoff file (`handoff_2026-12-02T12-47-39Z_INITIAL_TASK.md`) to recover durable context
2. Run `SEED=42 bash scripts/check.sh` to verify environment integrity (fast, offline)
3. Check `ledger/RESEARCH_LEDGER.md` for current strategy statuses (REJECTED / PARTIAL / validated)
4. Review open issues or planned experiments before making changes
5. If making changes to core logic (`src/`), run `python3 -m py_compile` on changed files and consider `verify-quick`
6. Never commit verification output; if a verification run is interrupted, restore with `SEED=42 python3 run_all_verification.py --restore-only`

---
*This handoff was created automatically to provide durable context for the next agentic work session.*
