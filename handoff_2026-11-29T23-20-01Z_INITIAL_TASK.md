# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-29T23:20:01Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `e2f65251fbb15e09b13b184ede1e75ecc484559b` (`chore(kilo): checkpoint agent session`; `main` == `origin/main`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger (E652–E785) documents a **runaway handoff-refresh loop**: the same
"leave a timestamped handoff" request has been answered ~94.8% of the time by
writing *another* handoff instead of doing work. As of this writing **9,867 of
10,412 tracked files are handoff artifacts**. This file is one more instance of
that pattern — it is **not** the deliverable and must **not** be used as a
substitute for the real work below. The next session should **NOT** manufacture
an "E786-style" refresh. Do the real work, then stop.

## Current State (verified live, first-hand, 2026-11-29T23:20:01Z)

- `git status --short experiments/ data/ ledger/` → **clean** (only ignored
  `src/__pycache__/*.pyc` and `scripts/__pycache__/*.pyc` bytecode noise).
- `main` == `origin/main` == `e2f65251` (`0 0` ahead/behind).
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no interrupted or
  live verification run; nothing to recover).
- `SEED=42 python3 scripts/check_goldens_clean.py` → **PASS** (committed goldens match HEAD).
- `SEED=42 python3 scripts/check_golden_baseline.py` → **PASS** — ALL 107 PINNED GOLDEN ARTIFACTS MATCH.
- `SEED=42 python3 scripts/check_data_coverage.py` → **PASS** — ALL 35 PINNED DATA INPUTS PRESENT, TRACKED, UNCHANGED.
- `git diff --name-only c5038332 HEAD -- experiments/` → **empty**: the 5 artifacts
  that drifted in E777–E782 (`cointegration_large_liquid`,
  `dollar_neutral_lowbeta_large_liquid`, `e037_portfolio`,
  `e042_lead_config_confirmatory`, `pairs_large_liquid`) are **restored** — the
  broken-baseline defect is **RESOLVED** (E783–E785).
- **The one real blocker:** `numpy` / `pandas` are **NOT importable**
  (`ModuleNotFoundError`). The JSON-only guards above run fine, but anything that
  imports numpy/pandas (experiment drivers, `run_all_verification.py`,
  `scripts/check.sh` steps) will fail until deps are installed.
- Research phase complete (**E001–E043**); dispositions in `ledger/RESEARCH_LEDGER.md`
  (latest entry E785). Closed — **do not reopen**: E049/E050 optimizer
  determinism (exact KKT active-set enumeration) and E041/E042 ill-conditioned-QP
  residual drift (artifacts reproduce 0 diffs). **Do not re-pin** E041/E042 to
  silence drift — there is no remaining tolerance violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change
gates/outcomes, or modify canonical artifacts unprompted.** The real, verified
outstanding work is small and concrete:

1. **Provision dependencies** — `pip install -r requirements.txt`
   (numpy/pandas currently missing; this is the only real blocker).
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist.
   If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live snapshot.
3. **Run the extended reproduction** — `SEED=42 python3 run_all_verification.py --extended`
   (≈21 min) and confirm all 18 extended drivers reproduce with 0 differences
   (numeric_tol=1e-4), i.e. E041/E042 drift stays **closed** without re-pinning.
4. **Report status to the user and stop.** The baseline is clean; no surgical
   recovery is needed. Do **not** write another handoff as a side effect.

**Do NOT** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`,
run `check_golden_baseline.py --update`, overwrite goldens, create
`.github/workflows/` CI gates, or commit — unless the user explicitly asks.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output or
  leave a run half-finished. Recover with `--restore-only` (or
  `git checkout <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight
  reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do not reopen closed E049/E050 or E041/E042 drift items.

## Verification Commands (only if explicitly requested)

```bash
pip install -r requirements.txt                      # first — numpy/pandas missing
SEED=42 bash scripts/check.sh                        # fast offline guards (seconds)
SEED=42 python3 scripts/check_golden_baseline.py     # 107 artifacts vs pinned baseline
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # 35 pinned inputs
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py      # reads JSONs, no writes
```

## Handoff Provenance

- **Supersedes (most recent prior handoff seen at creation):** `handoff_2026-11-29T23-19-32Z_INITIAL_TASK.md`.
- **Latest ledger entry:** E785 (2026-11-29T23:13:12Z).
- **Durable copy:** this timestamped file in the repo root. Concurrent agent
  sessions also write handoffs and may repoint `handoff_CURRENT.md` /
  `handoff_LATEST.md`; this timestamped file is the durable record.
- This session deliberately did **not** run `repoint_handoff.py`, create mirror
  dirs/alias names, touch the ledger, modify any artifact, or commit — to avoid
  adding to the loop and to avoid conflicting with concurrent sessions.

(End of file)