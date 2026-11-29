# Handoff — Next Agentic Work Session

**Timestamp:** 2026-11-29T07-38-41Z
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

## Recurring handoff procedure

Create a new file `.kilo/handoff/handoff_<UTC timestamp>_INITIAL_TASK.md` (timestamp
format `YYYY-MM-DDTHH-MM-SSZ`, hyphens in time) containing this same template with
the timestamp updated, then stop. Do not modify any other files.

Handoff created: 2026-11-29T07-38-41Z
"
filePath: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted/.kilo/handoff/handoff_2026-11-29T07-38-41Z_INITIAL_TASK.md