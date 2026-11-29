# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T19:20:20Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `cbb76af4`
**Working tree:** only ignored `src/__pycache__/cache_keys.cpython-312.pyc` shows modified. No `.verify_snapshot/` — no live or interrupted verification run. Golden baseline clean vs `ledger/golden_baseline.json` (107 pinned artifacts) per prior session; no re-pin performed.

## Initial Task (run in order, then stop)

1. Confirm no active verification run — `.verify_snapshot/` must not exist.
2. Provision deps — `python3 -m pip install -r requirements.txt` (numpy missing in this env).
3. Re-confirm baseline clean — `SEED=42 python3 scripts/check_golden_baseline.py` → 107/107 match.
4. Record the recovery in the ledger — add entry **E783** to `ledger/RESEARCH_LEDGER.md` (missing bookkeeping for the fix already in HEAD).
5. Confirm data coverage — `SEED=42 python3 scripts/check_data_coverage.py` (35 inputs).
6. Fast sanity check — `SEED=42 bash scripts/check.sh`.
7. Surface state to user; commit ONLY if asked.

## Real-work task list

1. Record the recovery in the ledger (E783).
2. Run real verification — `SEED=42 python3 run_all_verification.py --extended` (~21 min). Confirm E041/E042 tangency-QP drift stays closed (0 differences) without re-pinning.
3. If extended run is clean, research is genuinely done (E001–E043). Say so and stop.
4. Propose (do not execute) a handoff-file cleanup. ~9,790 of ~10,335 tracked files (~94.7%) are handoff artifacts. Draft a removal plan; surface for approval.

## Key Constraints

- `experiments/*.json` are committed goldens — never re-pin to silence drift; never commit verification output; never leave a run half-finished.
- Golden baseline: `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json` (107 artifacts). Data coverage: `scripts/check_data_coverage.py` vs `ledger/data_baseline.json` (35 inputs).
- Always `SEED=42`. Close-to-close is v1.2.3 primary convention.
- Do not commit unless explicitly asked.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 python3 scripts/check_data_coverage.py
SEED=42 bash scripts/check.sh
```

*Created at the user's explicit request ("Leave a timestamped clear initial task message for the next agentic work session in a durable handoff") at 2026-11-29T19:20:20Z. No golden/data baseline re-pinned, no verification suite run, no commit made.*