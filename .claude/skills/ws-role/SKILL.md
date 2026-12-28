---
name: ws-role
description: Show what every policy asks of one role or team, gathered in one place. Use when asked what applies to a role, what a team must do, or for a view of the policies by role.
argument-hint: "[role or team name, all, or sample]"
---
Gather what the policies ask of a role or team. Write to the person in plain English, briefly. If the argument is `sample`, add `--sample` to every command. On Windows use `python` or `py` if `python3` is missing.

1. **Find the role.** With no name, or `all`, run `python3 check.py roles` and list the roles and teams it found, then ask which one the person wants. With a name, go to step 2.
2. **Gather.** Run `python3 check.py roles NAME` (allow 5 minutes). It prints that role's lines and writes every role to `roles.html` and `roles.md` in the results folder.
   - If it says to run `names` first, the policies are new or have changed. Say so, and run `/ws-refresh` if the person agrees.
   - If it finds no such role, show the names it lists and ask which is meant.
3. **Tell the person what came out,** in this order:
   - Likely conflicts in this role's lines, quoting both sides.
   - What the role must and must not do, then what it may do, each with its policy and limit. Give at most ten lines and say how many more are in the file.
   - The cases marked "Not written", as short questions.
   - Where the full page is.

**How to read the page:**

- Names that the shared dictionary joined share one heading. "Also written" lists them. If two names were joined wrongly, fix it with `python3 check.py answer "NAME 1" "NAME 2" different` and run `/ws-refresh`.
- A line is listed under who does it, not under who is asked. "Get the manager's approval" is under the person asking, not under the manager.
- A rule written for everyone, such as all staff, is only under that name. Name those headings so the person can read them too, and keep their lines apart from the role's own.
- "Part of" means the role belongs to a team. What is listed for the team may apply to the role.
- "No one named" at the end of the page holds steps and rules where the policy does not say who they are for. Each one is a question for the policy's owner.

**Do not:**

- Add a duty that is not on the page, or decide that a rule for one role covers another.
- Change a policy. Report what you find.
- Call the list complete. A model read each policy and chose who each line is for, so the person should check a line against its policy before relying on it.
