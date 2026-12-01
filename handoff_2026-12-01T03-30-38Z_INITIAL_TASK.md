# Agentic Work Session Handoff

**Created:** 2026-12-01T13:02:31Z
**Repo:** Quantitative-Trading-Public-Research-Prompted
**Working directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Current state

- Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.
- Git repo is clean (no uncommitted changes observed at handoff time — verify with `git status`).
- No active task scope assigned to the next session; nothing blocked.

## Immediate next task

Run the convention-robustness check + template validation (fast, offline):

```bash
SEED=42 bash scripts/check.sh
# or
make check
```

If green, proceed to quick full verification:

```bash
SEED=42 python3 run_all_verification.py
# or
make verify-quick
```

## Key conventions to follow (from AGENTS.md)

- `experiments/*.json` are canonical research artifacts — the verification suite overwrites them while re-running drivers and restores them afterwards. Never commit driver output; restore before committing (`run_all_verification.py --restore-only` or `git checkout -- experiments/`).
- Always use `SEED=42`.
- Drivers run offline via `QUANT_RESEARCH_OFFLINE=1`; missing cache entries fail hard.
- No separate linter configured; run `python3 -m py_compile` on changed files.
- Do NOT add comments to code unless asked.
- Keep responses concise; no conversational filler.

## Where to find more

- `AGENTS.md` — full project commands, reproducibility rules, baseline integrity.
- `scripts/check.sh` — convention-robustness check entrypoint.
- `experiments/*.json` — committed golden artifacts.
- `ledger/RESEARCH_LEDGER.md` — validated strategies and decisions.
