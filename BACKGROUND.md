# What was learned before this kit

**The goal:** people write policy in plain English, a model helps find what is unclear, and all the policies can be checked together. Nobody should have to learn a notation.

**What was tried,** on 20 public policy pages with planted conflicts and renamed teams (December 2026):

- **Turning the prose into hidden rules for a solver.** It found 19 and 17 of 24 planted conflicts and missed its pass mark. Only 363 of 637 rules were judged fully right. Rules such as "ask for an exception over $300" and "over $350" were often translated in shapes that never collide.
- **A model reading two pages at a time.** It found 24 and 24, or 23 and 23 when given a dictionary, with no false alarms.
- **A shared dictionary of names.** All 6 renamed teams or systems were joined or asked about, and none of 4 look-alike teams was joined by mistake.

So this kit keeps the prose as the source, builds the dictionary, and finds conflicts by reading. It leaves the hidden rules out.

**The interview** was tested on eight mock interviews with Claude playing the person (December 2026). No page held an invented line, all facts the person stated were kept, all five planted conflicts were listed, and no interview went past five questions, though some questions had two parts. Of the unprompted facts and unknowns planted for it to find, 33 of 40 reached the page as a fact or an open question. Claude also did the scoring; no real person has been interviewed yet.

**The drawing** was tested on the same 20 public pages (December 2026). A model plans the boxes, arrows, rules and unfinished paths; code checks that each box and rule quotes the page, that every decision has two ways out, and then writes the drawing itself. All 36 flows drew without error. A second reading by a model judged 4 of 629 boxes, arrows and rules wrong, all of them arrows giving an order the page does not give; 2 of 70 unfinished paths were wrongly raised; 6 steps or rules were left out. To test the unfinished paths, a model deleted one sentence from each of 17 pages so that a path was opened and not finished. The drawing flagged 7 of the 17 in one run and 10 in another. The arrows are the weak point: nothing checks them but a person. No person has checked the scoring.

**Not known yet:** how it does on real company policies, on far more than 20 pages, or on conflicts messier than single planted sentences. The planted conflicts were written and scored by models; no person checked them.

**Still worth trying:** exact checks for amounts, deadlines and approvers once they translate reliably, and tests that walk a situation through the policies.
