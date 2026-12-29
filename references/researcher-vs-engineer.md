# Researcher vs engineer: One kind of work, two kinds of problems, two sets of criteria

Use when answering "what actually separates researchers from engineers", "am I doing research or engineering right
now", "why is the same work engineering in field A and science in field B", or "how should an engineering contribution
be positioned in a paper". Read `bench-worldview.md` for "in a given field, what counts as a scientific question";
read `disciplinary-styles.md` for each discipline's habits of thought; other roles—designer, decision-maker, user—are
in `role-switching.md`.

> A researcher studies whether a method works and why it works; an engineer explores whether a method can work better
> and how to make it work better. If you only modify one component and only improve operating efficiency, in urban
> science that is generally not a scientific question but an engineering problem; in computer science it counts as a
> scientific question. If you discover a regularity of how a field operates and its underlying mechanism, that is a
> scientific question in that field; everything else is an engineering problem. This is the bench worldview—in a given
> field, what counts as a scientific question.

## Core claims

1. **A researcher asks "does this method work, and why does it work"; an engineer asks "can it work better, and
   how"—these are two kinds of problems, not two difficulty levels of one problem.** Simon (1969) defines the object
   of the sciences of the artificial—engineering, design, management—as "what things can become", not "what things
   are"; design is seen as search under bounded rationality. To tell which kind you are answering, look at what the
   answer finally looks like—that is more reliable than titles or job descriptions.
2. **The two kinds of problems have different success criteria: a researcher must deliver a generalizable, refutable
   regularity or mechanism; an engineer must deliver a solution that meets constraints and can be deployed and
   maintained.** Vincenti (1990) uses aviation history to show that engineering knowledge has its own distinct
   types—design concepts, technical decisions, theoretical tools, data, practical considerations—and cannot be reduced
   to scientific knowledge; Simon (1969) likewise places design under constraints. Corollary: a metric improvement
   with no known mechanism can still be a good engineering contribution, but in science it usually counts only as a
   tuning recipe.
3. **The linear model "engineering = applied science" is a policy narrative, not an accurate description of the R&D
   process.** Bush (1945), in *Science: The Endless Frontier*, presents basic research as the source of technological
   progress—the classic text of this model, and also a target of later criticism; Narayanamurti & Odumosu (2016) argue
   that discovery and invention interact cyclically, and that cutting research into "basic / applied" misleads science
   policy and organizational design. Do not use "upstream / downstream" to rank the two kinds of questions.
4. **Recast the distinction along two dimensions—whether the work pursues understanding and whether it pursues
   use—and researcher and engineer are no longer opposed.** Stokes (1997) uses Pasteur's Quadrant to separate "pursues
   understanding only" (Bohr), "pursues use only" (Edison), and "pursues both" (Pasteur). A single project—even a
   single person—can work in two quadrants at once. Controversy: the quadrant is an analytical framework, not an
   empirical classification of individual studies.
5. **Engineering knowledge comes from failure, iteration, and trade-offs; research knowledge comes from reproducible
   evidence and the exclusion of competing explanations.** Petroski (1985) holds that the core of engineering design
   is anticipating and managing failure, and that successful designs often learn from failure cases; the design
   concepts and technical decisions in Vincenti (1990) are not deduced from scientific theory either. So an engineer's
   "evidence" is often "it works under the constraints and can be fixed when it breaks", rather than "alternative
   explanations were ruled out under controlled conditions".
6. **The same work is engineering in field A and science in field B because fields have different rulers for "what
   counts as a scientific question".** The user's example: changing only one component and only raising operating
   efficiency is generally an engineering problem in urban science, but can be a scientific problem in computer
   science. The reason is the bench worldview: if a field treats "constructing generalizable methods / mechanisms" as
   knowledge, then a method improvement plus "why it works" is a scientific question; if it treats "discovering the
   laws by which its systems operate" as knowledge, component-level efficiency gains are only an engineering problem
   (Kuhn, 1962; Knorr Cetina, 1999); see `bench-worldview.md` for details. Boundary: this is a judgment about field
   conventions, not a universal theorem; different subfields or journals within one discipline may disagree
   [Experience].
7. **What a reviewer asks reveals which side they stand on: researchers push on mechanism and boundaries, engineers on
   metrics, cost, and reliability.** Simon (1947) on bounded rationality is a reminder: engineering decisions never
   seek a global optimum under full information but look for a "satisfying" solution under information, computation,
   and time constraints; judging engineering problems by optimality standards, or scientific problems by "it runs"
   standards, leads to systematic misjudgment. A person is often evaluated by both sets of criteria at once—papers
   look at mechanism, projects look at delivery—and when they conflict, the choice must be made explicit.
