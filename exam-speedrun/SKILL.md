---
name: "exam-speedrun"
description: "Turn upcoming exam sections into a fun one-sitting speedrun study page: bite-sized lessons that replace the textbook, quests, flash cards, cheat-sheet loot and a mock-exam boss."
---

# Exam Speedrun

Builds Noah's preferred way to learn a block of course material for an exam: one interactive page, done in a single sitting, that teaches everything from zero in small bites, drills it with real textbook exercises, and ends with a mock exam in the real exam's format. Use it whenever he names exam sections/chapters to study, or asks to "learn this the speedrun way."

## 1. Gather the material (before building anything)

1. **Exam format.** Find a past exam, practice exam, or solution key (check the Project files; scanned PDFs: render pages with `pdftoppm -r 70 -png` and look at them). Record: number of questions, question type (full proofs / MC / free response / computation), whether questions come straight from textbook exercises, whether a cheat sheet is allowed, time limit. If nothing exists, ask one short question about the format.
2. **Content.** Read every assigned section of the textbook in full: definitions, theorems, lemmas, worked examples, and the exercise list. Note which exercises are starred / have solutions in the back. Note page numbers.
3. **Prerequisites.** Identify the earlier ideas the sections lean on; these become the warm-up world.

## 2. Plan the run

- One **world per section**, plus **World 0 warm-up** (prereq refresher + cheat-sheet setup, ~10 min).
- Time per world: 35–50 min depending on weight. Insert **save points** (breaks): ~10 min after every 2 worlds, one ~20 min food break mid-run. Then **Final boss** (mock exam, time ≈ real exam) and a 15-min **victory lap** (polish cheat sheet). Target total ≈ 5–6 h; state the total.
- Per world, choose from the textbook exercises:
  - **Core quests** (4–6): the most exam-like problems, favoring starred ones (self-checkable). Include one quick warm-check where useful and one "callback" problem linking to an earlier section.
  - **Bonus quests** (2–3): for when ahead of the timer.
  - Paraphrase each exercise in one line; keep its book number; flag starred.
  - **Match the source's question format.** If a practice question you pull from is multiple choice, its quest is MC too: keep the stem and list every original answer choice under it, lettered as in the source ((A)–(E) or (a)–(e)), copied in full. If a source question is free response (proof, show-your-work, fill-in), keep it free response: no invented choices. Mixed sources stay mixed, question by question.
  - Every quest gets a checked answer (verify it) in a tap-to-open reveal: for MC, the correct letter plus the expression or key step; for free response, the final result or key move.
  - Quest entry format: `[id, paraphrase, starred, answer, choices]`. `answer` is a string; `choices` is an array of already-lettered strings, given only for MC sources and omitted for free response.
- **Boss:** a mock exam matching the real format exactly (same number and type of questions, one per topic area), using exercises **not** used anywhere in the quests. If the real exam is multiple choice, each boss problem lists five lettered choices (in the problem string, joined with `<br>`) with plausible distractors, and its key move starts with the correct letter; if it is free response, give no choices. For each, write a "key move" (concise solution sketch) revealed after attempting, and a 0–4 self-grade.
- Verify every math claim, identity, example and answer you write (compute it). Never invent exercise numbers.

## 3. Write the lessons (this replaces the textbook — the most important part)

Noah's attention drifts when a lot of complex information arrives at once or when the formal version comes first. Every section gets **4–6 "bites"**, shown one at a time. Each bite:

- **t — title:** a hook, not a heading. ("A function is a relation that makes a promise", "Dominoes", "The magic lemma (4.6.5)", "Clock math: congruence mod m").
- **p — 2–4 short paragraphs** (1–2 sentences each):
  - Open with an everyday picture/analogy (vending machine, pizza slices, "x's team", assembly line, dominoes, undo button).
  - Then the idea in plain words.
  - The formal definition/theorem comes **last**, with its book number, key fact in **bold**.
  - When useful, give the proof idea in one sentence, or a ready-to-use proof template line ("Let a₁, a₂ ∈ A and suppose f(a₁) = f(a₂)…").
  - Memory hooks are welcome ("Left → one-to-one, Right → Reaches everything").
- **ex — one short worked example** (or a non-example), concrete numbers/sets.
- **q — a quick check** [question, answer] that re-engages attention; answers are tap-to-reveal. Good checks test the exact subtlety exams test (e.g. "is 'sibling of' transitive?").
- Coverage: across the bites, every definition, theorem and worked example from the section that an exam could use. Include a bite on common mistakes/traps when the section has them. Use Unicode math (∀ ∃ ∈ ⊆ ∘ ⁻¹ ≡ ℝ ℤ ℕ); in strings write `&lt;` for a literal less-than sign; only `<b> <i> <br>` tags.
- **LaTeX for confusing notation.** Wrap any notation that is hard to read as plain text in `$...$` so the page renders it with KaTeX: fractions (`$\\frac{n(n+1)}{2}$`, never `n(n+1)/2`), multi-character exponents (`$2^{n+1}$`, `$10^{2-x}$`), subscripts (`$[x]_R$`, `$i_A$`, `$\\mathcal{P}_2(A)$`), indexed unions/sums (`$\\bigcup_{X\\in\\mathcal{F}}(X\\times X)$`), roots (`$\\sqrt[3]{x}$`), restrictions (`$f\\restriction C$`). Simple Unicode that already reads clearly stays as is (x², a₁, f⁻¹, ∀, ∈, ⊆, ∘). Inside JS strings every backslash is doubled. This applies everywhere on the page: lessons, flash cards, templates, quests, boss problems and key moves. Never use a literal `$` for anything else. Before publishing, validate every snippet: `npm i katex@0.16.9` in /tmp, extract each `$...$`, and run `katex.renderToString(t,{output:'mathml',throwOnError:true})`; fix any error.
- Tone: friendly, energetic, never cutesy at the cost of precision. Math must be exactly right.

