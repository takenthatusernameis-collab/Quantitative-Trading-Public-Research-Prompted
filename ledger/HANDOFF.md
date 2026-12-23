# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-23T17:57:30Z
**Request received (UTC):** 2026-12-23T17:57:30Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `81ebd5102e45d12e20eb8aefc0507fbddb0716ab` (equal to `origin/main`; working tree clean before this handoff's intentional edits).

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Ignore all other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` files except the latest one you are pointed at.
2. Determine whether a substantive task was supplied with this handoff:
   - **If the only task is this handoff:** the task is complete. Re-confirm `git status --short --branch` (clean apart from this handoff's intentional uncommitted artifacts). Report that the handoff was written and stop. Do not create another handoff, append a ledger research entry, run the verification suite, or invent work.
   - **If a different substantive task was supplied:** proceed with that task after the baseline check below.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD (`81ebd510`).
   - Re-run the three pure-SHA-256 guards:
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`
   - Provision dependencies in an isolated venv first: system Python 3.12.3 has no numpy, so `pip install -r requirements.txt` is required before any driver or `check.sh` run.
   - Note: `data/panel.parquet` is absent/untracked (known carry-forward).
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`. If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only`. Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`. Sensitivity grids are reported, not gated.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run.
- **Closed — do not reopen:** E049/E050 optimizer determinism and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`).
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents; a maintainer must create it from the template via the GitHub UI.
- **Security:** never commit secrets/keys.

## "Done" criteria for this handoff

1. This handoff file `handoff_2026-12-23T17-57-30Z_INITIAL_TASK.md` exists and is readable; it names the current HEAD (`81ebd510`).
2. No experiments were run, no goldens/baselines were re-pinned, no verification output was committed.
3. If no substantive task was supplied, the next session reports completion and stops; it does not manufacture another handoff as a substitute for work.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-23T17:57:30Z. HEAD `81ebd510` and clean-tree state confirmed live before writing. Supersedes the 2026-12-23T17:53:55Z handoff.
- Changes made by this session: one root file `handoff_2026-12-23T17-57-30Z_INITIAL_TASK.md` (and identical canonical copy at `ledger/HANDOFF.md`). No ledger research entry appended, no commit made, no new research or verification run.

(End of file)
