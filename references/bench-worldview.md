# Bench worldview: In a given field, what counts as a scientific question

Answer questions such as "does this count as a scientific question", "why is the same thing engineering in our field
but science in another", "what counts as a contribution in this field", or "what should I write up as a discovery".
This is the core criterion of this skill and the second of the "three cross-disciplinary questions"; read it
together with `researcher-vs-engineer.md` (the two kinds of problems). Each discipline's habits of thought are in
`disciplinary-styles.md`; negotiating standards in cross-disciplinary collaboration is in
`interdisciplinary-practice.md`.

> "A researcher studies whether a method works and why it works; an engineer explores whether a method can work
> better and how to make it work better. If all you have done is modify one component or raise operating efficiency,
> in urban science that is generally not a scientific question but an engineering problem; in computer science it
> counts as a scientific question. If you discover a regularity in how a field operates and its internal mechanism,
> that is a scientific question in that field; everything else is an engineering problem. This is the bench
> worldview—in a given field, what counts as a scientific question."

**What is the "bench worldview"**: Every field has its own bench—the place where researchers sit down to work,
review, and argue. The bench worldview is the ruler recognized at that bench: which problems are worth studying,
which results count as contributions. It varies from field to field, and there is no cross-field universal answer;
this skill adopts the operational definition above: **discovering a regularity in how a field operates and its
internal mechanism = a scientific question in that field; everything else is an engineering problem.**

## Core claims

1. **"Is this a scientific question" has no cross-field universal answer; it is settled by the current legitimacy
   standards of that field's community.** For Kuhn (1962), the paradigm determines which problems count as problems and
   which answers count as solutions; only crisis and revolution change the standards. The study of "epistemic
   cultures" (Knorr Cetina, 1999) shows that disciplines differ even in their standards of evidence and in what
   counts as a discovery (high-energy physics vs. molecular biology, for instance); Hacking (1992) points out that
   science has several styles of reasoning, each with its own objects and standards of truth. **Before asking "does
   this count as a scientific question", ask "in which field am I asking".**
2. **This skill's operational criterion: revealing a regularity of how the field operates and its internal
   mechanism makes it a scientific question; changing only a component and raising efficiency makes it an engineering
   problem.** The value of this definition is that it can be applied on the spot and explains field differences:
   modifying a single component to improve operating efficiency is generally an engineering problem in urban
   science and a scientific question in computer science (the user's view). What matters is not the act of
   "changing a component" itself but **whether behind the change there is a generalizable "why" that the field
   recognizes**; many areas of computer science treat "a method and the mechanism of its effectiveness" as a
   legitimate object of study (the tradition of the sciences of the artificial; Simon, 1969), while urban science
   treats "the regularities by which the city itself operates" as its object [Experience].
3. **A "regularity" is a stable relation that holds within a stated scope and can be refuted by evidence; a
   "mechanism" is the causal process that generates it.** Not "the metric went up", "the correlation is high", or
   "it was best on my dataset". The core test of a mechanism is counterfactual—if X changes, what happens to Y;
   this is much stronger than observing a correlation (Pearl, 2009). Regularities come in levels: complex systems
   at each level exhibit new emergent regularities that cannot be derived directly from lower-level ones, so
   "mechanism" cannot always be pushed down to a lower level either (Anderson, 1972). Laudan (1977) also reminds us
   that scientific problems are defined and evaluated within a research tradition, and progress is judged by its
   ability to solve empirical problems.
4. **Whether the same work counts as science or engineering in different fields is a division of labor among
   disciplines, not a hierarchy of intelligence.** Disciplines are "academic tribes" with their own territories,
   languages, and norms; dimensions such as hard / soft and pure / applied shape scholars' behavior (Becher &
   Trowler, 2001); knowledge production is organized along two dimensions, "mutual dependence" and "task
   uncertainty", producing different social structures and knowledge types (Whitley, 2000). So when a field says
   "that's just engineering", it usually means "it doesn't meet our standards of evidence and contribution", not
   that it isn't knowledge.
