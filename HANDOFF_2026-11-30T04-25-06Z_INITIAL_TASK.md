# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T04:25:06Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `39b121fdf5810d4e870b70c0eb84aa2ce3869aa4` (`chore(kilo): checkpoint agent session`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (verified LIVE at handoff creation, 2026-11-30T04:25:06Z)

All facts below were re-verified by actually running the guards at this HEAD — not carried forward.

- **Golden baseline: CLEAN.** `SEED=42 python3 scripts/check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT`.
- **Working tree vs HEAD: CLEAN.** `scripts/check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`.
- **Data coverage: CLEAN.** `scripts/check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED`.
- **Fast sanity check: PASS.** `SEED=42 bash scripts/check.sh` → `=== All checks passed ===` (all 26 experiment drivers import OK + guards).
- **No interrupted/pending verification run.** `.verify_snapshot/` and `.verify_reports/` are **absent** — no live owner, nothing to recover.
- **Dependencies present.** `numpy 2.5.4` imports (the prior handoff's "numpy missing" blocker is resolved in this environment). Full suite is runnable.
- Working tree shows only ignored `__pycache__/*.pyc` bytecode as modified — not research artifacts.
- Research phase complete (**E001–E043**). Dispositions in `ledger/RESEARCH_LEDGER.md`.

### Superseded prior concern (now RESOLVED — do not act on it)

The two immediately-prior handoffs (`HANDOFF_2026-11-30T04-23-57Z`, `...03-29-53Z`) warned that HEAD carried a **contaminated golden baseline** (5 drifted files) recoverable from `c5038332`. **That is no longer true at HEAD `39b121fd`.** The baseline now verifies fully clean (107/107 match, goldens == HEAD). Do **not** run `git checkout c5038332 -- experiments/` — it is unnecessary and would be a no-op-or-worse. The capture was reverted/replaced by subsequent `chore(kilo): checkpoint` commits.

## Initial Task for Next Session (CLEAR)

**Default action: wait for explicit user instructions.** The repo is clean and the research is done. Do not invent experiments, run the full ~21-min verification suite unprompted, change promotion gates/outcomes, or modify golden/baseline artifacts without direction.

**Real task (confirm state, then stop):**

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist (it does not). If a live `ACTIVE.json` owner ever exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. **Re-confirm the baseline is clean** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect `ALL 107 ... MATCH`.
3. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds).
4. **Report status to user and await direction.** Nothing needs surgical recovery; the baseline is the authoritative committed record.

**Do not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, run `git checkout <old-commit> -- experiments/`, or write another handoff as a side effect. Do not commit unless the user explicitly asks.

## Real-work task list (only if the user asks for more than a status check)

1. **Full verification (only on request):** `SEED=42 python3 run_all_verification.py --extended` (~21 min) — re-executes the 18 extended drivers and compares to goldens (numeric_tol=1e-4, structural diff fails). Expect 0 differences; E041/E042 tangency-QP drift stays closed **without re-pinning**.
2. **If the extended run is clean, the research is genuinely done** (E001–E043). Say so and stop; do not invent new experiments to look busy.
3. **Propose (do not execute) a handoff-file cleanup.** Hundreds of root `handoff_*.md` / `HANDOFF_*.md` files dominate the tree and are actively harmful. Draft a removal plan and surface it for approval. Do **not** run deletion unreviewed, and do **not** run `scripts/repoint_handoff.py` or create mirror directories.
4. **Only if the user explicitly asks for new research**: open a new pre-registered experiment (E044+) per project conventions. Never re-pin a published number without a ledger entry first (E050 precedent).

## Guardrails (from AGENTS.md — do not violate)

- `experiments/*.json` are committed goldens — **the committed golden is the authoritative record, not the latest re-run.** Never re-pin to silence drift; never commit verification output; never leave a run half-finished.
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json` (107 artifacts); data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json` (35 inputs).
- Optimizer: validate on the problem's constraints, not the solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- CI workflow (`.github/workflows/`) cannot be created by automated agents; use local `make check` / `make verify*` / the template path.
- **Closed items — do not reopen:** E049/E050 optimizer determinism + exact KKT active-set enumeration; E041/E042 ill-conditioned-QP drift. All closed; artifacts reproduce 0 diffs.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt                   # deps (already present here: numpy 2.5.4)
SEED=42 bash scripts/check.sh                                # fast offline sanity check (PASSES now)
SEED=42 python3 scripts/check_golden_baseline.py             # 107 artifacts vs pinned baseline (MATCHES now)
SEED=42 python3 scripts/check_goldens_clean.py               # working tree == HEAD (MATCHES now)
SEED=42 python3 scripts/check_data_coverage.py               # 35 pinned inputs (ALL PRESENT now)
SEED=42 python3 run_all_verification.py --restore-only       # recover goldens if a run is ever interrupted
SEED=42 python3 run_all_verification.py --extended           # ~21 min, only on explicit request
```

## Key Artifacts

- Golden files: `experiments/*.json` (107 pinned)
- Ledger: `ledger/RESEARCH_LEDGER.md`
- Pinned baselines: `ledger/golden_baseline.json` (107), `ledger/data_baseline.json` (35)
- Recovery commit (historical reference only — NOT needed now): `c5038332`

## Handoff Provenance

- **Created at:** 2026-11-30T04:25:06Z, at the user's explicit request ("Leave a timestamped clear initial task message for the next agentic work session in a durable handoff").
- **Supersedes:** `HANDOFF_2026-11-30T04-23-57Z_INITIAL_TASK.md` (HEAD `f9c49533`) and earlier. Its "5 drifted goldens / recover from c5038332" task is **resolved** at this HEAD — verified clean.
- **Durable copy:** this file in the repo root.
- **Method note:** every state claim above was verified by running the guards live at HEAD `39b121fd`, not copied from a prior handoff. Multiple concurrent sessions write handoffs; `handoff_CURRENT.md` / `handoff_LATEST.md` pointers may be repointed by others — this timestamped file is the durable record.
- No golden/data baseline re-pinned, no verification suite run, no verification output committed, no new research performed, no commit made.

(End of file)