Also per world: a **proof template ("spell")** of 3–5 steps, **4–5 flash cards** (front/back), and **2–3 loot items** to copy onto the cheat sheet.

### Reference: a full lesson at the quality bar (§4.6, Velleman)

```js
w1:[
{t:"The big idea: relations that mean “basically the same”",p:["Lots of math is about saying two things are “the same in the way we care about.” Same birthday. Same remainder mod 5. Congruent triangles.","Every “same-ness” relation has the three traits: you're the same as yourself (reflexive), it goes both ways (symmetric), and it chains (transitive).","<b>Def 4.6.1:</b> R is an <b>equivalence relation</b> on A if it's reflexive, symmetric, and transitive. That's the whole definition."],
 ex:"B = “has the same birthday as” on all people. Reflexive ✓, symmetric ✓, transitive ✓. So B is an equivalence relation.",q:["Is “x − y is an integer” on ℝ an equivalence relation?","Yes. x − x = 0 ∈ ℤ; if x − y ∈ ℤ then y − x ∈ ℤ; and (x − y) + (y − z) = x − z ∈ ℤ."]},
{t:"Partitions: cutting a pizza",p:["A <b>partition</b> of A is a way of slicing A into pieces so that:","<b>1.</b> The slices together make the whole pizza: ∪F = A.<br><b>2.</b> No two slices overlap (pairwise disjoint).<br><b>3.</b> No empty slices: every X ∈ F is nonempty.","That's Def 4.6.2. Three conditions, so a partition proof has three parts."],
 ex:"A = {1,2,3,4}. {{2},{1,3},{4}} ✓ is a partition. {{1,2},{1,3},{4}} ✗ (1 is in two slices). {∅,{2},{1,3},{4}} ✗ (it has an empty slice).",q:["How many partitions of {1,2,3}?","5: {123}, {1|23}, {2|13}, {3|12}, {1|2|3}."]},
{t:"Equivalence classes: “x's team”",p:["Given an equivalence relation R, the <b>equivalence class</b> of x is everyone related to x:<br><b>$[x]_R$ = {y ∈ A | yRx}</b>.","Think of it as x's team. The set of all teams is called <b>A/R</b> (“A mod R”).","For the birthday relation, [John] = everyone born on John's birthday. P/B has 366 teams, counting Feb 29."],
 ex:"On ℝ with x ~ y iff x − y ∈ ℤ: [2.73] = {…, −0.27, 0.73, 1.73, 2.73, 3.73, …}. So [4.73] is the same team, and [1.3] is a different one.",q:["Under x ~ y iff x − y ∈ ℤ, is 7.73 ∈ [2.73]?","Yes, because 7.73 − 2.73 = 5 ∈ ℤ."]},
{t:"The magic lemma (4.6.5)",p:["Two facts you'll cite <b>constantly</b>:","<b>(1) x ∈ [x].</b> You're on your own team. This is just reflexivity.","<b>(2) y ∈ [x] iff [y] = [x].</b> If you're on my team, then your team <i>is</i> my team.","Why (2) works: if yRx and z is on y's team (zRy), transitivity gives zRx. Going the other way, symmetry flips yRx into xRy and you chain again."],
 ex:"Upshot: two teams either are the same team or share nobody. If z ∈ [x] ∩ [y], then [x] = [z] = [y].",q:["You know z ∈ [x] and z ∈ [y]. What can you conclude?","[x] = [z] = [y] by the lemma."]},
{t:"Same thing, two outfits: relations ↔ partitions",p:["<b>Thm 4.6.4:</b> if R is an equivalence relation, then A/R (the set of teams) is a partition. Each slice is nonempty (x ∈ [x]), they cover A (each x is on team [x]), and overlapping teams are equal (the lemma).","<b>Thm 4.6.6:</b> going the other way, any partition F comes from an equivalence relation, namely <b>R = $\\bigcup_{X\\in\\mathcal{F}}(X\\times X)$</b>. In words: “related iff in the same slice.”","So equivalence relations and partitions are really the same idea, written two ways."],
 ex:"F = {{2},{1,3},{4}} → R = {(2,2),(1,1),(1,3),(3,1),(3,3),(4,4)}. Its teams are exactly {2}, {1,3}, {4}.",q:["Which partition condition does transitivity of R = ∪(X×X) need?","Pairwise disjoint. xRy puts x and y in one slice and yRz puts y and z in one slice. Those slices share y, so they're the same slice."]},
{t:"Clock math: congruence mod m",p:["<b>x ≡ y (mod m)</b> means m | (x − y), i.e. x − y = km for some integer k. Same spot on an m-hour clock.","It's an equivalence relation. Transitivity: m | (x − y) and m | (y − z), and adding gives m | (x − z).","Mod m there are exactly m teams: [0], [1], …, [m−1], one for each remainder."],
 ex:"12 ≡ 27 (mod 5), since 12 − 27 = −15 = (−3)·5. Mod 3, the teams are {…,−3,0,3,6,…}, {…,−2,1,4,…}, {…,−1,2,5,…}.",q:["Trick to show ab ≡ cd when a ≡ c and b ≡ d?","ab − cd = a(b − d) + d(a − c). Both terms are multiples of m."]}
]
```

### Reference: matching world entry