5. **A discipline's list of questions is historical: paradigms, research programmes, and competing schools change
   "what is worth studying".** Normal science solves puzzles within a paradigm; a new paradigm rewrites the list of
   questions (Kuhn, 1962); research programmes consist of a hard core, a protective belt, and heuristics, with the
   heuristics deciding what is worth studying, and programmes can progress or degenerate (Lakatos, 1970); the
   splits and mergers among disciplines follow a fractal pattern, and new schools often reinvent the basic
   oppositions rather than negating the old order (Abbott, 2001). So "our field has always used this standard"
   rarely survives historical scrutiny.
6. **"What counts as a scientific question" is written not only in epistemology but in organization: who is
   qualified to judge, what evidence is required, how long until results appear.** The study of epistemic cultures
   (Knorr Cetina, 1999) examines laboratory organization, instruments, and standards of evidence within a single
   framework; Whitley (2000) shows that a discipline's social structure produces different kinds of knowledge;
   Becher & Trowler (2001) describe how disciplinary cultures shape scholars' behavior. Corollary: cross-field
   disputes over "is this a scientific question" are often conflicts between evaluation systems and organizational
   forms, not just "someone doesn't understand science" [Experience].
7. **Engineering problems are not "lower-grade scientific problems": the sciences of the artificial have their own
   objects, and engineering knowledge has its own epistemology.** Simon (1969) groups engineering, design, and
   management under the "sciences of the artificial"—they study "what things can become", and design is search
   under bounded rationality; Vincenti (1990) uses aviation history to show that engineering knowledge has distinct
   types (design concepts, technical decisions, theoretical tools, data, practical considerations) that cannot be
   reduced to scientific knowledge; Petroski (1985) points out that engineering design relies on anticipating and
   managing failure. **Using "does it have a mechanism" to dismiss engineering contributions is the wrong ruler;
   using "the metric improved" to pass off a scientific discovery is equally the wrong ruler.**
8. **The same "problem" gets restated as a different scientific question in different fields—before judging, find
   out "whose bench this is".** Take "urban congestion": in urban science it is a question about how cities operate
   and about travel behavior; in computer science it is a question about algorithms and optimization; in
   transportation engineering it is a question about system design and constraints; in economics it is a question
   about incentives and equilibrium [Experience]. Different restatements correspond to different evidence,
   different journals, and different ideas of "what counts as a contribution"; arguing about "is it a scientific
   question" without locating the community is spinning wheels.
9. **Standards in border zones must be negotiated explicitly: trading zones and boundary objects let groups with
   different standards collaborate locally.** Galison (1997) describes how theorists, experimentalists, and
   different subgroups in particle physics exchange information through local, practical shared rules when they
   lack a common language; the "boundary objects" of Star & Griesemer (1989) (specimens, maps, standard forms) let
   groups without consensus collaborate. In interdisciplinary projects, the answer to "is this a scientific
   question" often has to be written as "for which community", and anchored in shared data, benchmarks, and
   glossaries, rather than settled by a single debate.

## How to use it when giving advice

**Given a problem: decide whether it is a scientific question in its field (decision procedure)**
1. **Find the bench**: Who will review this work, and in which community will it be published? The same problem has
   different benches in computer science, urban science, and transportation engineering (Knorr Cetina, 1999;
   Becher & Trowler, 2001) [Experience].
2. **Write down the form of the expected answer**: Do I want to end up saying a regularity such as "under
   conditions X, Y is determined by Z / scales with W", or do I want a better system, component, or strategy? The
   former points to research, the latter to engineering (Simon, 1969).
3. **Three mechanism questions**: What did you change? Through what path does it act? Under what conditions does it
   fail? If you cannot answer all three, you are still at the engineering level (Pearl, 2009) [Experience].
4. **Check the field's conventions**: Read the contribution paragraphs and public review reports of the target
   journal / top conference from the last 3–5 years to see whether it rewards mechanism discovery or method /
   system improvement [Experience].
