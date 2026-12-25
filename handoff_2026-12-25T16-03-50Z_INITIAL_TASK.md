# Agentic Work Session Handoff

**Timestamp**: 2026-12-25T16:03:50Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

## Project State

- **Research Phase**: Complete (E001–E043)
- **Surviving Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`
- **Golden Artifacts**: `experiments/*.json` (canonical baseline, pinned by SHA-256 in `ledger/golden_baseline.json`)
- **Working tree**: Clean apart from this handoff file

## Initial Task for Next Session

Run the fast convention-robustness + golden-integrity check to confirm the baseline is intact before any work:

```bash
SEED=42 bash scripts/check.sh
# or
make check
```

This is a prerequisite gate — do not proceed to experiment runs until `check.sh` passes.

## Verification Commands

```bash
SEED=42 bash scripts/check.sh                 # fast (~seconds)
SEED=42 python3 run_all_verification.py       # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended  # ~21 min
SEED=42 python3 run_all_verification.py --full      # ~15 min
```

## Key Invariants

1. Never leave verification half-finished — recover via `run_all_verification.py --restore-only` or `git checkout -- experiments/`
2. Seed: always `SEED=42`
3. Data: cached parquet in `data/`; coverage enforced by `scripts/check_data_coverage.py`
4. Convention: close-to-close primary; overnight decomposition reported alongside
5. Golden baseline integrity: never re-pin as side effect of verification

## Files to Know

- `AGENTS.md`
- `ledger/RESEARCH_LEDGER.md`
- `ledger/golden_baseline.json`
- `scripts/check.sh`
- `run_all_verification.py`
