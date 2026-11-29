# Handoff — 2026-11-29T20:16:39Z

## Session Context
- **Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
- **Phase**: Research complete (E001–E043). Surviving strategies documented in `ledger/RESEARCH_LEDGER.md`
- **Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State
- No active verification run in progress (checked `.verify_snapshot/` — no `ACTIVE.json` marker)
- Golden artifacts in `experiments/*.json` are at HEAD baseline
- Last verification: see `ledger/golden_baseline.json` for pinned SHA-256 fingerprints

## Quick Commands
```bash
# Convention robustness only (fast, offline)
SEED=42 make check

# Quick verification (~8 min)
SEED=42 make verify-quick

# Extended verification (~21 min, structural match)
SEED=42 make verify-extended

# Full verification (~15 min, E042 n_sim=50 + 96-config grid)
SEED=42 make verify-full

# Restore goldens if interrupted
SEED=42 python3 run_all_verification.py --restore-only
```

## Key Invariants (from AGENTS.md)
- **Seed**: Always `SEED=42` for reproducibility
- **Convention**: Close-to-close v1.2.3 primary; overnight reported alongside
- **Cache**: Pinned vintages in `data/vintages.json` (2026-10-12) and `data/fundamentals_vintages.json` (E029)
- **Golden integrity**: `scripts/check_goldens_clean.py` + `scripts/check_golden_baseline.py` guard against drift
- **No network during verification**: `QUANT_RESEARCH_OFFLINE=1` enforced

## Open Items / Next Steps
- None pending — research phase complete. Next work would be promotion of validated strategies or new pre-registered experiments.

## References
- `AGENTS.md` — full project commands & conventions
- `ledger/RESEARCH_LEDGER.md` — experiment dispositions (E001–E043)
- `ledger/golden_baseline.json` — pinned artifact fingerprints
- `ledger/data_baseline.json` — pinned data cache fingerprints
- `.github/workflow-templates/verification-gate.yml` — CI template (maintainer must create via GitHub UI)

## Clear Initial Task for Next Agentic Work Session
Leave a timestamped clear initial task message for the next agentic work session in a durable handoff (this file). Follow the established pattern: write `handoff_<UTC-TIMESTAMP>Z_INITIAL_TASK.md` at repo root, mirror byte-identically into `handoff/`, `HANDOFFS/`, `.handoff/`, `.kilo/`, `.kilo/handoff/`, then run `python3 scripts/repoint_handoff.py <file>` and `python3 scripts/repair_broken_handoff.py <file>` if needed. Do not invent research tasks; await explicit user direction; do not run verification or modify baselines unprompted; do not commit unless explicitly asked.

*Created 2026-11-29T20:16:39Z for durable handoff to the next agentic work session.*
" filePath">
/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted/handoff_2026-11-29T20-16-39Z_INITIAL_TASK.md