# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-29T21:14:42Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `470f42762f8355095f72da7b973f75cfcd4be7b2` (`chore(kilo): checkpoint agent session`; main...origin/main)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (verified live at handoff creation, 2026-11-29T21:14:42Z)

- `git status --short --branch`: clean except tracked `src/__pycache__/cache_keys.cpython-312.pyc` (ignored bytecode noise; not a research artifact).
- `python3 scripts/check_goldens_clean.py`: **PASS** — "ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD" (working tree equals HEAD; no dirty tracked artifacts).
- `python3 scripts/check_golden_baseline.py`: **PASS** — "ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT" (baseline fully recovered at commit c5038332).
- `python3 scripts/check_data_coverage.py`: **PASS** — "ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED".
- `.verify_snapshot/` and `.verify_reports/`: **absent** — no interrupted/pending verification run, no live owner.
- Research phase complete (**E001–E043**). Dispositions in `ledger/RESEARCH_LEDGER.md`.
- Closed/resolved — **do not reopen** E049/E050 or E041/E042 residual ill-conditioned-QP drift; **do not re-pin** E041/E042 artifacts to silence drift (there is no remaining tolerance violation to silence).

## Initial Task for Next Session (CLEAR)

**Default action: wait for explicit user instructions.** Do not invent experiments, run the full verification suite unprompted, change promotion gates/outcomes, or modify golden/baseline artifacts without direction.

**Real task (fix real state, then stop):**

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. **Re-verify the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` (expect PASS on all 107 artifacts).
3. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (passes).
4. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds).
5. **Surface the diff to the user and commit ONLY if asked.** Working tree is clean at HEAD; no recovery needed unless a prior session left artifacts.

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
SEED=42 bash scripts/check.sh                        # fast guards
SEED=42 python3 scripts/check_golden_baseline.py     # 107 artifacts vs pinned baseline
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # 35 pinned inputs
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py      # reads JSONs, no writes
```

## Handoff Provenance

- **Supersedes (most recent prior handoffs seen at creation time):** `handoff_2026-11-29T21-12-55Z_INITIAL_TASK.md`, `handoff_2026-11-29T11-08-42Z_INITIAL_TASK.md`, `handoff_2026-11-29T11-02-27Z_INITIAL_TASK.md`, `handoff_2026-11-29T11-01-00Z_INITIAL_TASK.md`, `handoff_2026-11-29T08-49-59Z_INITIAL_TASK.md`, `handoff_2026-11-29T07-44-11Z_INITIAL_TASK.md`, `handoff_2026-11-29T05-39-53Z_INITIAL_TASK.md`, `handoff_2026-11-29T00-50-30Z_INITIAL_TASK.md`, `handoff_2026-11-29T00-45-44Z_INITIAL_TASK.md`, `handoff_2026-11-29T06-39-02Z_INITIAL_TASK.md`.
- **Durable copy:** this file in the repo root.
- **Note:** multiple concurrent agent sessions are writing handoffs; canonical `handoff_CURRENT.md` / `handoff_LATEST.md` pointers may be repointed by those sessions. This timestamped file is the durable record.

(End of file)