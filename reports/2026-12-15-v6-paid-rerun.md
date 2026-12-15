# 2026-12-15 — v6 paid rerun and guard-harness repair

## Done
- Paid rerun of the 17 test documents with the current reader instructions. Spend $65.19 against the $70 cap: pilot $2.62, run $39.23, first patch $9.73 (invalid), second patch $13.61.
- 17 documents processed: 13 read, 4 scanned/unreadable. 8,840 final rows. Results on branch rerun-v6-2026-12, draft PR #8 (not merged).
- EVAL_REPORT_v6.md shows pre-patch totals (7,881); the PR explains this.
- Added a resume option to corpus-eval (branch claude/corpus-eval-resume-2026-12, owner approved).
- Found the cause of planted defects left in source: overlapping runs of the guard harness, started by the Stop hook running verify.sh at the end of every session turn.
- Guard-harness fix (lock, in-memory originals) merged into claude/project-thread-oih9c6.
- verify.sh removed from the Stop hook (owner approved 2026-12-15).

## Decided
- verify.sh is now run by hand, one run at a time, never from a hook.

## Blocked
- verify.sh still fails other checks (V2/V3/V4/V8/rubric). They belong to the repair checklist, not to this run.

## Next
- Cloud side runs the accuracy audit on PR #8.
- Confirm the merged guard harness with a single solo run, then commit the settings change.
