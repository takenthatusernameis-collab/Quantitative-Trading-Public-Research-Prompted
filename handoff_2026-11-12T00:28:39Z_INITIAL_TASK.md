# Agentic Handoff — Quantitative-Trading-Public-Research-Prompted

**Created:** 2026-12-25T21:14:45Z
**Session:** ses_d50f1a973ffeKOWV5cn2mcezHh (main agent, code)
**Branch:** `main`
**Working tree:** clean (no uncommitted changes)
**Last commits:** `658fa959`, `d13994fd`, `8097014d` — all `chore(kilo): checkpoint agent session`

## Project state

Research phase complete (E001–E043). Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`. Canonical research artifacts live in `experiments/*.json` and must never be modified by a verification run (they are backed up and restored by `run_all_verification.py`).

## Recommended next step (initial task)

Run the fast convention-robustness check + template validation to confirm nothing regressed:

```bash
SEED=42 bash scripts/check.sh
# or
make check
```

If that passes, proceed to quick full verification:

```bash
SEED=42 python3 run_all_verification.py
# or
make verify-quick
```

## Key commands & invariants (from AGENTS.md)

| Command | Purpose |
|---|---|
| `SEED=42 bash scripts/check.sh` | Fast convention check (~seconds, offline) |
| `SEED=42 python3 run_all_verification.py` | Quick full verification (~8 min) |
| `SEED=42 python3 run_all_verification.py --extended` | Extended (~21 min) |
| `SEED=42 python3 run_all_verification.py --full` | Full (~15 min, E042 n_sim=50 + sensitivity grid) |
| `SEED=42 python3 run_all_verification.py --skip-slow` | Skip slow batch/regression steps |
| `SEED=42 python3 run_all_verification.py --restore-only` | Recover goldens after interrupted run |
| `SEED=42 python3 scripts/check_data_coverage.py --update` | Re-pin a newly committed data input |

Critical invariants:
- Always use `SEED=42`.
- `QUANT_RESEARCH_OFFLINE=1` is set during verification; missing cache entries fail hard.
- Never commit verification output. If a run is interrupted, restore with `--restore-only` before committing.
- Replacing an `experiments/` artifact requires re-pinning via `scripts/check_golden_baseline.py --update` and recording in the ledger.
- Cache coverage is an enforced invariant: new data inputs must be committed and re-pinned.

## Lint / typecheck

No separate linter. Run `python3 -m py_compile` on changed Python files.

## Open questions / blockers

None. Tree is clean; no pending verification snapshot (`.verify_snapshot/` not active).

---

This handoff is durable. The next session should start by reading this file, then running `make check`.