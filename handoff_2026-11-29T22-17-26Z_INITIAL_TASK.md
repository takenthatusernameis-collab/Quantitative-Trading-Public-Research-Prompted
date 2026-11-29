# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-29T22:17:26Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `a29c68d2924b327a360ffd4702686abcaf48ae0d` (`chore(kilo): checkpoint agent session`; main...origin/main)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (verified live at handoff creation, 2026-11-29T22:17:26Z)

- `git status --short --branch`: clean except ignored `src/__pycache__/cache_keys.cpython-312.pyc` (ignored bytecode noise; not a research artifact).
- `python3 scripts/check_goldens_clean.py`: **PASS** — "ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD" (working tree equals HEAD; no dirty tracked artifacts).
- `python3 scripts/check_golden_baseline.py`: **PASS** — "ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT" (`ledger/golden_baseline.json`). The prior 5-file capture drift is resolved; no recovery needed.
- `python3 scripts/check_data_coverage.py`: **PASS** — "ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED" (`ledger/data_baseline.json`).
- `.verify_snapshot/` and `.verify_reports/`: **absent** — no interrupted/pending verification run, no live owner.
- Research phase complete (**E001–E043**). Dispositions in `ledger/RESEARCH_LEDGER.md`.
- Closed/resolved — **do not reopen** E049/E050 or E041/E042 residual ill-conditioned-QP drift; **do not re-pin** E041/E042 artifacts to silence drift (there is no remaining tolerance violation to silence).
- **Environment gap:** `numpy` / `pandas` are **NOT importable** here (`ModuleNotFoundError: No module named 'numpy'`). Run `python3 -m pip install -r requirements.txt` before any driver, `scripts/check.sh`, or the verification suite. The three guard scripts above are stdlib-only and run without deps.
- **Awareness only (not a baseline-guard failure):** `check.sh` (exit 1) fails primarily because pandas/numpy are missing, and additionally flags `data/panel.parquet` as not git-tracked / fingerprint-mismatched. `data/panel.parquet` is outside the statically-resolved 35 inputs that `check_data_coverage.py` passes on (it is "kept pinned on purpose, only reachable dynamically"). Do not `git add -f` or re-pin it without explicit direction.

## Initial Task for Next Session (CLEAR)

**Default action: wait for explicit user instructions.** Do not invent experiments, run the full verification suite unprompted, change promotion gates/outcomes, or modify golden/baseline artifacts without direction.

**Real task (none pending — state is clean, then stop):**

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot. (Currently absent.)
2. **(Optional, only if asked to verify)** Provision environment: `python3 -m pip install -r requirements.txt`; confirm `python3 -c "import numpy, pandas"`.
3. **(Optional, only if asked)** Re-run the fast guards: `SEED=42 bash scripts/check.sh`, `SEED=42 python3 scripts/check_golden_baseline.py`, `SEED=42 python3 scripts/check_goldens_clean.py`, `SEED=42 python3 scripts/check_data_coverage.py`. All should PASS once deps are installed.
4. **Do not commit unless the user explicitly asks.** No recovery/commit is needed right now because HEAD already holds the clean baseline.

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
python3 -m pip install -r requirements.txt                # deps missing here
SEED=42 bash scripts/check.sh                             # fast guards (needs deps)
SEED=42 python3 scripts/check_golden_baseline.py          # 107 artifacts vs pinned baseline
SEED=42 python3 scripts/check_goldens_clean.py            # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py            # 35 pinned inputs
SEED=42 python3 run_all_verification.py --restore-only    # recover goldens if a run is interrupted
SEED=42 python3 verify_convention_robustness.py           # reads JSONs, no writes
```

## Handoff Provenance

- **Supersedes (most recent prior handoffs seen at creation time):** `handoff_2026-11-29T11-08-42Z_INITIAL_TASK.md`, `handoff_2026-11-29T00-45-44Z_INITIAL_TASK.md`.
- **Durable copy:** this file in the repo root.
- **Note:** multiple concurrent agent sessions are writing handoffs; canonical `handoff_CURRENT.md` / `handoff_LATEST.md` pointers may be repointed by those sessions. This timestamped file is the durable record.

(End of file)
