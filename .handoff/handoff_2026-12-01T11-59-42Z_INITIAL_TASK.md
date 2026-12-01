# Agentic Work Session Handoff

**Timestamp**: 2026-12-01T11:59:42Z
**Session ID**: Initial handoff created for next agentic work session

## Project Context
Quantitative Trading Research Repository - Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data.

## Current State
- Research phase complete (E001–E043)
- Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`
- All experiments pre-registered with falsification expectations and promotion gates
- No pending code changes; working tree clean at session end

## Quick Commands for Next Session
```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full

# Recover goldens after an interrupted verification run
SEED=42 python3 run_all_verification.py --restore-only
```

## Key Files
- `AGENTS.md` - Project commands & conventions
- `ledger/RESEARCH_LEDGER.md` - Validated strategies
- `experiments/*.json` - Canonical research artifacts (golden files)
- `data/vintages.json` - Pinned data vintage (2026-10-12)
- `data/fundamentals_vintages.json` - E029 fundamentals snapshot
- `scripts/check_goldens_clean.py` - fails if `experiments/` differs from HEAD
- `scripts/check_golden_baseline.py` - compares artifacts vs pinned SHA-256
- `scripts/check_data_coverage.py` - enforces cache-coverage invariant

## Important Notes
- Always use `SEED=42` for reproducibility (walk-forward + placebo RNG)
- Golden files in `experiments/` are committed artifacts — verification overwrites and restores them; never leave a verification run half-finished
- Never commit verification output — restore with `--restore-only` if interrupted
- Cache coverage is an enforced invariant: missing cache entries fail hard under `QUANT_RESEARCH_OFFLINE=1`; add inputs via `scripts/check_data_coverage.py --update`
- `run_all_verification.py` self-recovers at startup and refuses to start while a live run owns `.verify_snapshot/`

## Baseline Integrity (read before running the suite)
- If `scripts/check.sh` reports a golden mismatch, fix it **before** committing — a checkpoint commit that captures verification output silently replaces the canonical baseline.
- Replacing an artifact requires re-pinning it (`python3 scripts/check_golden_baseline.py --update`), which puts the replacement in the diff.
- Do **not** re-pin E041/E042 to silence a tolerance violation — there is no remaining tolerance violation to silence (E050 exact-solver fix, commit `72dc947`, made them bit-reproducible).

## CI / Automation
- The intended CI gate (`.github/workflows/verification-gate.yml`) cannot be created by automated agents; the controller restores/cleans `.github/workflows/` at session checkpoints. A copyable template lives at `.github/workflow-templates/verification-gate.yml` (`VERIFICATION_GATE_TEMPLATE.md`); a maintainer must create the actual workflow via the GitHub UI.
