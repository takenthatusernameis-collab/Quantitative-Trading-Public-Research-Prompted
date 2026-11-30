# Agentic Work Session Handoff — INITIAL TASK

**Timestamp**: 2026-11-30T02:25:48Z
**Session ID**: Initial handoff created for next agentic work session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Git branch**: main

## Initial Task for the Next Session

You are resuming an independent, reproducible quantitative-strategy research
project (2014–2026 US equities, futures, macro). The research phase is
**complete (E001–E043)**; surviving validated strategies live in
`ledger/RESEARCH_LEDGER.md`. Your job on entry is to **orient, verify the
baseline is intact, and then continue only from a clean, green state** — do not
start new experiments until the baseline checks pass.

Concretely, do the following in order:

1. **Confirm baseline integrity first.**
   ```bash
   SEED=42 bash scripts/check.sh      # or: make check
   ```
   This runs the fast convention-robustness check plus the golden-baseline
   guards (`check_goldens_clean.py`, `check_golden_baseline.py`). If it reports
   a golden mismatch or a stale `.verify_snapshot/`, **stop and recover before
   anything else**:
   ```bash
   SEED=42 python3 run_all_verification.py --restore-only
   # or, if HEAD already carries a captured run:
   git checkout <last-good-commit> -- experiments/<file>
   ```
   Never commit verification output over the canonical goldens.

2. **Run the quick full verification** to confirm drivers reproduce:
   ```bash
   SEED=42 python3 run_all_verification.py     # ~8 min; or make verify-quick
   ```
   Extend to `--extended` (~21 min) or `--full` (~15 min) only if you need the
   full driver grid. A verification run must never be left half-finished.

3. **Read the ledger** (`ledger/RESEARCH_LEDGER.md`) and `research_state/` to
   reconstruct current status, open items, and the standing dispositions
   (notably: do **not** re-pin E041/E042/E029/E030 goldens to silence
   tolerance noise — there is no remaining violation; re-pin only for a
   deliberate, ledger-recorded code change).

4. **Only then** pick up the next concrete task. If no new task is specified by
   the user, the default is to leave the tree clean and green (no uncommitted
   changes except gitignored caches) and write the next handoff.

## Key Commands

```bash
SEED=42 bash scripts/check.sh                          # fast check (~seconds)
SEED=42 python3 run_all_verification.py                # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended     # +18 drivers (~21 min)
SEED=42 python3 run_all_verification.py --full         # E042 n_sim=50 + grid (~15 min)
SEED=42 python3 run_all_verification.py --restore-only # recover goldens
SEED=42 python3 verify_convention_robustness.py        # convention only, no writes
```

## Standing Rules (do not violate)

- **Seed**: always `SEED=42`.
- **Goldens**: `experiments/*.json` are canonical; verification restores them.
  Never commit a run that overwrote them.
- **Pre-registration**: never move goalposts post-hoc; sensitivity grids are
  reported, not gated.
- **Data**: cached parquet in `data/` is pinned; the suite runs offline
  (`QUANT_RESEARCH_OFFLINE=1`). A missing cache entry fails hard — do not add
  unpinned network inputs.
- **No separate linter**: run `python3 -m py_compile` on changed files.

## Files to Reference

- `AGENTS.md` — project commands & conventions
- `ledger/RESEARCH_LEDGER.md` — surviving validated strategies + dispositions
- `ledger/golden_baseline.json` — SHA-256 fingerprints of golden artifacts
- `ledger/data_baseline.json` — pinned data inputs
- `scripts/check.sh`, `run_all_verification.py` — verification entry points
- `handoff_CURRENT.md` — symlink to the latest handoff (this file)

---
*Durable handoff for continuity between agentic work sessions. If you are the
next session, start at step 1 above.*