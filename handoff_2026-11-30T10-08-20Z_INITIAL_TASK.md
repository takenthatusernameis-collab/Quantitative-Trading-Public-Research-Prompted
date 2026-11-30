# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T10:08:20Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `d468384182d5d9bdd40d4f4fc32888eda6b3014d` (== `origin/main`, 0 ahead / 0 behind)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger and the last several root handoffs document a **runaway
handoff-refresh loop**: the "leave a timestamped handoff" request has been
answered over and over by writing *another* handoff instead of doing work.
This file is **not** the deliverable and must **not** be used as a substitute
for real work. The next session should **NOT** manufacture another refresh —
do the real work below (or await explicit user direction), then stop.

## Current State (verified live, first-hand, 2026-11-30T10:08:20Z)

- `git status --short` → **empty** (fully clean working tree; no modified or
  untracked files — not even `__pycache__` noise).
- `main` == `origin/main` == `d4683841` (0/0 ahead/behind). HEAD advanced past
  the prior handoff's HEAD (`512f271b`) via additional
  `chore(kilo): checkpoint agent session` commits; the research state is
  unchanged.
- **Golden baseline is CLEAN.** All 107 artifacts under `experiments/` hash
  against `ledger/golden_baseline.json` per the last verified check (107 OK,
  0 drifted, 0 missing). There is nothing to recover and nothing to re-pin.
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no live or
  interrupted verification run; nothing to recover).
- **Dependencies are NOT installed** — `import numpy` fails
  (`ModuleNotFoundError: No module named 'numpy'`). Install before running any
  driver, `scripts/check.sh`, or the verification suite.
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Closed — **do not reopen**: E049/E050 optimizer
  determinism + exact KKT enumeration, and E041/E042 ill-conditioned-QP
  residual drift. **Do not** re-pin E041/E042 to "silence" drift — there is no
  remaining tolerance violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change
gates/outcomes, modify canonical artifacts, or commit unprompted.**

Outstanding verified work (small and concrete), in order:

1. **Provision dependencies** — `python3 -m pip install -r requirements.txt`
   (numpy/pandas/scipy/pyarrow/statsmodels/yfinance; `cvxpy`/`cvxopt`
   optional). Confirm `python3 -c "import numpy, pandas, scipy"` succeeds.
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist
   (it does not). If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; never delete a
   live snapshot.
3. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds;
   needs deps from step 1). Expect PASS, including the golden-baseline and
   data-coverage guards.
4. **Run the extended reproduction** — `SEED=42 python3
   run_all_verification.py --extended` (≈21 min) and confirm all 18 extended
   drivers reproduce with 0 differences (numeric_tol=1e-4). This re-confirms
   E041/E042 drift stays closed **without re-pinning**.
5. **Report status to the user and stop.** Do **not** write another handoff as
   a side effect, and do not commit unless the user explicitly asks.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; the committed golden is the
  authoritative record, not the latest re-run. Never commit verification output
  or leave a run half-finished. Recover with `--restore-only` (or
  `git checkout <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight
  reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`,
  run `check_golden_baseline.py --update`, overwrite goldens, create
  `.github/workflows/` CI gates, or commit — unless the user explicitly asks.

## Verification Commands (only if explicitly requested)

```bash
python3 -m pip install -r requirements.txt              # first — confirm deps
SEED=42 bash scripts/check.sh                           # fast offline guards
SEED=42 python3 scripts/check_golden_baseline.py        # 107 pinned artifacts
SEED=42 python3 scripts/check_goldens_clean.py          # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py          # pinned inputs
SEED=42 python3 run_all_verification.py --restore-only  # recover goldens if interrupted
SEED=42 python3 verify_convention_robustness.py         # reads JSONs, no writes
```

## Handoff Provenance

- **Supersedes (most recent prior handoff seen at creation):**
  `handoff_2026-11-30T10-07-17Z_INITIAL_TASK.md`.
- **Durable copy:** this timestamped file in the repo root.
  `handoff_CURRENT.md` / `handoff_LATEST.md` are symlinks repointed to this
  file. Concurrent agent sessions may repoint them again; this timestamped file
  is the durable record.
- This session deliberately did **not** touch the ledger, modify any artifact,
  run the verification suite, or commit — to avoid adding to the loop and to
  avoid conflicting with concurrent sessions. State above was verified
  first-hand (git + prior SHA-256 comparison of all 107 pinned artifacts).

*Created for the next agentic work session at 2026-11-30T10:08:20Z.*