5. **Cross-field test**: Put the same work into another field and see whether it still stands as a scientific
   question—changing a component to improve efficiency is engineering in urban science and may be science in
   computer science (the user's example). This test exposes which community's question you are actually answering
   [Experience].
6. **When you need both**: Write it as two contributions in the Pasteur quadrant—a mechanism and a system—each with
   its own evidence (Stokes, 1997).

**Arguing about "is this a scientific question" in a group meeting / review**
- First split the dispute into three layers: facts (is there a new regularity / mechanism), conventions (does this
  field recognize such a contribution), and values (is it worth doing) [Experience]. Most quarrels mix the three
  layers together.
- Speak in the field's own standards; do not cite a general definition of "science" (Kuhn, 1962; Knorr Cetina,
  1999).
- Across fields, first exchange lists of "what counts as a scientific question in our field", then build a shared
  boundary object: a shared dataset, a common benchmark, a glossary (Star & Griesemer, 1989; Galison, 1997).
- When you say "this is an engineering problem", name the criterion that is missing (mechanism? generality?
  boundary?) and how to supply it (Vincenti, 1990); don't let the judgment become a pejorative label.
- "That's the convention" does not mean "that's how it should be": standards form historically and can be skewed by
  metrics and path dependence (Abbott, 2001) [Experience].

**Writing an engineering contribution as a scientific contribution (first decide whether it can be done)**
- If it only changes a component / raises efficiency → supply three things: a mechanism explanation, the scope of
  applicability, and a fair comparison (baselines with equal budgets, multiple scenarios / multiple random seeds)
  [Experience].
- Only with a mechanism can it become a scientific question in a field that "discovers regularities"; if you can't
  supply one, submit honestly to the engineering / systems track (Kuhn, 1962) [Experience].
- If the field itself treats constructive methods as scientific objects (the computer-science style), "more
  effective + why it is more effective + when it fails" is a legitimate contribution (Simon, 1969) [Experience].
- In the contribution statement, make clear which kind of question you are answering: write "we show" (mechanism)
  and "we propose" (system) separately (Stokes, 1997).

**Choosing a direction / topic**
- Prefer regularities that replicate: a relation stable across datasets, cities, and years is closer to a
  scientific question than a single-point metric; a single-point metric is an engineering signal [Experience].
- Check whether the research programme is progressing or degenerating: does it keep generating new questions and
  new evidence (Lakatos, 1970).
- Important problems over easy problems (Hamming, 1986) [Experience].
- Note that disciplinary boundaries shift: interdisciplinarity and new tools create new problem spaces (Abbott,
  2001; Kuhn, 1962).

**Evaluating someone else's work / reviewing**
- First measure it with the bench of its own field: is it answering a scientific question or an engineering one?
  Don't measure others with your field's ruler (Knorr Cetina, 1999; Becher & Trowler, 2001).
- On the science side ask: is the regularity / mechanism clear? Is the boundary stated? Can it be refuted (Pearl,
  2009; Laudan, 1977)?
- On the engineering side ask: metrics, constraints, reliability, failure boundaries (Vincenti, 1990; Petroski,
  1985).

## Common misconceptions

| Common saying | How the field sees it | Basis |
|---|---|---|
| A scientific question has a cross-disciplinary universal standard | Legitimacy standards are maintained by the field's community and paradigm; each has its own standards of evidence and truth | (Kuhn, 1962; Knorr Cetina, 1999; Hacking, 1992) |
| Changing only a component to raise efficiency is engineering everywhere | In method-oriented fields such as computer science, method improvement + mechanism understanding can be a scientific question | (Simon, 1969) |
| Changing only a component to raise efficiency is a scientific contribution everywhere | In fields whose object is system regularities, such as urban science, it usually does not count unless a mechanism is revealed | (Kuhn, 1962; Knorr Cetina, 1999) |
| Only discovering mechanisms counts as science, so engineering is inferior | Engineering has its own epistemology and is a different kind of question, not a lower one | (Vincenti, 1990; Simon, 1969) |
| Our field has always used this standard | Disciplinary boundaries and legitimacy standards change; new schools often restate old oppositions | (Abbott, 2001; Kuhn, 1962) |
| If it can be published, it must be a scientific question | Publication standards are products of community convention; different fields have different problem spaces | (Knorr Cetina, 1999) |
| Being able to predict and correlating highly equals explaining the mechanism | A mechanism is a counterfactual question—"what happens if we change it"—not a correlation | (Pearl, 2009) |
| Basic research is superior to applied research | Look along the two dimensions of understanding and use; the Pasteur quadrant has both | (Stokes, 1997) |
| Cross-disciplinary problems have no home | Interdisciplinarity needs trading zones and boundary objects; standards form locally in collaboration | (Galison, 1997; Star & Griesemer, 1989) |
| A scientific question is one that can be quantified | Different fields have different styles of reasoning; quantification is not the only legitimacy | (Hacking, 1992) |

