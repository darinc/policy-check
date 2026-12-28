# Policy check

Reads a folder of company policies, interviews you to write one, draws one, or lists what they ask of each role. It finds:

- **Names that may mean the same thing,** such as one team called two different things. You answer a short list of questions, once.
- **Rules that conflict,** with both sentences quoted side by side.

## Use it

You need git, Python 3.9 or later, and Claude Code signed in to the account you want to use.

1. Try the made-up sample first. In this folder, start `claude` and type `/ws-check-policies sample`. It takes about a minute. It should ask whether the platform team and the infrastructure group are the same, or join them and ask you to confirm. Then it should find one conflict: 15 or 30 minutes to acknowledge a page.
2. Copy your policies into `policies/`. Word (.docx), PDF, web page, Markdown and text files work. PDF needs the `pdftotext` program.
3. Type `/ws-check-policies` and answer the questions.
4. Read `results/report.md`. The names are in `results/dictionary.md`.

Start with about 20 policies. In a test, 20 pages of about 530 words took about 3 minutes, plus the questions, and $7 to $9 at list prices. Every policy is read against every other, so 40 policies cost about four times as much. The tool shows an estimate before it starts.

## No policy yet? Use the interview

Type `/ws-interview PPP on-call`, using the name of your process. Describe what happens in your own words, or paste what you have. Claude writes a one-page draft, then asks up to five questions about situations the draft does not cover. You can stop at any point.

You get `drafts/NAME.md`: what happens today, conflicts with your other policies, what you did not know, and what was not asked. It is one person's account, so someone with authority still has to approve it. The `.notes.json` file next to it records the words each line came from, and the tool refuses a line without them.

## See a policy as a drawing

Type `/ws-diagram on-call.md`, or `/ws-diagram all`. For each policy you get `results/diagrams/NAME.html`, which opens in a browser and needs internet access to draw, and `NAME.md`, which holds the same drawing as text that GitHub and GitLab show as a picture.

- **Steps that happen in order** become a flow. Each box rests on the policy's own words, listed under the drawing.
- **Rules with no order** become a table: who, must or may, what, and the limit. A policy that is only a list of rules gets the table alone.
- **Paths the policy opens and does not finish** are dashed red boxes, such as a request that is refused, or a limit with nothing said about going over it.

About 10 cents and a few seconds for a page of 500 words.

## See what applies to one role

Type `/ws-role on-call engineer`. You get every step and rule that the policies give that role, from all of them at once, with the policy each came from, its limit, any likely conflict among them, and the cases the policy leaves unwritten. Every role and team is in `results/roles.html`.

- **It uses the shared dictionary,** so a rule written for the "platform team" is also listed for the "infrastructure group" once you have said they are the same. Run `/ws-check-policies` first.
- **A line is listed under who does it,** not under who is asked to approve it.
- **Steps and rules where the policy names no one** are listed at the end.

## After a policy changes

Type `/ws-refresh`. It rebuilds the dictionary, the conflict report, the drawings and the role page, then says what is different: conflicts that are new, conflicts that are gone, and drawings that changed. Work on policies that did not change is kept, so this costs far less than the first run.

## Where the text goes

The policies are sent to Claude, through the account Claude Code is signed in to, and nowhere else. Git ignores `policies/`, `drafts/` and `results/`. Check that your employer allows this use.

## What it does not do

- It does not look for contradictions inside one policy, missing steps, or rules that are wrong.
- The interview can miss gaps. In eight mock interviews it invented nothing and kept every fact, but about one in six of the gaps and extra details planted for it to find never reached the page. Have a second person who does the work read the draft.
- The drawing can be wrong or incomplete. The tool checks each box and rule against the policy's words, but the arrows are a model's reading. On 20 public policy pages, a second reading by a model judged 2 to 4 of about 630 boxes, arrows and rules wrong (nearly all arrows), 2 of about 70 unfinished paths wrongly raised, and 6 or 7 steps or rules left out. Of 17 gaps planted by deleting a sentence, it flagged 6, 7 and 10 in three runs, so a drawing with no dashed boxes does not show that the policy is complete.
- The role page can leave lines out. On the same 20 pages a second reading by a model judged none of 306 lines to be under the wrong role, and 23 lines to belong under a role they were not listed for. About a third of the 407 steps and rules were under no role, because the policy names no one or the line is about a thing.
- It can miss conflicts. In tests with 24 planted conflicts it found 22 or 23, with no false alarms on 12 harmless restatements. Real conflicts are probably harder.
- A model does the reading. Check each quote in its policy before acting on it.

## If something goes wrong

- **It stopped halfway:** run the same command again. Finished work is kept.
- **The model is not available:** some company accounts use other model names. Set `POLICY_MODEL=opus` and start `claude` again.
- **It says you are not signed in, but Claude Code works:** your sign-in may be in your Claude settings, which the tool ignores by default. Set `POLICY_CLAUDE_SETTINGS=user`.
- **Too many requests:** set `POLICY_PARALLEL=4`.
- **Windows:** not tested.
