# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T22:13:11Z
**Session**: Initial task message for next agentic work session
**Durable artifact**: `handoff_2026-11-29T22-13-11Z_INITIAL_TASK.md` (repo root)

## Project State
- Research phase complete (E001–E043); surviving validated strategies in `ledger/RESEARCH_LEDGER.md`.
- HEAD == origin/main == `b097b41b0cfe4f15416e71ba0503f2999d9bb046`; `experiments/`, `data/`, `ledger/` clean; only `src/__pycache__/` bytecode modified.
- Guards PASS live at 2026-11-29T22:13:11Z: goldens clean, 107 pinned goldens match baseline, 35 pinned data inputs present/tracked/unchanged.
- No `.verify_snapshot/` — no live or interrupted verification run.
- **Env gap**: `numpy`/`pandas` not importable — run `pip install -r requirements.txt` first.

## Immediate Next Steps
1. `pip install -r requirements.txt`
2. `scripts/check_goldens_clean.py` + `scripts/check_golden_baseline.py` (confirm goldens match `ledger/golden_baseline.json`)
3. Read `ledger/RESEARCH_LEDGER.md` for open items
4. Optionally `SEED=42 bash scripts/check.sh` — only if the user directs it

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