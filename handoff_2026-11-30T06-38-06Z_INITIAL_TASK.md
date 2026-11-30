# Agent Handoff — 2026-11-30T06:38:06Z

**Timestamp:** 2026-11-30T06:38:06Z
**Session:** Initial task message for next agentic work session
**Durable copy:** `handoff_2026-11-30T06-38-06Z_INITIAL_TASK.md` (root) and `.handoff/handoff_2026-11-30T06-38-06Z_INITIAL_TASK.md`

## State at handoff
- Branch: `main`, working tree clean (no source changes; only `__pycache__/*.pyc` caches differ, no untracked files).
- No active verification run: `.verify_snapshot/` does not exist (no `ACTIVE.json` pid marker).
- Research phase complete (E001–E043). Surviving strategies documented in `ledger/RESEARCH_LEDGER.md`.
- Last commits: `892c1953`, `14b99100`, `8f601ce6` (all `chore(kilo): checkpoint agent session`).

## Initial task for next session
Run the fast convention-robustness check to confirm nothing drifted since the last checkpoint:

```
SEED=42 bash scripts/check.sh
# or
make check
```

If `check.sh` passes, the session is clear to pick up new research work. If it reports a golden mismatch under `experiments/`, restore before continuing:

```
SEED=42 python3 run_all_verification.py --restore-only
# or
git checkout -- experiments/
```

## Key commands
- `SEED=42 python3 run_all_verification.py` — quick full verification (~8 min)
- `SEED=42 python3 run_all_verification.py --extended` — extended (~21 min)
- `SEED=42 python3 run_all_verification.py --full` — full (~15 min)
- `python3 -m py_compile <changed_file>` — lint/typecheck equivalent (no separate linter configured)

## Constraints
- Never commit verification output; restore goldens before committing (`experiments/*.json` are canonical baselines pinned in `ledger/golden_baseline.json`).
- `QUANT_RESEARCH_OFFLINE=1` is set during verification; every `data.download()` input must be pinned/cache-committed (`ledger/data_baseline.json`).
- Do not re-pin golden artifacts as a side effect of a run; re-pinning requires `python3 scripts/check_golden_baseline.py --update` and a ledger entry.
"