```js
{id:"w1",code:"4.6",name:"Equivalence Relations",mins:50,page:"pp. 213–225",
 spell:{t:"Spell: proving an equivalence relation, or that classes are equal",s:["Reflexive: let x ∈ A be arbitrary; show xRx","Symmetric: assume xRy; show yRx","Transitive: assume xRy and yRz; show xRz","[x] = [y]: double inclusion, or just show y ∈ [x] and cite Lemma 4.6.5","Pairwise disjoint: prove the contrapositive, X ∩ Y ≠ ∅ → X = Y"]},
 cards:[["How many partitions does {1,2,3} have?","5"],["Three conditions for a partition","∪F = A · pairwise disjoint · no empty blocks"],["Equivalence relation determined by a partition F","R = $\\bigcup_{X\\in\\mathcal{F}}(X\\times X)$: same block ⇔ related"],["Why is the pairwise-disjoint proof usually done by contrapositive?","Both “X ≠ Y” and “X ∩ Y = ∅” are negative; the contrapositive gives you positive things to work with"],["Algebra trick for ab ≡ cd (mod m)","ab − cd = a(b − d) + d(a − c)"]],
 core:[["1","Find all partitions of {1,2,3}",1],["7","Finish Lemma 4.6.7: show R = ∪(X×X) is symmetric and transitive (transitive needs pairwise disjoint!)",0],["9","R is an equivalence relation, S = $\\bigcup_{X\\in A/R}(X\\times X)$. Prove S = R",1],["10a","Show congruence mod m is reflexive and symmetric",0],["12","If a≡c and b≡d (mod m), then a+b ≡ c+d and ab ≡ cd",1],["19ab","T = R∩S is an equivalence relation, and $[x]_T$ = $[x]_R$ ∩ $[x]_S$",1]],
 bonus:[["11","For every integer n, n² ≡ 0 or 1 (mod 4)",0],["8","If A/R = A/S then R = S",0],["15","A partition of A and a partition of B (A, B disjoint) together partition A∪B",1]],
 loot:["Defs 4.6.1–4.6.3 + Lemma 4.6.5","R = $\\bigcup_{X\\in\\mathcal{F}}(X\\times X)$ and Thm 4.6.4 / 4.6.6 in one line each","Congruence def + the ab−cd trick"]}
```

## 4. Build and publish the page

Use the engine template below **exactly** (it is the page Noah approved). Only replace the COURSE DATA block and the `__PLACEHOLDER__` strings (title, h1, number of worlds in the lede, format chips, unique storage key, boss heading/conditions/format sentence). If the course is not proof-based, adjust wording that mentions "proofs" and the ★ note in the lede. Features it already has, keep them all (including KaTeX math rendering, MathML output, so no external CSS or fonts are needed):
graph-paper notebook look (blue ink, magenta pen, green checks; Kalam + Atkinson Hyperlegible; light + dark), level map of worlds with progress rings, XP bar and rank titles (Undergrad Novice → Proof Lord), route schedule that becomes clock times on "Begin the run", sticky countdown timer per stage with +5 and Next, lesson stepper with dots / Back / "Got it → next (+XP)", tap-to-flip cards, quest checkboxes with XP toasts, boss with hidden key moves and 0–4 self-grade + score, localStorage progress, two-tap reset.

Steps: write the file in the working directory → syntax-check the page's script (extract the last script block of the HTML and run `node --check`) → list artifact types, then publish as a hand-built HTML artifact (title "<Exam> Speedrun", icon "checklist"). Reply in a few lines: what's in it, total time, how the boss mirrors the real exam. For later edits, republish the same artifact.

## 5. Follow-up questions while he studies

When he asks about a quick check or concept: answer in the same style — one concrete example with named people/numbers walked step by step (✓/✗), the general lesson in one bold line, a second example if it adds something, and an "exam takeaway" line. If he draws a wrong conclusion, correct it gently and precisely ("Not quite — z = x doesn't break transitivity by itself; it's a case it must survive").

## 6. Engine template

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>__TITLE__</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Kalam:wght@400;700&family=Atkinson+Hyperlegible:wght@400;700&display=swap" rel="stylesheet">
<style>
/* VOICE: a friendly game run through a proofs course; energetic but clear.
   IDEA: a graph-paper notebook turned into a quest log.
   PICTURE: a level map of the stages with live XP and a run timer.
   COLOUR and TYPE: paper white with blue grid, blue ink, magenta pen headings, green checks; Kalam + Atkinson Hyperlegible.
   LAYOUT: map + timer on top, schedule, then one card per world, boss fight, victory. */
