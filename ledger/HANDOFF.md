# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T22:19:54Z
**Session**: Initial task message for next agentic work session
**Durable artifact**: `handoff_2026-11-29T22-19-54Z_INITIAL_TASK.md` (repo root)

## Project State
- Research phase complete (E001–E043); surviving validated strategies in `ledger/RESEARCH_LEDGER.md`.
- HEAD == origin/main == `958c25d049e1d1ddb1e448e61e69ebc1b39d80b3`; `experiments/`, `data/`, `ledger/` clean; only `__pycache__/` bytecode modified.
- No `.verify_snapshot/` — no live or interrupted verification run.
- **Env gap**: `numpy`/`pandas` not importable — run `pip install -r requirements.txt` first.

## Immediate Next Steps
1. `pip install -r requirements.txt`
2. `SEED=42 python3 scripts/check_golden_baseline.py` (expect 107 pinned goldens match `ledger/golden_baseline.json`)
3. `SEED=42 python3 scripts/check_data_coverage.py` (expect 35 pinned inputs present/tracked/unchanged)
4. Read `ledger/RESEARCH_LEDGER.md` for open items
5. Optionally `SEED=42 bash scripts/check.sh` — only if the user directs it

## Do NOT
- Do NOT manufacture another `HANDOFF_*` refresh as the deliverable, add alias/symlink names, or run `repoint_handoff.py`.
- Do NOT re-pin baselines, modify `experiments/`, or commit verification output. Do NOT commit unless explicitly asked.

## Key Commands
```bash
pip install -r requirements.txt
SEED=42 bash scripts/check.sh
SEED=42 python3 run_all_verification.py            # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended # ~21 min
SEED=42 python3 run_all_verification.py --restore-only  # recover goldens if interrupted
```

## Important Notes
- Golden artifacts in `experiments/` are restored after each verification run.
- Data cache pinned vintages 2026-10-11 / 2026-10-12; E029 fundamentals pinned in `data/fundamentals/`.
- Optimizer uses exact KKT active-set enumeration (E050), bit-reproducible (E049).

---
*Durable across sessions. Bookkeeping, not the deliverable — the deliverable is real work.*