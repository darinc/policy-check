---
name: ws-refresh
description: After a policy is added, changed or removed, rebuild the dictionary, the conflict report, the drawings and the role page, and say what is different from before. Use when a policy has changed or the results may be out of date.
argument-hint: "[sample]"
---
Rebuild every result and report what changed. Write to the person in plain English, briefly. If the argument is `sample`, add `--sample` to every command. On Windows use `python` or `py` if `python3` is missing.

1. Run `python3 check.py list`. If the estimate is over $20, or some files are marked NOT READ, tell the person and ask before going on. The estimate is for reading everything from new: work on policies that did not change is kept, so a refresh after one edit costs much less.
2. Run `python3 check.py refresh` (allow 20 minutes). It runs `names`, `conflicts`, `diagram` and `roles` in turn, then prints what is different from the run before.
3. Tell the person, in this order:
   - New likely conflicts, quoting both sides. These are what the change broke.
   - Conflicts that are gone. These are what the change fixed.
   - Which drawings changed, and any new "Not written" case in them.
   - Open questions about names, if `names` printed any. Put them to the person as `/ws-check-policies` does, and never answer for them. After an answer, run the refresh again.
   - Drawings left over from a policy that was removed.

If a step fails, run the refresh again: finished work is kept. If it fails twice with the same error, look at "If something goes wrong" in README.md.

**Do not** change a policy to make a conflict go away. Report it and let the person decide.
