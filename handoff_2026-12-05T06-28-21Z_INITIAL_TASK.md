# Durable Handoff — Quantitative-Trading-Public-Research-Prompted

**Created:** 2026-12-05T06:30:20Z
**Session:** initial task message for the next agentic work session
**Current handoff:** handoff_2026-12-05T06-30-20Z_INITIAL_TASK.md
**Working tree:** clean (`git status --short` empty). Verify before starting.

## Standing task

Continue supporting the reproducible quantitative-strategy research repo. Canonical commands (per AGENTS.md):

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min; 8 drivers in the 5a block)
SEED=42 python3 run_all_verification.py
#   or
make verify-quick

# Extended verification (~21 min; +18 committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
```

## Critical invariants (read AGENTS.md fully before acting)

- `experiments/*.json` are committed golden artifacts. Verification backs them up, re-runs drivers, restores them — **never leave a verification run half-finished**. If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`).
- Never commit verification output into `experiments/`.
- `scripts/check.sh` runs `check_goldens_clean.py` and `check_golden_baseline.py`; fix any golden mismatch before committing.
- Cache coverage enforced: every `data.download()` call site must resolve to a git-tracked cache file pinned in `ledger/data_baseline.json`. Suite runs with `QUANT_RESEARCH_OFFLINE=1`.
- Seed: always `SEED=42`.
- Research phase complete (E001–E043); surviving strategies in `ledger/RESEARCH_LEDGER.md`.

## Suggested next steps for the next session

1. Run `SEED=42 bash scripts/check.sh` and confirm green.
2. If green, run `SEED=42 python3 run_all_verification.py --verify-quick` (or `--extended`).
3. Address any failures; restore goldens if a run is interrupted.
4. If a code change is requested: follow conventions (no new comments, mimic existing style), run `python3 -m py_compile` on changed files, do **not** commit unless explicitly asked.
