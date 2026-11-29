# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-29T21:19:48Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `c1abbacf4722c4fc4ed6c6b3254fc67c29fcb306` (`chore(kilo): checkpoint agent session`; main...origin/main)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (verified live at handoff creation, 2026-11-29T21:19:48Z)

- `git status --short --branch`: clean except tracked `src/__pycache__/cache_keys.cpython-312.pyc` (ignored bytecode noise; not a research artifact).
- `.verify_snapshot/` and `.verify_reports/`: **absent** — no interrupted/pending verification run, no live owner.
- `python3 scripts/check_goldens_clean.py`: **PASS** — "ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD" (working tree equals HEAD).
- `python3 scripts/check_golden_baseline.py`: **PASS** — "ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT" (exit 0). The 5-file drift reported in the 2026-11-29T11:08:42Z handoff is **resolved** at this HEAD; no surgical recovery is needed.
- `python3 scripts/check_data_coverage.py`: **PASS** — "ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED" (exit 0).
- **Environment gap (real, blocking verification):** `numpy`/`pandas` are **not importable** in this environment (`ModuleNotFoundError: No module named 'numpy'`). The JSON-only guards above still run, but anything importing numpy/pandas (the drivers, `run_all_verification.py`, `scripts/check.sh` steps) will fail until deps are installed.
- Research phase complete (**E001–E043**). Dispositions in `ledger/RESEARCH_LEDGER.md`.
- Closed/resolved — **do not reopen** E049/E050 or E041/E042 residual ill-conditioned-QP drift; **do not re-pin** E041/E042 artifacts to silence drift (there is no remaining tolerance violation to silence).

## Initial Task for Next Session (CLEAR)

**Default action: wait for explicit user instructions.** Do not invent experiments, run the full verification suite unprompted, change promotion gates/outcomes, or modify golden/baseline artifacts without direction.

**Real task (fix real state, then stop):**

1. **Install dependencies** — `pip install -r requirements.txt` (numpy/pandas currently missing; this is the one real blocker).
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
3. **Re-verify the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".
4. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (expect 35 pinned inputs present/tracked/unchanged).
5. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds) — only after deps are installed.
6. **Report status to user and await direction.** The baseline is clean; no surgical recovery is needed.

**Do not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write another handoff as a side effect. Do not commit unless the user explicitly asks.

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
SEED=42 python3 scripts/check_golden_baseline.py     # 107 artifacts vs pinned baseline
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # 35 pinned inputs
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py      # reads JSONs, no writes
```

## Handoff Provenance

- **Supersedes (most recent prior handoff seen at creation time):** `handoff_2026-11-29T21-18-25Z_INITIAL_TASK.md`, `handoff_2026-11-29T21-18-05Z_INITIAL_TASK.md`, `handoff_2026-11-29T21-16-10Z_INITIAL_TASK.md`, `handoff_2026-11-29T21-15-40Z_INITIAL_TASK.md`, `handoff_2026-11-29T21-14-42Z_INITIAL_TASK.md`.
- **Durable copy:** this file in the repo root.
- **Note:** multiple concurrent agent sessions write handoffs; `handoff_CURRENT.md` / `handoff_LATEST.md` pointers may be repointed by those sessions. This timestamped file is the durable record.

(End of file)