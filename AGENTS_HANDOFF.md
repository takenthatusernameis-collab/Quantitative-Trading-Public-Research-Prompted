# Agentic Handoff — Initial Task

**Created:** 2026-12-17T20:14:45Z
**Branch/Commit:** main (git repo, clean tree)

## Context

Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Standing Command (first thing to run)

```bash
SEED=42 bash scripts/check.sh
```

Or:
```bash
make check
```

This runs the convention-robustness check + template validation (~seconds, offline). See AGENTS.md for full verification matrix (`verify-quick`, `verify-extended`, `verify-full`).

## Key Files

- `experiments/*.json` — canonical research artifacts (git-tracked; never modified by verification; restored after runs)
- `ledger/golden_baseline.json` — SHA-256 fingerprints of committed goldens
- `ledger/data_baseline.json` — SHA-256 fingerprints of pinned data caches
- `ledger/RESEARCH_LEDGER.md` — experiment dispositions (REJECTED / PARTIAL / promoted)
- `src/` — core library (batch_run.py, validate.py, portfolio_opt.py, data, fundamentals, etc.)
- `experiments/run_e0xx.py` — individual experiment drivers
- `scripts/check_goldens_clean.py`, `scripts/check_golden_baseline.py`, `scripts/check_data_coverage.py`
- `AGENTS.md` — full project conventions, reproducibility rules, CI notes

## Baseline Integrity Rules (read before touching experiments/)

- A verification run backs up `experiments/` then restores them — never leave the tree half-finished.
- If `scripts/check.sh` reports a golden mismatch, fix it **before** committing.
- Never re-pin goldens as a side effect of running verification; re-pinning requires `--update` and a ledger entry.
- Data coverage invariant: every `data.download()` call site must have a tracked cache file matching `ledger/data_baseline.json`; add inputs via `scripts/check_data_coverage.py --update`.

## Next Agentic Work Session Task

**Primary:** Run `SEED=42 bash scripts/check.sh` and confirm it passes. If it fails, diagnose and fix (do not commit verification output).

**Secondary (optional):** Review `ledger/RESEARCH_LEDGER.md` for any open REJECTED/PARTIAL experiments and consider whether a confirmatory run is warranted.

## Notes

- `cvxpy`/`cvxopt` optional; portfolio optimizer falls back to `scipy.optimize`.
- Run with `SEED=42` and `QUANT_RESEARCH_OFFLINE=1` for offline reproducibility.
- No separate linter configured; run `python3 -m py_compile` on changed Python files.
- CI workflow cannot be created by automated agents; see `VERIFICATION_GATE_TEMPLATE.md`.
