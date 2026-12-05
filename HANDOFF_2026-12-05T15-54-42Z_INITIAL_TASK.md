# Handoff — Initial Task

**Created:** 2026-12-05T15:54:42Z
**Session:** agentic work handoff
**Working tree:** clean (`git status --short` empty)
**Last commit:** 29073199 chore(kilo): checkpoint agent session

## Next task (initial)

Run the fast convention-robustness check to confirm the baseline is intact:

```bash
SEED=42 bash scripts/check.sh
```

If that passes, run the quick verification suite:

```bash
SEED=42 python3 run_all_verification.py
```

## Notes

- `experiments/*.json` are the canonical golden artifacts; a verification run overwrites then restores them. Never leave a verification run half-finished. If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`).
- Research phase complete (E001–E043); surviving strategies documented in `ledger/RESEARCH_LEDGER.md`.
- No uncommitted changes. Do not commit unless explicitly asked.
- `data/` cache inputs are pinned; run with `QUANT_RESEARCH_OFFLINE=1` to avoid live downloads.
