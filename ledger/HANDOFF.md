# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-24T02-59-15Z
**Request received (UTC):** 2026-12-24T02-59-15Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `e3bc85a9710222c98a4675db8689d50e2e02dc2d`, equal to `origin/main` (`## main...origin/main`, 0 ahead / 0 behind); working tree clean before this handoff. After this handoff, expect `ledger/HANDOFF.md` modified and the new root artifact untracked — both intentional. `.verify_snapshot/ACTIVE.json` and `.verify_reports/` are absent (no live or interrupted verification run). `data/panel.parquet` is absent/untracked. HEAD moves via `chore(kilo): checkpoint agent session` commits — do not trust a hash blindly.
**Durable artifacts:** this canonical copy at `ledger/HANDOFF.md`; identical timestamped root artifact at `handoff_2026-12-24T02-59-15Z_INITIAL_TASK.md`.

**Supersedes:** `handoff_2026-12-24T02-44-14Z_INITIAL_TASK.md` / `ledger/HANDOFF.md` (02:44:14Z, HEAD `f7f2c29d0e35189ee50994e8c86082e6a8f649a5`) and all earlier handoffs (retained for history).

> **Stop condition — read before doing anything:** if the only task supplied to the next session is this handoff request, the task is complete: confirm a handoff timestamped after this session's start exists and is current (this one is), re-confirm the clean tree and the three guards below, report that the handoff was written, and **stop**. Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read `ledger/HANDOFF.md` or this file (identical). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file and every stale alias.
2. Determine whether a substantive task was supplied with this handoff:
   - **If the only task is this handoff:** the task is complete. Re-confirm `git status --short --branch` (clean apart from this handoff's intentional uncommitted artifacts) and that the three guards below still pass. Report that the handoff was written and stop.
   - **If a different substantive task was supplied:** proceed with that task after the baseline check below. If it is verification, use only the commands in step 4. If it is new research, pre-register first per `AGENTS.md`; goalposts are never moved post-hoc.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD (`e3bc85a9710222c98a4675db8689d50e2e02dc2d`, equal to `origin/main`). Check `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live before starting anything that writes `experiments/` or runs a driver. Do not start a verification run while another live run owns the snapshot.
   - **Re-run the three pure-SHA-256 guards and record results verbatim** (re-confirm under current HEAD `e3bc85a9710222c98a4675db8689d50e2e02dc2d`):
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`
   - Provision dependencies in an isolated venv first: system Python 3.12.3 has **no numpy** (`ModuleNotFoundError: No module named 'numpy'`), so `pip install -r requirements.txt` is required before any driver or `check.sh` run. Any check run without dependencies is invalid.
   - Note: `data/panel.parquet` is absent/untracked (carried forward; re-confirmed this session).
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`. If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`. Sensitivity grids are reported, not gated.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input becomes a live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
- **Security:** never commit secrets/keys.

## Handoff instruction

Next agentic session: open `AGENTS.md`, then read this file (or `ledger/HANDOFF.md`, identical). If the only task supplied is this handoff, re-confirm the clean tree and the three guards, report completion and stop; otherwise act on the user's substantive request. Update `ledger/HANDOFF.md` with any new open items before ending the session.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-24T02-59-15Z; this file timestamped 2026-12-24T02-59-15Z; HEAD `e3bc85a9710222c98a4675db8689d50e2e02dc2d` and clean-tree state confirmed live before writing. Supersedes the 2026-12-24T02-44-14Z handoff.
- Changes made by this session: canonical `ledger/HANDOFF.md`, identical root artifact `handoff_2026-12-24T02-59-15Z_INITIAL_TASK.md`, and repointing of generic aliases to the new root artifact via `scripts/repoint_handoff.py`. No ledger research entry appended, no commit made (left for the checkpoint process / explicit direction), no new research or verification run, no new alias names or mirror directories.

(End of file - total 47 lines)
", "filePath">
/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted/handoff_2026-12-24T02-59-15Z_INITIAL_TASK.md