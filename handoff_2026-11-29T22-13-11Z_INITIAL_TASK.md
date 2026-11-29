# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-29T22:13:11Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `b097b41b0cfe4f15416e71ba0503f2999d9bb046` (`chore(kilo): checkpoint agent session`; `main...origin/main`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (verified live at handoff creation, 2026-11-29T22:13:11Z)

- `git status --short --branch`: clean except tracked `src/__pycache__/cache_keys.cpython-312.pyc` (ignored bytecode noise; not a research artifact).
- `python3 scripts/check_goldens_clean.py`: **PASS** — "ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD".
- `python3 scripts/check_golden_baseline.py`: **PASS** — "ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT".
- `python3 scripts/check_data_coverage.py`: **PASS** — "ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED".
- `.verify_snapshot/` and `.verify_reports/`: **absent** — no live or interrupted verification run.
- **Env gap (action required first):** `numpy`/`pandas` are NOT importable in this environment. Run `pip install -r requirements.txt` before executing any driver or the verification suite.
- Research phase complete (**E001–E043**). Dispositions in `ledger/RESEARCH_LEDGER.md`.
- Closed/resolved — **do not reopen** E049/E050 or E041/E042 residual ill-conditioned-QP drift; **do not re-pin** E041/E042 artifacts to silence drift (there is no remaining tolerance violation to silence).

## Initial Task for Next Session (CLEAR)

**Default action: wait for explicit user instructions.** Do not invent experiments, run the full verification suite unprompted, change promotion gates/outcomes, or modify golden/baseline artifacts without direction. Do not manufacture another handoff refresh as the deliverable.

**If asked to verify/reproduce (fix real state, then stop):**

1. `pip install -r requirements.txt` (env currently lacks numpy/pandas).
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
3. **Re-verify the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` (expect PASS on all 107 artifacts).
4. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (passes).
5. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds).
6. **Surface the diff to the user and commit ONLY if asked.** Working tree is clean at HEAD; no recovery needed unless a prior session left artifacts.

**Do not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or commit verification output. Do not commit unless the user explicitly asks.

## Guardrails

- Never commit driver verification output over canonical goldens (`experiments/*.json`).
- Never re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` without explicit, intentional re-baseline instruction.
- Do not reopen closed E049/E050 or E041/E042 drift items.
- Do not create `.github/workflows/` CI gates as an automated agent (template/manual maintainer path per repo docs).
- Do not change pre-registered gates, sensitivity grids, or outcomes without explicit justification and a ledger update.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).

## Verification Commands (only if explicitly requested)

```bash
pip install -r requirements.txt                      # env currently missing numpy/pandas
SEED=42 bash scripts/check.sh                        # fast guards
SEED=42 python3 scripts/check_golden_baseline.py     # 107 artifacts vs pinned baseline
SEED=42 python3 scripts/check_goldens_clean.py       # working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py       # 35 pinned inputs
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py      # reads JSONs, no writes
```

## Handoff Provenance

- **Durable pointer:** `ledger/HANDOFF.md` (git-tracked) references this file.
- **Supersedes (most recent prior handoffs seen at creation time):** `handoff_2026-11-29T22-12-32Z_INITIAL_TASK.md`, `handoff_2026-11-29T21-14-42Z_INITIAL_TASK.md`, `handoff_2026-11-29T21-12-55Z_INITIAL_TASK.md`.
- **Note:** multiple concurrent agent sessions write handoffs; `handoff_CURRENT.md` / `handoff_LATEST.md` symlinks may be repointed by other sessions. This timestamped file plus `ledger/HANDOFF.md` are the durable record.

---
*Durable across sessions. Bookkeeping, not the deliverable — the deliverable is real work.*