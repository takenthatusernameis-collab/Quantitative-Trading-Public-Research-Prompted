# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-02T13:57:17Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `9fa02fba34cbfe1e9a760c2f090c94063ba0fe61` (`chore(kilo): checkpoint agent session`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger and prior handoffs document a **runaway handoff-refresh loop**: the
same "leave a timestamped handoff" request has repeatedly been answered by
writing *another* handoff instead of doing work. Evidence, first-hand:

- Many handoffs already exist for **2026-12-02** (11:54:13Z, 12:49:53Z,
  12:54:24Z, 12:55:20Z, 13:49:22Z, and now this one).
- HEAD advanced `d0cd9fb1` → `9fa02fba` with **no research change** — pure
  checkpoint churn.

**This session broke the loop by doing the real work first** (see below), then
writing this single durable record. The next session should **NOT** manufacture
another refresh. Do the real work, then stop.

## What THIS session actually did (verified live, 2026-12-02T13:57:17Z)

1. **Provisioned dependencies** — `pip install -r requirements.txt` succeeded.
   Installed numpy 2.5.4, pandas 3.0.6, scipy 1.18.1, pyarrow 26.0.0,
   statsmodels 0.15.0, yfinance 1.7.0 (+ transitive deps).
   `python3 -c "import numpy, pandas, scipy, pyarrow, statsmodels"` → **imports OK**.
   The prior single concrete blocker (missing numpy) is **resolved**.
2. **Ran the fast offline guard** — `SEED=42 bash scripts/check.sh` →
   **=== All checks passed ===** (all 26 experiment drivers import cleanly;
   golden-baseline / goldens-clean / data-coverage / json-artifact guards pass).
3. **Confirmed clean state** — no `.verify_snapshot/` and no `.verify_reports/`
   (no interrupted or live verification run; nothing to recover). `experiments/`,
   `data/`, `ledger/` are unmodified. The only `git status` entries are tracked
   `*.pyc` bytecode files recompiled by running the checks — **bytecode noise,
   not to be committed**.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change
gates/outcomes, modify canonical artifacts, or commit unprompted.**

The repo is now in a clean, dependency-provisioned, guard-passing state. The
only remaining *optional* real work (run **only if the user explicitly asks**):

1. **Extended reproduction** — `SEED=42 python3 run_all_verification.py --extended`
   (≈21 min) and confirm all 18 extended drivers reproduce with 0 differences
   (numeric_tol=1e-4). This overwrites `experiments/` while running and restores
   the goldens afterward; never leave it half-finished (recover with
   `--restore-only`).
2. **Report status to the user and stop.** Do **not** write another handoff as a
   side effect.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output
  or leave a run half-finished. Recover with `--restore-only` (or
  `git checkout <pinned-commit> -- experiments/<file>`; the pinned commit is the
  last one whose SHA-256 matches `ledger/golden_baseline.json`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention
  (overnight reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`,
  run `check_golden_baseline.py --update`, overwrite goldens, create
  `.github/workflows/` CI gates, or commit — unless the user explicitly asks.
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Closed — **do not reopen**: E049/E050 optimizer
  determinism and E041/E042 ill-conditioned-QP residual drift. Do **not**
  re-pin E041/E042 to silence drift — there is no remaining tolerance violation.

## Verification Commands (only if explicitly requested)

```bash
# deps already installed this session; re-run only if needed:
pip install -r requirements.txt
SEED=42 bash scripts/check.sh                        # fast offline guards (PASSED)
SEED=42 python3 scripts/check_golden_baseline.py     # pinned artifacts
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # pinned inputs
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py      # reads JSONs, no writes
SEED=42 python3 run_all_verification.py --extended   # ~21 min, restores goldens
```

## Handoff Provenance

- **Supersedes:** `handoff_2026-12-02T13-49-22Z_INITIAL_TASK.md` (and the earlier
  2026-12-02 handoffs listed above).
- **Durable copies:** this timestamped file in the repo root, `handoff/`, and
  `.kilo/handoff/`. Concurrent agent sessions may repoint
  `handoff_CURRENT.md` / `handoff_LATEST.md`; this timestamped file is the
  durable record.
- This session installed dependencies and ran the fast guard (both safe, no
  repo source/artifact changes) but did **not** touch the ledger, modify any
  artifact, run the full verification, or commit.

(End of file)