8. **Half of research craft is choosing the right problem; half of engineering craft is identifying the real
   constraints—neither is in any design template.** Hamming (1986) argues in his talk that research output depends
   more on problem choice, sustained effort, and an open mind than on talent, and repeatedly urges working on
   important problems and collaborating with excellent people. The engineering counterpart is first telling real
   constraints from fake ones: is the budget a hard constraint or a habit, which comes first—latency or safety, does
   maintainability count as a metric [Experience].
9. **Roles cycle; they are not declarations of allegiance: discovery → invention → rediscovery holds within a single
   person too.** Narayanamurti & Odumosu (2016) argue for breaking the linear separation between discovery and
   invention; Schön (1983) describes practitioners "reflecting in action" and conversing with the situation in
   uncertain, unique settings, with the problem constantly reframed as the work proceeds. Switching back and forth
   between "why" and "how" within one project is normal; locking yourself into one side makes you miss problems.

## How to use it when giving advice

**Judging "am I doing research or engineering right now"**
- A two-sentence self-test: can I state clearly under what conditions this method works and why? Or can I only say
  "the metric went up after the change"? The former is a researcher's question, the latter an engineer's [Experience].
- Write down the form of the answer: a refutable general statement + mechanism = research; a system / component /
  process that is better under constraints = engineering (Simon, 1969; Vincenti, 1990).
- Place yourself on the two-dimensional coordinates of Stokes (1997): does it pursue understanding? Does it pursue
  use? If both, prepare mechanism evidence and use evidence separately, as in Pasteur's Quadrant.
- Finally, check field conventions: what kinds of contribution has the target journal / conference counted as
  scientific contributions in the last two years (for how, see `bench-worldview.md`) [Experience].

**Positioning the contribution in a paper or project report**
- Write the evidence in two blocks: the understanding side (mechanism, boundary of applicability, falsification
  conditions) and the use side (metrics, baselines, cost, deployment conditions), each matched to its own standards
  (Stokes, 1997).
- An engineering contribution must state its constraints and failure boundaries; it cannot report only the best
  result (Petroski, 1985; Simon, 1947).
- If your field treats "change a component + improve efficiency" as a scientific question (as some parts of computer
  science do), you must add "why it works, under what conditions it works, and whether it transfers", turning a
  one-off tuning exercise into a generalizable mechanism; otherwise it will not stand up under research standards
  [Experience].
- If your field treats "the laws by which its systems operate" as a scientific question (as urban science does), do
  not package component changes and efficiency gains as discovering laws—that is an engineering contribution, and an
  engineering / systems track is a better fit [Experience].
- Use different verbs in the contribution statement: "we show / we find" (understanding) versus "we propose / we
  implement" (use); if you mix them, the reviewer will sort them out for you (Stokes, 1997) [Experience].

**Choosing a direction / supervising students**
- Classify the project type before choosing a method: is this a problem of proving a proposition or finding a
  mechanism, or a problem of designing within a constraint space? In design problems, the problem definition and the
  solution evolve together (Buchanan, 1992; Schön, 1983).
- Research taste is exercised through problem choice: pick important problems and avoid ones chosen only because they
  are easy to quantify (Hamming, 1986) [Experience; a transcribed talk, not systematic evidence].
- For engineering-type projects, rehearse failure early: list where it is most likely to break, and start with
  prototypes and destructive tests (Petroski, 1985) [Experience].
- Allow yourself to switch between the two kinds of problems: in much work, the "scientific part" and the "engineering
  part" are two segments of the same cycle (Narayanamurti & Odumosu, 2016).

**Interviews / defenses / self-introductions**
- Three sentences: what my problem is (research or engineering); what my criterion is (mechanism / generality, or
  metrics / constraints); what my boundary is (under what conditions it does not hold) (Simon, 1969; Stokes, 1997)
  [Experience].

## Common misconceptions

