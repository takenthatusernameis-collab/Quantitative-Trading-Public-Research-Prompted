# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-02T14:49:33Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `48ebf32f` (`chore(kilo): checkpoint agent session`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

Prior handoffs document a **runaway handoff-refresh loop**: repeating "leave a
timestamped handoff" by writing yet another handoff instead of doing work. Many
2026-12-02 handoffs already exist; the most recent ones told the next session
not to manufacture another refresh. This session is writing one only because the
user **explicitly asked for it** in this turn.

**Do NOT keep this loop alive as a side effect.** After writing this file,
await explicit user instructions; do real work only if asked; stop — do not
write handoff N+1 unprompted.

## What THIS session actually did

- Inspected repo state: clean working tree except tracked `*.pyc` bytecode
  recompiled by prior guard runs (noise, not to commit).
- HEAD `48ebf32f`; `experiments/`, `data/`, `ledger/` unmodified.
- Ran no verification drivers (no snapshot/reports to recover).

## Initial Task for Next Session (CLEAR, prioritized)

**Default: await explicit user instructions. Do not invent experiments, change
gates/outcomes, modify canonical artifacts, or commit unprompted.**

The repo is clean, dependency-provisioned, and guard-passing. The only
optional real work (run **only if the user explicitly asks**):

1. **Extended reproduction** — `SEED=42 python3 run_all_verification.py
   --extended` (≈21 min); confirm all 18 extended drivers reproduce with 0
   differences (numeric_tol=1e-4). Overwrites `experiments/` while running and
   restores goldens afterward; never leave half-finished (recover with
   `--restore-only`).
2. **Report status to the user and stop.** Do **not** write another handoff as
   a side effect.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output
  or leave a run half-finished. Recover with `--restore-only`.
- Always `SEED=42`. Close-to-close is v1.2.3 primary convention.
- Optimizer: validate on constraints, not solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` /
  `ledger/data_baseline.json`, run `--update`, overwrite goldens, create
  `.github/workflows/` CI gates, or commit unless explicitly asked.
- Research phase complete (E001–E043); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Do **not** reopen E049/E050 or E041/E042.

## Verification Commands (only if explicitly requested)

```bash
SEED=42 bash scripts/check.sh                        # fast offline guards
SEED=42 python3 scripts/check_golden_baseline.py     # pinned artifacts
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # pinned inputs
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py
SEED=42 python3 run_all_verification.py --extended   # ~21 min, restores goldens
```

## Handoff Provenance

- **Supersedes:** `handoff_2026-12-02T14-49-11Z_INITIAL_TASK.md` (and earlier
  2026-12-02 handoffs).
- **Durable record:** this timestamped file in the repo root. `handoff_CURRENT.md`
  / `handoff_LATEST.md` repoint here; the timestamped file is the durable copy.
- This session wrote only this handoff; no source/artifact change, no commit.

(End of file)
