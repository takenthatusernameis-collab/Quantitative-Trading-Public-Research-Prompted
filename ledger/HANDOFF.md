# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T19:17:34Z
**Session**: Initial task message for next agentic work session
**Durable artifact**: `HANDOFF_2026-11-29T19-17-34Z_INITIAL_TASK.md` (canonical aliases repointed in place)

## Project State
- Research phase complete (E001–E043); history through E784 in `ledger/RESEARCH_LEDGER.md`.
- **Golden baseline is CLEAN at HEAD `291a2afa`** (`check_golden_baseline.py` = ALL 107 MATCH; `check_goldens_clean.py` PASS; `check_data_coverage.py` PASS 35 inputs; experiments/ledger/data diff empty). HEAD == `origin/main` (`0 0`), 1 commit ahead of prior handoff HEAD `cd521da7`.
- No `.verify_snapshot/` / `.verify_reports/` — no live or interrupted verification run.
- **Env gap**: numpy/pandas not importable — run `pip install -r requirements.txt` first.

## Immediate Next Steps (real work, not another handoff refresh)
1. `pip install -r requirements.txt`
2. `SEED=42 python3 run_all_verification.py --extended` (expect 0 differences; do not re-pin)
3. Confirm E041/E042 tangency-QP drift stays closed without re-pinning (E049/E050)
4. *Propose* (do not execute) a handoff-file cleanup — tree is ~94.7% handoff artifacts (9,801 files)
5. Only then: next untested candidate via `ledger/PRIORITIZATION.md` (v1.2.7)

## Do NOT
- Do NOT manufacture another `HANDOFF_*`/`handoff_*` refresh as the deliverable (E652–E784 loop).
- Do NOT run `repoint_handoff.py`, create mirror dirs, or add new alias names.
- Do NOT re-pin baselines or commit verification output. Do NOT commit unless explicitly asked.

## Key Commands
```bash
SEED=42 bash scripts/check.sh
SEED=42 python3 run_all_verification.py            # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended # ~21 min
SEED=42 python3 run_all_verification.py --full      # ~15 min + E042 n_sim=50
```

## Important Notes
- Golden artifacts in `experiments/` are restored after each verification run.
- Data cache pinned vintages 2026-10-11 / 2026-10-12; E029 fundamentals pinned in `data/fundamentals/`.
- Optimizer uses exact KKT active-set enumeration (E050), bit-reproducible.

---
*Durable across sessions. Bookkeeping, not the deliverable — the deliverable is real work.*
