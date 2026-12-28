---
name: ws-check-policies
description: Check a folder of company policies for names that may mean the same thing and for rules that conflict. Use when asked to check, compare or test the policies.
argument-hint: "[sample]"
---
Work through these steps. If the argument is `sample`, add `--sample` to every command. On Windows use `python` or `py` if `python3` is missing.

1. Run `python3 check.py list`. Tell the person how many policies will be read, the rough cost, and every file marked NOT READ with its reason. If the estimate is over $20, or some files were not read, ask before going on. If there are no policies yet, say where to put them and stop.
2. Run `python3 check.py names` (allow 10 minutes). It prints the questions about names and the names it joined.
3. Put the questions to the person, a few at a time, with the choices: same, A is part of B, B is part of A, different, not sure. For each, say in one line what the policies say about each name. Never answer for them. Save each answer with `python3 check.py answer NUMBER same|a-in-b|b-in-a|different|unsure`.
4. Show the joined names in one short list and ask if any are wrong. Then stop and wait for the reply: do not start step 5 until the person has answered. Fix a wrong one with `python3 check.py answer "NAME 1" "NAME 2" different`.
5. Run `python3 check.py conflicts` (allow 10 minutes). It reads every pair of policies.
6. Read `report.md` in the results folder. Tell the person, in plain words, how many likely conflicts there are and the few that matter most, quoting both sides. Give the path of the report. Say what was not read and which name questions are still open.

If a command stops or fails, run it again: finished work is kept. If it fails twice with the same error, look at "If something goes wrong" in README.md.

The person's time is short. Ask only the questions the tool raised, and keep messages brief.
