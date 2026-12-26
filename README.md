# Policy check

Reads a folder of company policies and finds:

- **Names that may mean the same thing,** such as one team called two different things. You answer a short list of questions, once.
- **Rules that conflict,** with both sentences quoted side by side.

## Use it

You need git, Python 3.9 or later, and Claude Code signed in to the account you want to use.

1. Try the made-up sample first. In this folder, start `claude` and type `/check-policies sample`. It takes about a minute. It should ask whether the platform team and the infrastructure group are the same, or join them and ask you to confirm. Then it should find one conflict: 15 or 30 minutes to acknowledge a page.
2. Copy your policies into `policies/`. Word (.docx), PDF, web page, Markdown and text files work. PDF needs the `pdftotext` program.
3. Type `/check-policies` and answer the questions.
4. Read `results/report.md`. The names are in `results/dictionary.md`.

Start with about 20 policies. In a test, 20 pages of about 530 words took about 3 minutes, plus the questions, and $7 to $9 at list prices. Every policy is read against every other, so 40 policies cost about four times as much. The tool shows an estimate before it starts.

## Where the text goes

The policies are sent to Claude, through the account Claude Code is signed in to, and nowhere else. Git ignores `policies/` and `results/`. Check that your employer allows this use.

## What it does not do

- It does not look for contradictions inside one policy, missing steps, or rules that are wrong.
- It can miss conflicts. In tests with 24 planted conflicts it found 22 or 23, with no false alarms on 12 harmless restatements. Real conflicts are probably harder.
- A model does the reading. Check each quote in its policy before acting on it.

## If something goes wrong

- **It stopped halfway:** run the same command again. Finished work is kept.
- **The model is not available:** some company accounts use other model names. Set `POLICY_MODEL=opus` and start `claude` again.
- **It says you are not signed in, but Claude Code works:** your sign-in may be in your Claude settings, which the tool ignores by default. Set `POLICY_CLAUDE_SETTINGS=user`.
- **Too many requests:** set `POLICY_PARALLEL=4`.
- **Windows:** not tested.
