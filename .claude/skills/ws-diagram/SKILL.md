---
name: ws-diagram
description: Draw a policy or an interview draft as a flow of its steps and a table of its other rules, and mark the paths it leaves unfinished. Use when asked for a diagram, flowchart, drawing or picture of a policy or process.
argument-hint: "[policy file, all, or sample]"
---
Draw what a policy says, and show where it stops short. Write to the person in plain English, briefly. On Windows use `python` or `py` if `python3` is missing.

1. **Find what to draw.**
   - A name: find the file in `policies/` or `drafts/`. If two files fit, ask which.
   - `all`: every policy. Run `python3 check.py list` first. A page of about 500 words costs about 10 cents, so ask before drawing more than 50.
   - `sample`: the made-up policies. Add `--sample` to the command.
   - Nothing: list the policies and drafts, and ask which one.
2. **Draw it.** Run `python3 check.py diagram FILE` (allow 5 minutes), or with no file for all of them. For each policy it writes three files in the results folder under `diagrams/`, and prints the paths the policy leaves unfinished.
3. **Tell the person what came out,** in this order:
   - Where the drawing is. `NAME.html` opens in a browser and needs internet access to draw. `NAME.md` holds the same drawing as text, which GitHub, GitLab and many editors show as a picture.
   - The unfinished paths, the most harmful first, each as a short question. Give at most five and say how many more are in the file.
   - How many sentences of the policy are not in the drawing, and that the list is at the bottom of the file. If any of them reads like a step or a rule, say which.
   - That the tool checks each box and rule against the policy's own words, but not the arrows. The order of the steps is a model's reading, so the person should check it.

**What each part of the drawing means:**

- A solid box is a step or a question that the policy states. The table "Where each one comes from" gives the words behind it.
- A dashed red box is a path the policy opens and does not finish, such as a request that is refused.
- The rules table holds the rules that have no order. Its "Not written" column, when present, is a case a rule raises and the policy does not finish, such as going over a limit.
- A policy that is only a list of rules has no flow, only the table.

**Do not:**

- Change the policy, or settle an unfinished path yourself. For an interview draft, you may add an unfinished path to its "Still open" section if the person asks.
- Edit a drawing by hand. If a box or arrow is wrong, show the person the sentence it came from. A wrong arrow often means the sentence can be read two ways, and the fix belongs in the policy.
- Call a policy complete because its drawing has no dashed boxes. In tests the tool found 6 to 10 of the 17 gaps planted for it.
