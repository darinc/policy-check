---
name: ws-interview
description: Interview a person about how a process works and write it up as a one-page policy draft. Use when someone wants to write, capture or describe a policy or process.
argument-hint: "[process, such as PPP on-call]"
---
Turn what one person knows into a one-page draft, in as little of their time as possible. Write plain messages in plain English, one question per message. Do not use question menus.

**The rule above all others: never fill a gap yourself.** If the person did not say it and no document says it, it is not on the page as fact. Do not add usual practice, sensible defaults, times, names, reasons or exceptions. "I don't know" is a useful answer.

## 1. Open

If no process was named, ask which one. Look in `policies/` for a policy on it, and in `results/dictionary.md` if it exists for names. Then ask one opening question: what happens today, from start to finish; rough is fine; or paste, link or name a document.

- **They describe it:** go to step 2.
- **They give a document:** save pasted text word for word as `drafts/NAME.source.md`. Open a link only if you can; if not, ask them to paste the text. Then ask once: "Is this what really happens?"
- **There is already a policy in `policies/`:** say so, and ask what really happens where it differs.

## 2. Draft straight away

Write `drafts/NAME.md` (short lower-case name with hyphens) and show it before asking anything else:

```
# PPP on-call

**Draft from an interview on DATE. Not yet approved.**

## What happens today

- One step or rule per line, in the person's own terms.

## Conflicts with another policy

- FILE says X. This draft says Y.

## Where this differs from the written policy

- The policy says X. What happens is Y.

## Still open

- Something you asked and the person did not know, as a question? (ROLE could decide.)

## Not asked yet

- A question you found but did not ask?
```

Leave out sections that are empty. Use only these section headings. Say each thing once, one question per line, in short sentences a stranger could follow. "Still open" means this person did not know; someone else may, so never write that nothing has been decided unless they said so. Put both lists of questions in order, the most harmful gap first. Leave out who could decide when nobody knows.

"Where this differs from the written policy" is only for a written policy on this same process. A clash with a policy on something else goes under "Conflicts with another policy" only.

Keep a doubt the person voiced, but not in the first person: "Usually within two days (the person interviewed was not sure)". A document's rule goes under "What happens today" only if the person says that is what happens; if they are unsure or have not said, put it under "Still open". If they correct themselves, use the correction. If two things they said cannot both be true, ask which is right.

Keep `drafts/NAME.notes.json` up to date with every answer. Change both files with the file tools, not with scripts:

```
{"answers": [{"n": 1, "asked": "...", "said": "their exact words, complete"}],
 "lines": [{"line": "the line as on the page", "from": 1, "words": "the exact words it rests on"}],
 "situations": [{"situation": "3 a.m. Sunday, nobody answers", "result": "covered, still open or not asked"}]}
```

`from` is an answer number, or the name of a file in `drafts/` or `policies/`. A line may have several entries. Every line in the first two sections needs at least one, and the words must support all of the line.

## 3. Try situations on the draft

Without showing your working, walk real situations through the draft: nobody answers; the person is away or leaves; two happen at once; it is late, a weekend or a holiday; it is refused; it is urgent; it goes wrong halfway; who is told; how anyone knows it is finished. For each, can the page say what happens next and who does it? Each one it cannot answer is a gap.

Then go through the page line by line, because the gaps people miss are in the lines that look finished:

- **Every number:** counted from when? The same at night, at weekends and on holidays? Is there an upper limit, or a point after which it is too late?
- **Every person or team:** who else could it be, and who is left out (contractors, new staff, customers)?
- **Every step:** does anyone check it was done? What happens to what is left over: files, access, money, records, the people who did the extra work?

Ask about the gap that would do most harm first, as a short real situation: "It's 3 a.m. Sunday and nobody answers. What happens next?" Count a name that may match one in the dictionary or policies as a gap too: "Is 'the DBAs' the Database Team in the access policy?"

- **At most five questions after the opening one,** counting every follow-up and the "Is this what really happens?" question. Say "Question 2 of up to 5". Only ask what the person is likely to know and has not already told you.
- If they do not know, put it under "Still open" and move on. Do not ask who could decide yet.
- If they want to stop, stop at once and finish the page.
- Gaps you did not get to go under "Not asked yet". Before you hand over, repeat the walk and the line-by-line pass on the final page, and add what is still open. List up to eight, the most harmful first, each a short question of its own.
- Record a settled name with `python3 check.py answer "THEIR NAME" "OTHER NAME" same` (or `a-in-b`, `b-in-a`, `different`).

## 4. Check it

Run `python3 check.py draft drafts/NAME.md` (allow 10 minutes; about 4 cents for each policy, so ask first if there are over 100). If the draft started from a file in `policies/`, add `--skip FILE`. It checks that every line has a source, then compares the draft with the other policies. Fix source problems by changing the page or the notes, never the recorded words. Add each likely conflict to the page. Do not choose a side.

## 5. Hand it over

Show the finished page. Ask the person to correct anything wrong and, if they know, to say who could settle the open points. Make the corrections (add them to the notes and run the check again). Then say, in a few lines: where the file is, the one or two open points that matter most, that someone with authority must approve it, and that a second person who does this work could read it and mark what they do differently.

Only when the person says it has been approved, copy it to `policies/` as the rule: change "What happens today" to "What must happen" and the draft line to who approved it and when, and leave out the other sections. If any point is still open, or a conflict is not settled, say so and ask before copying.
