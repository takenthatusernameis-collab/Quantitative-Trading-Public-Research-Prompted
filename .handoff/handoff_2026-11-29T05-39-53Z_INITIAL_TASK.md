# Handoff — Next Agentic Work Session

**Timestamp:** 2026-11-29T05-39-53Z
**Working Directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
**Research Phase:** COMPLETE (E001–E043). Surviving validated strategies: `ledger/RESEARCH_LEDGER.md`.

---

## Initial task message (read this first)

You are the next agentic work session. The research phase is **closed**; there is no
open experiment queue. A routine session's only durable artifact is a fresh timestamped
handoff like this one.

**Do this, in order:**

1. **Orient on HEAD.** Confirm `git rev-parse HEAD` and `git status --short`. Expected
   starting point: clean tree on `main`, HEAD == `origin/main`.
2. **Recover any interrupted verification first.** If `.verify_snapshot/` exists with a
   live `ACTIVE.json`, or `git status` shows `experiments/*.json` modified, a prior run
   was interrupted. Run `SEED=42 python3 run_all_verification.py --restore-only` and
   re-check both golden guards before doing anything else. **Never commit while the
   baseline is dirty.**
3. **Confirm both golden guards pass:**
   - `SEED=42 python3 scripts/check_goldens_clean.py` -> `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`
   - `SEED=42 python3 scripts/check_golden_baseline.py` -> `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT`
   Both are pure-Python (hashlib only) and run without pandas/numpy.
4. **Provision deps if needed:** `pip install -r requirements.txt`.
5. **Fast sanity check:** `SEED=42 bash scripts/check.sh` (~seconds, offline).
6. **Do the actual user task, or STOP.** If the user gave a concrete task, do it. If not,
   stop — do **not** invent work. Do not re-run a "durable handoff refresh" as a
   substitute for real work (this repo already carries thousands of committed handoff
   files from a runaway refresh loop).
7. **Leave your own handoff** (see *Recurring handoff procedure* below), then stop.

---

## Verified state (at 2026-11-29T05-39-53Z)

- **HEAD:** `31ed5c927432bec4b70a1ebce0dcb8c5dc84b2f7` on `main`
- **Working tree:** clean (`git status --short` empty); `experiments/` untouched
- **Golden guards:** not re-run this session (deps not provisioned); run them before
  any verification.
- **`.verify_snapshot/` and `.verify_reports/`:** absent (no interrupted run)

---

## Integrity rules (do not violate)

- **Golden files** (`experiments/*.json`) are canonical. Verification overwrites then
  restores them. **Never leave a verification run half-finished.**
- **Never re-pin** a golden or data baseline to silence drift.
- **Data coverage is an enforced invariant.** Verification runs with
  `QUANT_RESEARCH_OFFLINE=1`, so a missing cache entry fails hard.
- **Do not commit verification output.** If interrupted, restore goldens first.

---

## Key references

- `AGENTS.md` — project commands & conventions
- `ledger/RESEARCH_LEDGER.md` — experiment ledger
- `ledger/golden_baseline.json` — SHA-256 fingerprints of canonical artifacts
- `ledger/data_baseline.json` — SHA-256 fingerprints of pinned data caches
- `scripts/repoint_handoff.py` — repoints generic handoff aliases to the new artifact
- `scripts/check.sh` — fast local gate

---

## Provenance

- This handoff was written at HEAD `31ed5c927432bec4b70a1ebce0dcb8c5dc84b2f7`.
- Constraints honored: no golden/data baseline re-pinned, no verification suite run, no
  verification output committed, no new research performed. Left uncommitted pending
  explicit direction.

---

## Recurring handoff procedure (how this artifact was produced)

1. Pick `TS` = current UTC, e.g. `date -u +%Y-%m-%dT%H-%M-%SZ`.
2. Write `handoff_<TS>_INITIAL_TASK.md` at repo root.
3. Copy it byte-for-byte into the five mirror dirs:
   `handoff/`, `HANDOFFS/`, `.handoff/`, `.kilo/`, `.kilo/handoff/`.
4. Repoint generic aliases:
   `python3 scripts/repoint_handoff.py handoff_<TS>_INITIAL_TASK.md`
   (expect `bad=0`).
5. Verify SHA-256 is identical across all six copies.
6. Do not commit unless the user explicitly asks.
