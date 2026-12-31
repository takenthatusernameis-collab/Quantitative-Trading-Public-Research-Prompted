# Agentic Work Session Handoff

**Created:** 2026-12-31T18:06:44Z
**Branch:** `main`
**Working tree:** clean (no uncommitted changes)
**Last commits:** `a4570ad2` … `021e0646` (chore: capture completed workflow run diagnostics / chore(kilo): checkpoint agent session)

## Project state

Independent reproducible quantitative-strategy research (2014–2026 US equities,
futures, macro). **Research phase complete (E001–E043).** Surviving validated
strategies are documented in `ledger/RESEARCH_LEDGER.md`. Canonical research
artifacts live under `experiments/*.json`.

## Immediate next task (initial task message)

No active feature/bug was assigned in this session. The next session should:

1. Pick up the next piece of work from the user (or from `ledger/RESEARCH_LEDGER.md`
   if continuing research), or run verification to confirm the baseline is intact.
2. Before running any verification suite, confirm no other run owns the snapshot:
   check `.verify_snapshot/ACTIVE.json`. If a prior run was killed, recover with:
   `SEED=42 python3 run_all_verification.py --restore-only`

## Key commands (use `SEED=42`)

- Fast check: `SEED=42 bash scripts/check.sh` (or `make check`)
- Quick verify: `SEED=42 python3 run_all_verification.py` (~8 min)
- Extended verify: `SEED=42 python3 run_all_verification.py --extended` (~21 min)
- Full verify: `SEED=42 python3 run_all_verification.py --full` (~15 min)
- Restore goldens after interrupted run: `SEED=42 python3 run_all_verification.py --restore-only`

## Baseline integrity (read AGENTS.md fully before touching experiments/)

- `experiments/*.json` are canonical artifacts; verification overwrites them then
  restores them. Never commit verification output; never leave a run half-finished.
- `scripts/check_goldens_clean.py` fails if a tracked artifact under `experiments/`
  differs from HEAD or a stale snapshot is pending.
- `scripts/check_golden_baseline.py` compares artifacts to the SHA-256 fingerprint
  in `ledger/golden_baseline.json`. Re-pinning requires
  `python3 scripts/check_golden_baseline.py --update` and a ledger entry.
- Offline mode: run drivers with `QUANT_RESEARCH_OFFLINE=1`; unpinned inputs fail
  hard. Add data inputs by committing the file and re-pinning with
  `python3 scripts/check_data_coverage.py --update`.

## Lint / typecheck

No separate linter. Run `python3 -m py_compile` on changed Python files.

## Notes for next session

- `cvxpy`/`cvxopt` optional; portfolio optimizer falls back to `scipy.optimize`.
- The CI workflow gate cannot be created by automated agents; a maintainer must
  create it via the GitHub UI from `.github/workflow-templates/verification-gate.yml`.

---

End of handoff. Next session: state your intended task, then begin.
