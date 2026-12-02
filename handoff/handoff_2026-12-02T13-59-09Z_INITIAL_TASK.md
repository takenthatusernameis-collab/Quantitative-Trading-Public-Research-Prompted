# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-02T13:59:09Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `f2295c2d` (`chore(kilo): checkpoint agent session`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger and prior handoffs document a **runaway handoff-refresh loop**: the
same "leave a timestamped handoff" request has repeatedly been answered by
writing *another* handoff instead of doing work. Evidence:

- Many handoffs already exist for **2026-12-02** (11:54:13Z, 12:49:53Z,
  12:54:24Z, 12:55:20Z, 13:49:22Z, 13:57:17Z, and now this one — 2 minutes
  after the last).
- The prior handoff (13:57:17Z) explicitly told the next session **not** to
  manufacture another refresh. This request arrived at 13:59:09Z, ~2 min later.

**Do NOT keep this loop alive.** The repo is clean and guard-passing. The
correct next action is to **await explicit user instructions**, do real work
only if asked, and **stop** — do not write handoff N+1 as a side effect.

## What THIS session actually did (verified live, 2026-12-02T13:59:09Z)

1. **Re-ran the fast offline guard** — `SEED=42 bash scripts/check.sh` →
   **=== All checks passed ===** (all experiment drivers import cleanly;
   golden-baseline / goldens-clean / data-coverage / json-artifact guards pass).
2. **Confirmed clean state** — no `.verify_snapshot/` and no `.verify_reports/`
   (no interrupted/live verification run; nothing to recover). `experiments/`,
   `data/`, `ledger/` unmodified. Only `git status` entries are tracked
   `*.pyc` bytecode recompiled by the checks — **bytecode noise, not to commit**.
3. Dependencies were already provisioned by the 13:57:17Z session
   (numpy 2.5.4, pandas 3.0.6, scipy 1.18.1, pyarrow 26.0.0, statsmodels
   0.15.0, yfinance 1.7.0); imports verified OK previously.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change
gates/outcomes, modify canonical artifacts, or commit unprompted.**

The repo is in a clean, dependency-provisioned, guard-passing state. The only
remaining *optional* real work (run **only if the user explicitly asks**):

1. **Extended reproduction** — `SEED=42 python3 run_all_verification.py --extended`
   (≈21 min) and confirm all 18 extended drivers reproduce with 0 differences
   (numeric_tol=1e-4). Overwrites `experiments/` while running and restores
   goldens afterward; never leave it half-finished (recover with `--restore-only`).
2. **Report status to the user and stop.** Do **not** write another handoff as a
   side effect.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output
  or leave a run half-finished. Recover with `--restore-only` (or
  `git checkout <pinned-commit> -- experiments/<file>`; pinned commit = last one
  whose SHA-256 matches `ledger/golden_baseline.json`).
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
# deps already installed; re-run only if needed:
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

- **Supersedes:** `handoff_2026-12-02T13-57-17Z_INITIAL_TASK.md` (and the earlier
  2026-12-02 handoffs listed above).
- **Durable copies:** this timestamped file in the repo root, plus `handoff/`
  and `.kilo/handoff/` if present. Concurrent agent sessions may repoint
  `handoff_CURRENT.md` / `handoff_LATEST.md`; this timestamped file is the
  durable record.
- This session ran the fast guard only (safe, no repo source/artifact changes);
  it did **not** touch the ledger, modify any artifact, run full verification,
  or commit.

(End of file)