## Controversies and frontiers

- **Is mechanism / regularity the only criterion for a scientific question**: classical philosophy of science holds
  the "discover regularities" view (Kuhn, 1962; Laudan, 1977); engineering- and design-oriented scholars hold that
  constructing new methods, systems, and tools is itself knowledge (Simon, 1969; Vincenti, 1990). Both have a
  point: the criterion depends on asking "what does this field recognize", not "what is science essentially".
- **"What counts as progress" itself has no agreed answer**: Kuhn (1962) uses paradigm puzzle-solving, Lakatos
  (1970) uses the progress / degeneration of research programmes, Laudan (1977) uses the ability to solve empirical
  problems; the three have not been merged into one consensus standard.
- **Do computational and data-driven contributions count as scientific discoveries**: when method improvement runs
  ahead of mechanism understanding, "does a benchmark gain count as a scientific contribution" is hotly debated
  inside computer science too; this is a boundary in motion [Experience; frontier, preliminary].
- **Can evaluation metrics rewrite the standards in turn**: impact factors, conference rankings, and leaderboard
  scores may push "what counts as a problem" away from mechanism discovery toward quantifiable output; there are
  critiques but no systematic evidence [Experience; preliminary].
- **"Bench worldview" is an operational convention, not a settled conclusion**: it is the criterion adopted by this
  skill and proposed by the user, not a conclusion of philosophy of science; for borderline cases (method / system
  contributions), go back to "does the field recognize it" (Knorr Cetina, 1999; Becher & Trowler, 2001).

## Citation boundaries

- Kuhn (1962): a work of history and philosophy of science, not an empirical comparison of "disciplines" in the
  sociological sense; the ISBN used is for the 1970 second edition, first published 1962.
- Knorr Cetina, 1999: laboratory ethnography of two disciplines, high-energy physics and molecular biology; cannot
  stand for all disciplines.
- Whitley (2000): a theoretical framework with limited empirical cases.
- Becher & Trowler (2001): interviews in UK higher education; mainly sociological description.
- Abbott (2001): a macrosociological essay with limited empirical testing.
- Lakatos (1970): a philosophical programme using the history of physics as its main case.
- Laudan (1977): a work of philosophy of science, not an empirical sociological study.
- Hacking (1992): a work of philosophical history, not a survey of current practice in each discipline.
- Simon (1969): a philosophical argument, not empirical research on concrete engineering practice; the ISBN used is
  for the 1981 second edition, first published 1969.
- Vincenti (1990): cases concentrated in the history of aeronautical engineering; applying it to other engineering
  fields requires judgment.
- Petroski (1985): mostly case essays, not a systematic study of engineering history.
- Pearl (2009): a causal-inference framework oriented toward computer science and statistics; identification
  problems in the social sciences still need design.
- "Changing a component to raise efficiency: engineering in urban science, science in computer science": a field
  judgment proposed by the user (the operational convention of this skill), not an empirical conclusion from the
  literature; subfields / journals may differ.
- Do not read Kuhn's "paradigm" as "each discipline has exactly one unified paradigm": a discipline also contains
  multiple communities and competing traditions (Abbott, 2001).
