# Handoff — Agentic Work Session

**Timestamp**: 2026-12-07T02:18:59Z
**Session ID**: (auto-generated)
**Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

---

## Project Context

**Quantitative Trading Public Research** — Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

---

## Key Commands (from AGENTS.md)

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
#   or
make check

# Quick full verification (~8 min; 8 experiment drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py
#   or
make verify-quick

# Extended verification (~21 min; quick + 18 more committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended
#   or
make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
#   or
make verify-full
```

---

## Critical Integrity Notes (READ BEFORE RUNNING)

1. **Golden files**: `experiments/*.json` are canonical research artifacts. Verification overwrites them temporarily and restores after — **never leave a verification run half-finished**.

2. **Recovery**: If interrupted, run `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`.

3. **Baseline protection**: `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` (both in `scripts/check.sh`) guard against accidental baseline replacement. A commit capturing verification output silently replaces the canonical baseline — this has happened 3 times and been reverted. **Fix mismatches before committing.**

4. **Data cache coverage**: Enforced invariant. `scripts/check_data_coverage.py` requires every `data.download()` call site to have a committed, SHA-256-pinned cache file. Unpinned input = live download = non-reproducible.

5. **Optimizer determinacy**: `src/portfolio_opt.py` validates on problem constraints, not solver exit status. E050 fix (exact KKT active-set enumeration) made E041/E042 bit-reproducible. **Do not re-pin to silence tolerance violations** — re-pin only for deliberate code changes recorded in ledger first.

---

## Current State

- Research phase complete (E001–E043)
- Ledger at `ledger/RESEARCH_LEDGER.md` documents surviving strategies
- Verification suite passes (last confirmed 2026-11-23T05:17Z: all 18 extended drivers reproduce with 0 differences)
- No active experiments running

---

## Suggested Next Actions

- [ ] Run `make check` to verify baseline integrity
- [ ] Run `make verify-quick` for quick regression check
- [ ] Review `ledger/RESEARCH_LEDGER.md` for promotion candidates
- [ ] Consider new pre-registered experiments beyond E043

---

*This handoff was created automatically at session start. Update as work progresses.*