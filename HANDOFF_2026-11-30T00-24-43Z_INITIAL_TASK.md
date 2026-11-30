# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T00:24:43Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `9026f6bc0bd1d08de2abe4953fcc6c0bcc7d74a9` (`chore(kilo): checkpoint agent session`; `main...origin/main`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (verified live at handoff creation, 2026-11-30T00:24:43Z)

- `git status`: on `main`, tracking `origin/main`; only ignored `__pycache__/*.pyc` bytecode is modified — **no research artifacts dirty** (`experiments/`, `data/`, `ledger/` clean).
- `.verify_snapshot/`: **absent** — no interrupted/pending verification run, no live owner to recover.
- **Environment gap (real, blocking verification):** `numpy`/`pandas` are **not importable** here (`ModuleNotFoundError: No module named 'numpy'`). JSON-only guards may run, but anything importing numpy/pandas (drivers, `run_all_verification.py`, `scripts/check.sh` steps) fails until deps are installed.
- Research phase complete (**E001–E043**). Surviving validated strategies and dispositions are in `ledger/RESEARCH_LEDGER.md`.
- Closed/resolved — **do not reopen** E049/E050 (optimizer determinism / exact KKT active-set enumeration) or E041/E042 residual ill-conditioned-QP drift; **do not re-pin** E041/E042 artifacts to silence drift (no remaining tolerance violation to silence).

## Initial Task for Next Session (CLEAR)

**Default action: wait for explicit user instructions.** Do not invent experiments, run the full verification suite unprompted, change promotion gates/outcomes, or modify golden/baseline artifacts without direction.

**Real task (fix real state, then stop):**

1. **Install dependencies** — `pip install -r requirements.txt` (numpy/pandas currently missing; this is the one real blocker).
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
3. **Re-verify the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect all pinned golden artifacts to match `ledger/golden_baseline.json`.
4. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (expect pinned inputs present/tracked/unchanged).
5. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds) — only after deps are installed.
6. **Report status to user and await direction.** The baseline is clean; no surgical recovery is needed.

**Do not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, run `scripts/repoint_handoff.py`, add alias/symlink names, or write another handoff as a side effect. Do not commit unless the user explicitly asks.

## Guardrails

- Never commit driver verification output over canonical goldens.
- Never re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` without explicit, intentional re-baseline instruction.
- Do not reopen closed E049/E050 or E041/E042 drift items.
- Do not create `.github/workflows/` CI gates as an automated agent (template/manual maintainer path per repo docs).
- Do not change pre-registered gates, sensitivity grids, or outcomes without explicit justification and a ledger update.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).

## Verification Commands (only if explicitly requested)

```bash
pip install -r requirements.txt                      # first — numpy/pandas missing
SEED=42 bash scripts/check.sh                        # fast guards
SEED=42 python3 scripts/check_golden_baseline.py     # pinned artifacts vs baseline
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # pinned inputs
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py      # reads JSONs, no writes
```

## Handoff Provenance

- **Supersedes (most recent prior handoff seen at creation time):** `HANDOFF_2026-11-30T00-20-00Z_INITIAL_TASK.md`.
- **Durable copy:** this file in the repo root.
- **Note:** multiple concurrent agent sessions write handoffs; `handoff_CURRENT.md` / `handoff_LATEST.md` / `HANDOFF_CURRENT.md` / `HANDOFF_LATEST.md` pointers are repointed by those sessions (currently they point at `…00-14-41Z` / `…00-22-42Z` files). This timestamped file is the durable record and was not used to repoint any symlink.

(End of file)