| Common saying | How the field sees it | Basis |
|---|---|---|
| Engineering is just applying science to products | The linear model is a policy narrative; discovery and invention interact cyclically, and engineering knowledge has its own types | (Bush, 1945; Narayanamurti & Odumosu, 2016; Vincenti, 1990) |
| Basic research is a cut above applied research | Understanding and use are two dimensions, not a hierarchy; Pasteur's Quadrant has both | (Stokes, 1997) |
| Engineers do not do research | Engineering has its own epistemology: design concepts, technical decisions, data, practical considerations | (Vincenti, 1990) |
| Changed a component and raised efficiency—that is a scientific contribution | Check the field first: in urban science it usually counts as engineering, in computer science it can count as science; without a mechanism it cannot become a scientific question | (Kuhn, 1962; Knorr Cetina, 1999) |
| Engineering problems are just tuning parameters; there is no theory | Engineering makes trade-offs under constraints and bounded rationality, and must anticipate failure | (Simon, 1947; Petroski, 1985) |
| Researchers care only about truth and not about usefulness | Use and understanding can occupy the same quadrant | (Stokes, 1997) |
| Engineering problems rank below scientific problems | Two kinds of problems, two sets of criteria—not a hierarchy; misjudgment comes from using the wrong ruler | (Simon, 1969; Vincenti, 1990) |
| Once the metric improvement is done, someone will explain the mechanism in due course | Mechanism is a causal question; it does not grow automatically out of performance numbers | (Pearl, 2009) |
| A method improvement in a paper is new knowledge | First ask whether it is a generalizable why or a context-specific how; you need both, but write them separately | (Stokes, 1997) |
| You can only choose one role within a project | Discovery and invention cycle; one person can switch back and forth too | (Narayanamurti & Odumosu, 2016; Schön, 1983) |

## Controversies and frontier

- **Linear model vs cyclic model**: the chain in Bush (1945), "basic research → technological progress", is still the
  default narrative of much science and technology policy; Stokes (1997) and Narayanamurti & Odumosu (2016) revise it
  with the quadrant and the cycle. Policy still debates whether basic research should "keep its distance" from
  application [Experience].
- **How far the epistemology of engineering extends**: the cases in Vincenti (1990) are concentrated in aviation
  engineering history, and applying his conclusions to software, bioengineering, and other fields requires
  case-by-case judgment; differences within engineering may be no smaller than those between engineering and science
  [Experience].
- **The boundary under the impact of empirical methods**: when method improvements run ahead of mechanistic
  understanding (large-scale experiments, benchmark-driven work), whether engineering contributions count as
  scientific contributions is not settled even within computer science [Experience; frontier, preliminary].
- **Rigor vs relevance**: Bartunek & Rynes (2014) note that scholars and practitioners are both similar and different,
  with differences often in logic, timescales, communication styles, rigor versus relevance, and incentives; these
  tensions can become research resources. Gulati (2007) argues that boundary spanners are needed. Note that this is
  the "scholar vs practitioner" debate, not the same as "researcher vs engineer", though the structure of the tension
  is similar.
- **Is design a science?** Simon (1969) argues that the sciences of the artificial properly belong among the sciences;
  the epistemology of practice in Schön (1983) emphasizes that design knowledge is generated in action. In what sense
  design research is a science remains unsettled.

## Citation boundaries

- Simon (1969): a philosophical argument, not an empirical study of concrete engineering practice; the ISBN used is the
  1981 second edition, first published 1969.
- Simon (1947): concerned with administrative organization, not a universal conclusion for all disciplines; the ISBN
  used is the 1976 edition.
- Stokes (1997): an analytical framework that redraws basic / applied, not an empirical classification of each study;
  Bohr / Pasteur / Edison are analytical labels.
- Vincenti (1990): cases concentrated in aviation engineering history; extending to other engineering fields requires
  case-by-case judgment.
- Petroski (1985): mainly essays on cases, not a systematic history of engineering.
- Bush (1945): a policy report, a text under discussion, not empirical evidence.
- Narayanamurti & Odumosu (2016): the argument addresses research policy and organizational design, not an empirical
  comparison of specific engineering projects.
- Hamming (1986): a transcribed talk, experiential advice, not systematic research; do not treat it as data-based
  proof.
- Schön (1983): based on cases and interviews from professional practice in architecture, psychotherapy, engineering,
  and other fields; interpretive in orientation.
- Buchanan (1992): a design-theory text; wicked problems is used for design and planning, not as an empirical
  classification.
- Pearl (2009): a causal inference framework leaning toward computer science and statistics; identification problems in
  the social sciences still require design.
- Kuhn (1962) and Knorr Cetina (1999): used to illustrate "field standards differ"; see `bench-worldview.md` for
  citation boundaries; do not treat them as evidence for a specific classification of disciplines.
- Bartunek & Rynes (2014), Gulati (2007): address the "academic vs practitioner" tension in management research; when
  transferring to "researcher vs engineer", say explicitly that it is an analogy.
- "Urban science counts as engineering, computer science counts as science": a field judgment proposed by the user
  (this skill's operational convention), not a literature finding; different subfields / journals may disagree.
