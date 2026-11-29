# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp:** 2026-11-29T15:13:31Z
**Session ID:** Initial handoff (durable, user-requested)
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Repo HEAD:** `ffb798b7` (chore(kilo): checkpoint agent session)

---

## >>> INITIAL TASK MESSAGE FOR THE NEXT SESSION <<<

**Default: await explicit user instructions.** This session received only the
handoff request: *"Leave a timestamped clear initial task message for the next
agentic work session in a durable handoff !"* No research task was assigned.

The next agentic work session must:

1. Read this file end-to-end, then read `ledger/RESEARCH_LEDGER.md` for current
   strategy status and dispositions.
2. Run the fast integrity check first: `SEED=42 bash scripts/check.sh`.
   - Must pass with the working tree clean (only `.pyc` caches may differ).
   - If it reports a golden mismatch, **stop** and restore the baseline before
     anything else (see "Recovery" below).
3. Wait for explicit user direction before any research action. Do **not**
   re-run the full verification suite, modify `experiments/`, or change
   baselines without explicit direction.
4. Do **not** invent new tasks, create additional handoffs unprompted, or
   re-open closed items (E049/E050 optimizer determinism + exact KKT
   enumeration; E041/E042 ill-conditioned QP drift — all closed, artifacts
   reproduce 0 diffs).
5. If this session itself hands off, create its own timestamped durable handoff
   following the established pattern
   (`HANDOFF_YYYY-MM-DDTHH-MM-SSZ_INITIAL_TASK.md` at repo root) and repoint the
   generic symlinks with `python3 scripts/repoint_handoff.py <new-file>`.

---

## Current State (verified at this handoff)

- **Research phase:** complete (E001–E043 executed and logged).
- **Surviving validated strategies:** documented in `ledger/RESEARCH_LEDGER.md`.
- **Canonical baseline:** golden artifacts in `experiments/*.json` are
  authoritative and SHA-256-pinned in `ledger/golden_baseline.json`.
- **Working tree:** clean except `src/__pycache__/cache_keys.cpython-312.pyc`
  (bytecode cache only — no source/experiment/baseline substance changed).
- **HEAD delta vs prior handoff (15:12:32Z):** checkpoint bookkeeping only; no
  changes to `experiments/`, `data/`, `src/`, `scripts/`, or `tests/`.

---

## Verification Commands (Ready to Run)

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min; 8 experiment drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min; quick + 18 more committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full

# Convention robustness only (reads JSONs, no writes)
SEED=42 python3 verify_convention_robustness.py
```

---

## Critical Integrity Notes (Read Before Running)

1. **Golden artifacts are overwritten during verification and restored
   afterward.** Never leave a verification run half-finished.
2. **Recovery if interrupted:**
   - `SEED=42 python3 run_all_verification.py --restore-only`, or
   - `git checkout -- experiments/`, or
   - if `HEAD` already carries a captured run, restore the pinned artifact:
     `git checkout <commit> -- experiments/<file>` where `<commit>` is the last
     one whose SHA-256 matches `ledger/golden_baseline.json`.
3. **Baseline pinning:** re-pin only for a *deliberate* code change that alters
   a published number, and record it in the ledger first (E050 precedent).
   Never re-pin to silence a tolerance violation.
4. **Data cache coverage is enforced:** every `data.download()` call site must
   have a git-tracked parquet in `data/` matching `ledger/data_baseline.json`.
   Add inputs with `python3 scripts/check_data_coverage.py --update`.
5. **Offline reproducibility:** verification runs with
   `QUANT_RESEARCH_OFFLINE=1`; a missing cache entry fails hard instead of
   silently downloading.
6. **Do not commit verification output.** If a run is interrupted, the working
   tree holds driver output instead of goldens — restore before committing.

---

## Handoff Provenance

- **Durable artifact (this session):**
  `HANDOFF_2026-11-29T15-13-31Z_INITIAL_TASK.md` (repo root).
- **Supersedes operationally:** the prior durable handoff
  `handoff_2026-11-29T15-12-32Z_INITIAL_TASK.md` (retained for history).
- **Operational pointers:** repointed with
  `python3 scripts/repoint_handoff.py HANDOFF_2026-11-29T15-13-31Z_INITIAL_TASK.md`.
- This session verified state and refreshed the durable handoff only. No code,
  experiments, ledgers, baselines, or canonical artifacts were modified.

*Handoff written at 2026-11-29T15:13:31Z for durable handoff to the next agentic
work session.*