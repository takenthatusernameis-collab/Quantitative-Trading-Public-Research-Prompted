# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-29T23:17:44Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `ec3ea8e666e61771534f8d8e68958ffa41ca4a4d` (`chore(kilo): checkpoint agent session`; `main...origin/main`, up to date)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (verified live at handoff creation, 2026-11-29T23:17:44Z)

- `git rev-parse HEAD` == `git rev-parse origin/main` == `ec3ea8e6…` (0 ahead / 0 behind).
- `git status --short`: only ignored bytecode noise modified (`scripts/__pycache__/*.pyc`, `src/__pycache__/*.pyc`, `tests/__pycache__/*.pyc`). `git diff --name-only HEAD -- experiments/ ledger/ data/` is **empty** — canonical artifacts untouched.
- **Integrity guards (all PASS, run live this session):**
  - `scripts/check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`
  - `scripts/check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT`
  - `scripts/check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED`
- `.verify_snapshot/` and `.verify_reports/`: **absent** — no interrupted/pending verification run, no live owner. Nothing to recover.
- **Environment gap (real, blocking verification):** `numpy` and `pandas` are **not importable** (`ModuleNotFoundError`). The JSON-only guards above run fine, but any driver, `run_all_verification.py`, or `scripts/check.sh` step that imports numpy/pandas will fail until deps are installed.
- Research phase complete (**E001–E043**). Dispositions in `ledger/RESEARCH_LEDGER.md`.
- Closed/resolved — **do not reopen**: E049/E050 optimizer determinism, E041/E042 residual ill-conditioned-QP drift. **Do not re-pin** E041/E042 artifacts to silence drift (no remaining tolerance violation exists to silence).

## ⚠️ Repo Hygiene — the handoff-refresh loop (read first)

This repository is in a documented runaway handoff-refresh loop (**ledger E652–E784**): of **10,407 tracked files, 9,862 (~94.8%) are handoff artifacts** (3,548 handoff files on disk in the repo root alone). Multiple concurrent agent sessions each write a new timestamped handoff and repoint `handoff_CURRENT.md` / `next` / `latest` symlinks. **Writing another handoff is not real work** and must not be used as a substitute for it. This handoff exists only because the user explicitly requested a durable handoff; do not perpetuate the loop on your own initiative.

## Initial Task for Next Session (CLEAR)

**Default action: wait for explicit user instructions.** Do not invent experiments, run the full verification suite unprompted, change promotion gates/outcomes, modify golden/baseline artifacts, or write another handoff as a side effect.

**Real task (fix real state, then stop):**

1. **Install dependencies** — `pip install -r requirements.txt` (numpy/pandas currently missing; this is the one real blocker).
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
3. **Re-confirm the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".
4. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (expect 35 pinned inputs present/tracked/unchanged).
5. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds) — only after deps are installed.
6. **Report status to user and await direction.** The baseline is clean; no surgical recovery is needed.

**Do not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write another handoff as a side effect. Do not commit unless the user explicitly asks.

## Prioritized Real-Work List (do only the item the user authorizes)

1. `pip install -r requirements.txt` (deps missing — blocks everything).
2. `SEED=42 python3 run_all_verification.py --extended` (~21 min) — confirm the 18 extended drivers reproduce with 0 diffs and E041/E042 drift stays closed **without re-pinning** any baseline.
3. *Propose* (do not execute) a handoff-file cleanup to break the ~94.8% handoff-artifact loop; await user approval.
4. *Propose* (do not execute) creating the CI gate workflow via the GitHub UI from `.github/workflow-templates/verification-gate.yml` (maintainer-only; `GITHUB_TOKEN` lacks `workflows` scope).

## Guardrails

- Never commit driver verification output over canonical goldens; never leave a verification run half-finished (recover with `--restore-only`).
- Never re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` without explicit, intentional re-baseline instruction (E050 precedent: deliberate code change recorded in the ledger first).
- Do not reopen closed E049/E050 or E041/E042 drift items.
- Do not create `.github/workflows/` CI gates as an automated agent (template/manual maintainer path per repo docs).
- Do not change pre-registered gates, sensitivity grids, or outcomes without explicit justification and a ledger update.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight decomposition reported alongside).
- No separate linter; run `python3 -m py_compile` on changed files.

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

- **Supersedes (most recent prior handoffs seen at creation time):** `HANDOFF_2026-11-29T23-15-55Z_INITIAL_TASK.md`, `handoff_2026-11-29T23-15-20Z_INITIAL_TASK.md`, `HANDOFF_2026-11-29T23-15-00Z_INITIAL_TASK.md`, `HANDOFF_2026-11-29T23-14-42Z_INITIAL_TASK.md`, `HANDOFF_2026-11-29T23-13-12Z_INITIAL_TASK.md`.
- **Durable copy:** this timestamped file in the repo root.
- **Note:** multiple concurrent sessions write handoffs and repoint the `next` / `latest` / `initial_task` symlinks; those pointers may be repointed again by other sessions. This timestamped file is the durable record.

(End of file)