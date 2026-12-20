# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-20T08:40:19Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `8624d13b2b868d008cf940c93d08e5467c63f2f5` (`chore(kilo): checkpoint agent session`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (verified LIVE at handoff creation, 2026-12-20T08:40:19Z)

- `git status --short` → empty; working tree is clean (no modified/research artifacts, only ignored `__pycache__`).
- HEAD is a `chore(kilo): checkpoint agent session` commit, 4 checkpoint commits deep since `bd1c25de`.
- Research phase complete (**E001–E043**). Dispositions in `ledger/RESEARCH_LEDGER.md`.
- **Not re-verified at this HEAD.** The prior handoff (`HANDOFF_2026-11-30T04-25-06Z`) confirmed baseline/data/goldens clean at its HEAD; since HEAD has only advanced via checkpoint commits, the baseline should still be clean, but re-run the guards to confirm before trusting.

## Initial Task for Next Session (CLEAR)

**Default action: wait for explicit user instructions.** The repo is clean and the research is done. Do not invent experiments, run the full verification suite unprompted, change promotion gates/outcomes, or modify golden/baseline artifacts without direction.

**Real task (confirm state, then stop):**

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. **Re-confirm the baseline is clean** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect `ALL 107 ... MATCH`.
3. **Working tree vs HEAD** — `SEED=42 python3 scripts/check_goldens_clean.py` → expect `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`.
4. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds).
5. **Report status to user and await direction.**

**Do not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, run `git checkout <old-commit> -- experiments/`, or write another handoff as a side effect. Do not commit unless the user explicitly asks.

## Real-work task list (only if the user asks for more than a status check)

1. **Full verification (only on request):** `SEED=42 python3 run_all_verification.py --extended` (~21 min). Expect 0 differences; E041/E042 tangency-QP drift stays closed without re-pinning.
2. **If clean, research is genuinely done** (E001–E043). Say so and stop; do not invent new experiments to look busy.
3. **Propose (do not execute) a handoff-file cleanup.** Hundreds of root `handoff_*.md` / `HANDOFF_*.md` files dominate the tree. Draft a removal plan and surface it for approval. Do not delete unreviewed; do not run `scripts/repoint_handoff.py` or create mirror directories.
4. **Only if the user explicitly asks for new research**: open a new pre-registered experiment (E044+) per project conventions. Never re-pin a published number without a ledger entry first (E050 precedent).

## Guardrails (from AGENTS.md — do not violate)

- `experiments/*.json` are committed goldens — the committed golden is the authoritative record, not the latest re-run. Never re-pin to silence drift; never commit verification output; never leave a run half-finished.
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json` (107 artifacts); data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json` (35 inputs).
- Optimizer: validate on the problem's constraints, not the solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- CI workflow (`.github/workflows/`) cannot be created by automated agents; use local `make check` / `make verify*` / the template path.
- Closed items — do not reopen: E049/E050 optimizer determinism + exact KKT active-set enumeration; E041/E042 ill-conditioned-QP drift.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt
SEED=42 bash scripts/check.sh
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 python3 scripts/check_goldens_clean.py
SEED=42 python3 scripts/check_data_coverage.py
SEED=42 python3 run_all_verification.py --restore-only   # only if a run was interrupted
SEED=42 python3 run_all_verification.py --extended        # ~21 min, only on explicit request
```

## Key Artifacts

- Golden files: `experiments/*.json` (107 pinned)
- Ledger: `ledger/RESEARCH_LEDGER.md`
- Pinned baselines: `ledger/golden_baseline.json` (107), `ledger/data_baseline.json` (35)

## Handoff Provenance

- Created at 2026-12-20T08:40:19Z, at the user's explicit request ("Leave a timestamped clear initial task message for the next agentic work session in a durable handoff").
- Supersedes `HANDOFF_2026-11-30T04-25-06Z_INITIAL_TASK.md` (HEAD `39b121fd`) and earlier.
- Durable copy: this file in the repo root.
- No golden/data baseline re-pinned, no verification suite run, no verification output committed, no new research performed, no commit made.

(End of file)