:root{color-scheme:light dark;
--bg:light-dark(#fbfbf7,#0f1328);--grid:light-dark(#dbe6f5,#1b2242);--ink:light-dark(#1b2a86,#dfe5ff);
--soft:light-dark(#4a5490,#a8b2e6);--pen:light-dark(#c81f74,#ff5ea8);--ok:light-dark(#11804a,#4fd18b);
--card:light-dark(#ffffff,#161b36);--line:light-dark(#c7d1ea,#2a3363);--chip:light-dark(#eef2ff,#202852)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{margin:0;color:var(--ink);font:16px/1.55 "Atkinson Hyperlegible",system-ui,sans-serif;overflow-x:clip;
background:var(--bg);background-image:linear-gradient(var(--grid) 1px,transparent 1px),linear-gradient(90deg,var(--grid) 1px,transparent 1px);background-size:24px 24px;padding-bottom:90px}
h1,h2,h3,.hand{font-family:Kalam,cursive;line-height:1.05;margin:0;text-wrap:balance}
h1{font-size:clamp(34px,6vw,52px);color:var(--pen)}
h2{font-size:clamp(28px,4vw,38px)}
h3{font-size:21px;margin:18px 0 6px;color:var(--pen)}
.wrap{max-width:1180px;margin:0 auto;padding:clamp(20px,4vw,48px) max(4vw,16px)}
.lede{max-width:68ch;margin:10px 0 0;color:var(--soft)}
.fmt{display:flex;flex-wrap:wrap;gap:8px;margin-top:14px}
.fmt span{background:var(--chip);border:1px solid var(--line);border-radius:999px;padding:4px 12px;font-size:14px}
/* map */
.map{margin-top:22px;background:var(--card);border:2px solid var(--ink);border-radius:18px;padding:18px clamp(12px,3vw,26px);box-shadow:6px 6px 0 var(--pen)}
.path{display:grid;grid-template-columns:repeat(var(--n,8),minmax(0,1fr));gap:6px;position:relative;margin:8px 0 14px}
.path::before{content:"";position:absolute;left:6%;right:6%;top:30px;border-top:3px dashed var(--line)}
.node{position:relative;text-align:center;background:none;border:0;color:var(--ink);cursor:pointer;padding:0;font:inherit}
.node b{display:grid;place-items:center;width:60px;height:60px;margin:0 auto;border-radius:50%;background:var(--card);border:3px solid var(--ink);font:700 18px Kalam,cursive;position:relative;transition:transform .2s}
.node:hover b,.node:focus-visible b{transform:scale(1.08)}
.node.done b{background:var(--ok);border-color:var(--ok);color:#fff}
.node.part b{background:conic-gradient(var(--ok) var(--p),var(--card) 0)}
.node.boss b{border-color:var(--pen);color:var(--pen)}
.node small{display:block;font-size:13px;margin-top:4px;color:var(--soft)}
.stats{display:grid;grid-template-columns:minmax(0,2fr) minmax(0,1fr);gap:18px;align-items:center}
.xpbar{height:22px;border:2px solid var(--ink);border-radius:999px;overflow:hidden;background:var(--chip)}
.xpbar i{display:block;height:100%;width:0;background:repeating-linear-gradient(45deg,var(--pen) 0 10px,color-mix(in srgb,var(--pen) 80%,#fff) 10px 20px);transition:width .5s}
.lvl{font:700 24px Kalam,cursive}
.xpnum{font-size:14px;color:var(--soft)}
.go{display:flex;flex-wrap:wrap;gap:8px;justify-content:flex-end}
button.b{min-height:44px;padding:0 16px;border-radius:12px;border:2px solid var(--ink);background:var(--card);color:var(--ink);font:700 15px "Atkinson Hyperlegible",sans-serif;cursor:pointer}
button.b.main{background:var(--pen);border-color:var(--pen);color:#fff}
button.b:focus-visible,.node:focus-visible,input:focus-visible{outline:3px solid var(--pen);outline-offset:2px}
/* schedule */
.sched{list-style:none;padding:0;margin:14px 0 0;display:grid;gap:2px}
.sched li{display:grid;grid-template-columns:6.5em minmax(0,1fr) auto;gap:12px;align-items:baseline;padding:6px 0;border-bottom:1px dashed var(--line)}
.sched .t{font:700 20px Kalam,cursive;color:var(--pen);white-space:nowrap}
.sched .m{color:var(--soft);font-size:14px;white-space:nowrap}
.sched .brk{color:var(--ok)}
/* worlds */
.world{background:var(--card);border:2px solid var(--ink);border-radius:18px;margin-top:26px;overflow:hidden}
.whead{display:flex;flex-wrap:wrap;gap:10px 16px;align-items:center;padding:16px 20px;border-bottom:2px solid var(--ink);background:var(--chip)}
.whead .code{font:700 30px Kalam,cursive;color:var(--pen)}
.whead h2{flex:1 1 220px}
.whead .meta{font-size:14px;color:var(--soft)}
.wbody{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:4px 32px;padding:6px 22px 22px}
@media(max-width:820px){.wbody{grid-template-columns:minmax(0,1fr)}.stats{grid-template-columns:minmax(0,1fr)}.go{justify-content:flex-start}}
.chk{display:flex;gap:10px;align-items:flex-start;padding:6px 0;cursor:pointer}
.chk input{width:22px;height:22px;flex:none;margin-top:2px;accent-color:var(--ok)}
.chk .xp{margin-left:auto;font-size:13px;color:var(--pen);white-space:nowrap;padding-left:8px}
.chk.on span:not(.xp){color:var(--soft);text-decoration:line-through;text-decoration-color:var(--ok)}
.num{font-weight:700}.star{color:var(--pen)}
.mc{margin:-2px 0 4px 32px;padding:6px 10px;border-left:3px solid var(--line);font-size:15px;line-height:1.5;display:grid;gap:2px}
details.ans{margin:-2px 0 6px 32px;font-size:14px}details.ans summary{min-height:24px;font-weight:400}
.spell{border:2px dashed var(--pen);border-radius:12px;padding:10px 14px;margin:4px 0}
.spell ol{margin:4px 0;padding-left:22px}.spell li{margin:3px 0}
.cards{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:10px}
.fc{min-height:104px;border:2px solid var(--line);border-radius:12px;background:var(--bg);color:var(--ink);font:15px/1.4 "Atkinson Hyperlegible",sans-serif;padding:10px 12px;text-align:left;cursor:pointer}
.fc .a{display:none;color:var(--ok);font-weight:700}
.fc.flip{border-color:var(--ok)}.fc.flip .q{color:var(--soft);font-size:13px}.fc.flip .a{display:block;margin-top:6px}
.note{font-size:14px;color:var(--soft)}
.startw{margin-left:auto}
/* lesson */
.lesson{padding:18px 22px 20px;border-bottom:2px dashed var(--line)}
.lhead{display:flex;flex-wrap:wrap;gap:8px 16px;align-items:center;justify-content:space-between}
.ltag{font-size:20px;color:var(--soft)}
.dots{display:flex;flex-wrap:wrap;gap:6px}
.dot{width:34px;height:34px;border-radius:50%;border:2px solid var(--line);background:var(--card);color:var(--soft);font-weight:700;cursor:pointer}
.dot.ok{background:var(--ok);border-color:var(--ok);color:#fff}.dot.cur{border-color:var(--pen);box-shadow:0 0 0 2px var(--pen)}
.bite{max-width:72ch;margin-top:6px;font-size:17px}
.bite .bt{font-size:clamp(24px,3vw,30px);margin:10px 0 8px}
.bite p{margin:0 0 10px}
.exbox{border-left:5px solid var(--ok);background:color-mix(in srgb,var(--ok) 9%,var(--card));padding:10px 14px;border-radius:0 10px 10px 0;margin:12px 0}
.qc{display:block;width:100%;text-align:left;border:2px dashed var(--pen);background:var(--card);color:var(--ink);border-radius:12px;padding:10px 14px;font:16px/1.45 "Atkinson Hyperlegible",sans-serif;cursor:pointer}
.qc .qa{display:none;color:var(--ok);font-weight:700;margin-top:6px}.qc .qh{display:block;font-size:13px;color:var(--soft);margin-top:4px}
.qc.open .qa{display:block}.qc.open .qh{display:none}
.lnav{display:flex;gap:10px;margin-top:14px;flex-wrap:wrap}
button.b:disabled{opacity:.4;cursor:default}
/* boss */
.boss .whead{background:color-mix(in srgb,var(--pen) 14%,var(--card))}
.bq{border-top:1px dashed var(--line);padding:12px 0}
.bq p{margin:4px 0}
details{margin-top:6px}summary{cursor:pointer;color:var(--pen);font-weight:700;min-height:32px}
.grade{display:flex;flex-wrap:wrap;gap:6px;margin-top:8px;align-items:center}
.grade button{min-width:44px;min-height:40px;border-radius:10px;border:2px solid var(--line);background:var(--card);color:var(--ink);font-weight:700;cursor:pointer}
.grade button.sel{background:var(--ok);border-color:var(--ok);color:#fff}
.score{font:700 26px Kalam,cursive;color:var(--pen)}
/* timer */
.timer{position:fixed;left:0;right:0;bottom:0;z-index:5;background:var(--ink);color:var(--bg);display:flex;flex-wrap:wrap;align-items:center;gap:8px 14px;padding:10px max(4vw,14px)}
.timer .now{font:700 18px Kalam,cursive;flex:1 1 160px}
.timer .clock{font:700 30px Kalam,cursive;font-variant-numeric:tabular-nums;white-space:nowrap}
.timer button{min-height:40px;padding:0 12px;border-radius:10px;border:2px solid var(--bg);background:transparent;color:var(--bg);font-weight:700;cursor:pointer}
.timer.ding{animation:ding .6s 6 alternate}
@keyframes ding{to{background:var(--pen)}}
@media(prefers-reduced-motion:reduce){.timer.ding{animation:none;background:var(--pen)}.xpbar i,.node b{transition:none}}
.toast{position:fixed;right:16px;bottom:84px;background:var(--pen);color:#fff;padding:8px 14px;border-radius:12px;font:700 18px Kalam,cursive;opacity:0;transform:translateY(10px);transition:.25s;pointer-events:none;z-index:6}
.toast.show{opacity:1;transform:none}
math{font-size:1.12em}
@media(max-width:600px){.path{grid-template-columns:repeat(4,minmax(0,1fr));row-gap:14px}.path::before{display:none}.node b{width:52px;height:52px;font-size:16px}.sched li{grid-template-columns:5em minmax(0,1fr)}.sched .m{grid-column:2}}
</style>
</head>
<body>
<div class="wrap">
  <h1>__H1 e.g. Exam 3 Speedrun: §4.6 → §6.2 in one sitting__</h1>
  <p class="lede">__N SECTIONS IN WORDS, e.g. Six__ worlds and one boss. In each world you learn the material through a short lesson, one small bite at a time (no textbook needed). Then you learn its proof template, flip the flash cards, then clear quests from the textbook exercises. Starred (★) exercises have solutions in the back of the book, so you can check yourself. Every world also drops items for your cheat sheet.</p>
  <div class="fmt">__ONE <span> CHIP PER EXAM-FORMAT FACT, e.g. <span>Format (from Exam 2): 5 full written proofs</span><span>Cheat sheet allowed</span><span>About 6 hrs including breaks</span>__</div>

  <section class="map" aria-label="Progress map">
    <div class="path" id="path"></div>
    <div class="stats">
      <div>
        <div class="lvl" id="lvl">Undergrad Novice</div>
        <div class="xpbar" aria-hidden="true"><i id="xpfill"></i></div>
        <div class="xpnum" id="xpnum">0 XP</div>
      </div>
      <div class="go">
        <button class="b main" id="begin">Begin the run</button>
        <button class="b" id="reset">Reset progress</button>
      </div>
    </div>
  </section>

  <section style="margin-top:30px">
    <h2>The route</h2>
    <p class="note" id="schednote">Press “Begin the run” to turn these into real clock times.</p>
    <ol class="sched" id="sched"></ol>
  </section>

  <div id="worlds"></div>
</div>

<div class="timer" id="timer" role="timer" aria-live="off">
  <div class="now" id="tnow">Pick a stage and press its timer</div>
  <div class="clock" id="tclock">--:--</div>
  <button id="tgo">Start</button><button id="tplus">+5 min</button><button id="tskip">Next stage</button>
</div>
<div class="toast" id="toast"></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/KaTeX/0.16.9/katex.min.js" defer></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/KaTeX/0.16.9/contrib/auto-render.min.js" defer></script>

<script>
{
/* ===== COURSE DATA: replace everything in this block ===== */
const L={ /* one array of lesson bites per world id */
w0:[
 {t:"Hook-style title",p:["Short para 1, intuition first, <b>key fact bold</b>.","Short para 2.","Formal statement last."],ex:"One short worked example.",q:["Quick check question?","Answer."]}
],
w1:[ /* 4–6 bites per section */ ]
};
const W=[ /* w0 = warm-up on prerequisites; then one world per exam section */
{id:"w0",code:"0",name:"Warm-up: loading the toolbox",mins:10,page:"prereq chapters",
 spell:{t:"Cheat sheet setup",s:["Split your sheet into one box per section","Leave a strip for algebra tricks","Every loot item gets copied into its box"]},
 cards:[["Front","Back"]],core:[],bonus:[],loot:["Box headings drawn"]},
{id:"w1",code:"4.6",name:"Section title",mins:50,page:"pp. 213–225",
 spell:{t:"Spell: the proof template for this section",s:["Step 1","Step 2"]},
 cards:[["Flash card front","Back"]],
 core:[["1","Short paraphrase of the textbook exercise",1 /* 1 = starred/solution in back */,"Checked answer or key step (hidden until tapped)" /* , ["(a) choice","(b) choice", ...] only if the source question is MC */]],
 bonus:[["11","Paraphrase",0]],
 loot:["Cheat sheet item"]}
];
const BREAKS={1:["Save point: stretch + water",10],3:["Save point: real food break",20],5:["Save point: walk around",10]}; /* after world index */
W.forEach(w=>w.read=L[w.id]);
const BOSS=[ /* mock exam in the real exam's format; problems NOT used in quests */
 ["§4.6 · ex. 13","Full problem statement.","Key move / solution sketch revealed after attempting."]
];
const BOSSMIN=60;
/* ===== END COURSE DATA ===== */
const XP={read:5,core:30,bonus:15,card:3,loot:5,boss:20};
const KEY="__UNIQUE_STORAGE_KEY__";
let S={done:{},grades:{},start:null};
try{const v=localStorage.getItem(KEY);if(v)S=Object.assign(S,JSON.parse(v))}catch(e){}
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}};
const $=id=>document.getElementById(id);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));

const STAGES=[];
W.forEach((w,i)=>{STAGES.push({k:w.id,name:`World ${w.code}: ${w.name}`,mins:w.mins});
 if(BREAKS[i])STAGES.push({k:"b"+i,name:BREAKS[i][0],mins:BREAKS[i][1],brk:1});});
STAGES.push({k:"boss",name:`Final boss: ${BOSS.length}-problem mock exam`,mins:BOSSMIN});
STAGES.push({k:"vic",name:"Victory lap: polish the cheat sheet",mins:15});

function items(w){const a=[];w.read.forEach((_,j)=>a.push([`${w.id}-r${j}`,XP.read]));w.cards.forEach((_,j)=>a.push([`${w.id}-c${j}`,XP.card]));
 w.core.forEach((_,j)=>a.push([`${w.id}-k${j}`,XP.core]));w.bonus.forEach((_,j)=>a.push([`${w.id}-x${j}`,XP.bonus]));w.loot.forEach((_,j)=>a.push([`${w.id}-l${j}`,XP.loot]));return a}
const MAXXP=W.reduce((t,w)=>t+items(w).reduce((s,i)=>s+i[1],0),0)+BOSS.length*4*XP.boss/4*1;
const LV=[[0,"Undergrad Novice"],[150,"Lemma Apprentice"],[400,"Bijection Knight"],[700,"Induction Wizard"],[1000,"Proof Lord"]];

function xp(){let t=0;W.forEach(w=>items(w).forEach(([k,v])=>{if(S.done[k])t+=v}));Object.values(S.grades).forEach(g=>t+=g*XP.boss/4*4/4*1);return Math.round(t)}

function chk(id,html,pts){const on=!!S.done[id];return `<label class="chk${on?" on":""}"><input type="checkbox" data-k="${id}"${on?" checked":""}><span>${html}</span><span class="xp">+${pts}</span></label>`}
function q(w,arr,pre,pts){return arr.map((e,j)=>chk(`${w.id}-${pre}${j}`,`<span class="num">#${esc(e[0])}${e[2]?' <span class="star" title="solution in back of book">★</span>':""}</span> ${esc(e[1])}`,pts)+(e[4]?`<div class="mc">${e[4].map(c=>`<div>${esc(c)}</div>`).join("")}</div>`:"")+(e[3]?`<details class="ans"><summary>Answer (open after trying)</summary>${esc(e[3])}</details>`:"")).join("")}

function lessonHTML(w){
 S.bite=S.bite||{};const n=w.read.length;let i=S.bite[w.id]||0;if(i>=n)i=n-1;const b=w.read[i],k=`${w.id}-r${i}`,on=!!S.done[k];
 const dots=w.read.map((_,j)=>`<button class="dot${S.done[`${w.id}-r${j}`]?" ok":""}${j===i?" cur":""}" data-bite="${w.id}:${j}" aria-label="Bite ${j+1}">${j+1}</button>`).join("");
 return `<div class="lhead"><span class="hand ltag">Lesson · bite ${i+1} of ${n}</span><div class="dots">${dots}</div></div>
 <div class="bite"><h3 class="bt">${b.t}</h3>${b.p.map(p=>`<p>${p}</p>`).join("")}
 <div class="exbox"><b>Example</b><br>${b.ex}</div>
 <button class="qc" data-qc="1"><span class="qq">⚡ Quick check: ${b.q[0]}</span><span class="qa">${b.q[1]}</span><span class="qh">tap to reveal</span></button></div>
 <div class="lnav"><button class="b" data-bnav="${w.id}:-1"${i===0?" disabled":""}>← Back</button>
 <button class="b main" data-bnav="${w.id}:1">${on?(i===n-1?"Lesson done ✓":"Next bite →"):(i===n-1?`Got it, finish lesson (+${XP.read})`:`Got it → next (+${XP.read})`)}</button></div>`}
function renderWorlds(){
 $("worlds").innerHTML=W.map(w=>`<section class="world" id="${w.id}">
  <div class="whead"><span class="code">${esc(w.code)}</span><h2>${esc(w.name)}</h2><span class="meta">${w.mins} min · ${esc(w.page)} · <span id="${w.id}-pct"></span></span>
  <button class="b startw" data-stage="${w.id}">Start ${w.mins}-min timer</button></div>
  <div class="lesson" id="${w.id}-lesson">${lessonHTML(w)}</div>
  <div class="wbody">
   <div>
    <h3>Proof template</h3><div class="spell"><b>${esc(w.spell.t)}</b><ol>${w.spell.s.map(s=>`<li>${esc(s)}</li>`).join("")}</ol></div>
    <h3>Flash cards (tap to flip)</h3><div class="cards">${w.cards.map((c,j)=>{const k=`${w.id}-c${j}`;return `<button class="fc${S.done[k]?" flip":""}" data-card="${k}"><div class="q">${esc(c[0])}</div><div class="a">${esc(c[1])}</div></button>`}).join("")}</div>
   </div>
   <div>
    ${w.core.length?`<h3>Core quests</h3>${q(w,w.core,"k",XP.core)}`:""}
    ${w.bonus.length?`<h3>Bonus quests (if you’re ahead of the timer)</h3>${q(w,w.bonus,"x",XP.bonus)}`:""}
    <h3>🎁 Loot: copy onto your cheat sheet</h3>${w.loot.map((l,j)=>chk(`${w.id}-l${j}`,esc(l),XP.loot)).join("")}
    ${w.core.length?`<p class="note">Rule: write every core proof out in full, the way you would on the exam. If you’re stuck for more than 4 minutes, reread the proof template, then check the back of the book (★) or move on.</p>`:""}
   </div>
  </div></section>`).join("")+`
 <section class="world boss" id="boss">
  <div class="whead"><span class="code">☠</span><h2>Final boss: mock __EXAM NAME__</h2><span class="meta">${BOSSMIN} min · ${BOSS.length} problems · __EXAM CONDITIONS__</span>
  <button class="b main startw" data-stage="boss">Start ${BOSSMIN}-min exam</button></div>
  <div style="padding:6px 22px 22px">
   <p class="note">__ONE SENTENCE ON HOW THIS MIRRORS THE REAL EXAM FORMAT.__ None of them is in the quests above. Write them all, then open each key move and grade yourself: 4 = exam-ready, 2 = right idea with gaps, 0 = didn’t get there.</p>
   ${BOSS.map((b,i)=>`<div class="bq"><p><b class="hand" style="font-size:22px;color:var(--pen)">#${i+1}</b> <span class="note">${esc(b[0])}</span></p><p>${b[1]}</p>
    <details><summary>Key move (open after you write it)</summary><p>${b[2]}</p></details>
    <div class="grade" data-q="${i}"><span class="note">Self-grade:</span>${[0,1,2,3,4].map(g=>`<button data-g="${g}" class="${S.grades[i]===g?"sel":""}">${g}</button>`).join("")}</div></div>`).join("")}
   <p class="score" id="score"></p>
   <p class="note">Anything below 3 goes onto your cheat sheet as a worked skeleton. Then redo that world’s ★ quests.</p>
  </div></section>`;
}

function tex(el){try{if(window.renderMathInElement)renderMathInElement(el,{delimiters:[{left:"$",right:"$",display:false}],output:"mathml",throwOnError:false})}catch(e){}}
window.addEventListener("load",()=>tex($("worlds")));
function redrawLesson(id){const w=W.find(x=>x.id===id);const el=$(`${id}-lesson`);el.innerHTML=lessonHTML(w);tex(el)}
function renderMap(){
 const nodes=[...W.map(w=>({id:w.id,lab:w.code,sub:w.code==="0"?"warm-up":w.name.split(" ")[0]})),{id:"boss",lab:"☠",sub:"boss",boss:1}];
 $("path").style.setProperty("--n",nodes.length);
 $("path").innerHTML=nodes.map(n=>{let p;if(n.boss){p=Object.keys(S.grades).length/BOSS.length}else{const w=W.find(x=>x.id===n.id),it=items(w);p=it.filter(i=>S.done[i[0]]).length/it.length}
  const cls=p>=1?"done":p>0?"part":"";return `<button class="node ${cls}${n.boss?" boss":""}" style="--p:${Math.round(p*100)}%" data-go="${n.id}"><b>${esc(n.lab)}</b><small>${esc(n.sub)}</small></button>`}).join("");
 W.forEach(w=>{const it=items(w),d=it.filter(i=>S.done[i[0]]).length,e=$(`${w.id}-pct`);if(e)e.textContent=`${d}/${it.length} done`});
 const x=xp(),tot=W.reduce((t,w)=>t+items(w).reduce((s,i)=>s+i[1],0),0)+BOSS.length*4*XP.boss/4;
 $("xpfill").style.width=Math.min(100,x/tot*100)+"%";
 let lv=LV[0][1];LV.forEach(l=>{if(x>=l[0])lv=l[1]});$("lvl").textContent=lv;
 $("xpnum").textContent=`${x} / ${Math.round(tot)} XP`;
 const g=Object.values(S.grades);const sc=$("score");if(sc)sc.textContent=g.length?`Boss score: ${g.reduce((a,b)=>a+b,0)} / ${BOSS.length*4}`:"";
}

function renderSched(){
 let t=S.start?new Date(S.start):null;
 $("schednote").textContent=t?"Clock times are from when you pressed Begin.":"Press “Begin the run” to turn these into real clock times.";
 let acc=0;
 $("sched").innerHTML=STAGES.map(s=>{const at=t?new Date(t.getTime()+acc*60000).toLocaleTimeString([], {hour:"numeric",minute:"2-digit"}):`+${Math.floor(acc/60)}:${String(acc%60).padStart(2,"0")}`;acc+=s.mins;
  return `<li><span class="t">${at}</span><span class="${s.brk?"brk":""}">${esc(s.name)}</span><span class="m">${s.mins} min</span></li>`}).join("")+
  `<li><span class="t">${t?new Date(t.getTime()+acc*60000).toLocaleTimeString([], {hour:"numeric",minute:"2-digit"}):`+${Math.floor(acc/60)}:${String(acc%60).padStart(2,"0")}`}</span><span><b>Done. You’re exam-ready. 🏆</b></span><span></span></li>`;
}

let toastT;function toast(m){const t=$("toast");t.textContent=m;t.classList.add("show");clearTimeout(toastT);toastT=setTimeout(()=>t.classList.remove("show"),1400)}

/* timer */
let cur=-1,left=0,run=false,tick=null;
function setStage(i){cur=Math.max(0,Math.min(STAGES.length-1,i));left=STAGES[cur].mins*60;run=false;$("timer").classList.remove("ding");paint()}
function paint(){$("tnow").textContent=cur<0?"Pick a stage and press its timer":STAGES[cur].name;
 $("tclock").textContent=cur<0?"--:--":`${Math.floor(left/60)}:${String(left%60).padStart(2,"0")}`;$("tgo").textContent=run?"Pause":"Start"}
function start(){if(cur<0)setStage(0);run=true;paint();clearInterval(tick);tick=setInterval(()=>{if(!run)return;left--;if(left<=0){left=0;run=false;clearInterval(tick);$("timer").classList.add("ding");$("tnow").textContent=`Time! ${STAGES[cur].brk?"Back to work":"Wrap up, grab your loot, move on"}`;$("tclock").textContent="0:00";$("tgo").textContent="Start";return}paint()},1000)}
$("tgo").addEventListener("click",()=>{if(run){run=false;paint()}else start()});
$("tplus").addEventListener("click",()=>{if(cur<0)return;left+=300;paint()});
$("tskip").addEventListener("click",()=>{setStage(cur+1);start();const s=STAGES[cur];const el=document.getElementById(s.k);if(el)el.scrollIntoView({behavior:"smooth"})});

document.addEventListener("change",e=>{const k=e.target.dataset&&e.target.dataset.k;if(!k)return;S.done[k]=e.target.checked;save();
 e.target.closest(".chk").classList.toggle("on",e.target.checked);if(e.target.checked){const pts=e.target.closest(".chk").querySelector(".xp").textContent;toast(pts+" XP")}renderMap()});
document.addEventListener("click",e=>{
 const c=e.target.closest("[data-card]");if(c){c.classList.toggle("flip");if(!S.done[c.dataset.card]){S.done[c.dataset.card]=true;save();toast(`+${XP.card} XP`);renderMap()}return}
 const qc=e.target.closest(".qc");if(qc){qc.classList.toggle("open");return}
 const bd=e.target.closest("[data-bite]");if(bd){const[id,j]=bd.dataset.bite.split(":");S.bite[id]=+j;save();redrawLesson(id);return}
 const bn=e.target.closest("[data-bnav]");if(bn){const[id,d]=bn.dataset.bnav.split(":");const w=W.find(x=>x.id===id);let i=S.bite[id]||0;
  if(+d>0){const k=`${id}-r${i}`;if(!S.done[k]){S.done[k]=true;toast(`+${XP.read} XP`)}if(i<w.read.length-1)i++;else toast("Lesson cleared! On to the quests ⚔")}else i=Math.max(0,i-1);
  S.bite[id]=i;save();redrawLesson(id);renderMap();const el=$(`${id}-lesson`);if(el.getBoundingClientRect().top<0)el.scrollIntoView({behavior:"smooth"});return}
 const st=e.target.closest("[data-stage]");if(st){setStage(STAGES.findIndex(s=>s.k===st.dataset.stage));start();return}
 const gb=e.target.closest(".grade button");if(gb){const qi=gb.parentElement.dataset.q;S.grades[qi]=+gb.dataset.g;save();gb.parentElement.querySelectorAll("button").forEach(b=>b.classList.toggle("sel",b===gb));toast(`+${(+gb.dataset.g)*XP.boss/4*1} XP`);renderMap();return}
 const n=e.target.closest("[data-go]");if(n){const el=document.getElementById(n.dataset.go);if(el)el.scrollIntoView({behavior:"smooth"})}
});
$("begin").addEventListener("click",()=>{S.start=Date.now();save();renderSched();setStage(0);start();document.getElementById("w0").scrollIntoView({behavior:"smooth"})});
let armed=false;$("reset").addEventListener("click",()=>{if(!armed){armed=true;$("reset").textContent="Tap again to wipe";setTimeout(()=>{armed=false;$("reset").textContent="Reset progress"},3000);return}
 S={done:{},grades:{},start:null};save();armed=false;$("reset").textContent="Reset progress";renderWorlds();tex($("worlds"));renderMap();renderSched();cur=-1;run=false;paint()});

renderWorlds();renderMap();renderSched();paint();
}
</script>
</body>
</html>
```