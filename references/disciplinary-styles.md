# How disciplines think about problems: Habits of thought, strengths, and blind spots

Answer questions such as "how would a physicist / mathematician / statistician / computer scientist / economist /
sociologist / engineer think about this problem" or "what are this discipline's habits of thought and where are its
blind spots". Use it to align quickly before a cross-disciplinary conversation, to switch to the other side's
criteria when reading their papers, and to choose a mode of argument when writing interdisciplinary material. Finer
general-purpose tools are in `conceptual-tools.md`; disciplinary legitimacy standards are in `bench-worldview.md`;
cross-role issues are in `role-switching.md`.

## Core claims

1. **Every discipline has a style of reasoning about "what counts as a good answer"; a habit of thought is not a
   personality trait but the internalization of that standard.** Hacking (1992) lists styles of reasoning—mathematical,
   laboratory, taxonomic, probabilistic, historical-evolutionary—each with its own objects and standards of truth; the
   study of epistemic cultures (Knorr Cetina, 1999) shows that laboratory organization, instruments, and standards of
   evidence all vary by discipline. The first step in a cross-disciplinary conversation is aligning on "what would
   convince you", not on nouns.
2. **Physics: first find conserved quantities, dimensions, and symmetries, and compress the problem into the fewest
   control parameters; the more a minimal model can explain, the better.** Dimensional consistency is a hard
   constraint and yields dimensionless combinations and scaling relations (Bridgman, 1922); dimensional analysis,
   self-similarity, and intermediate asymptotics are general methods for complex problems: first find the control
   parameters and dimensionless combinations, then derive the scaling law (Barenblatt, 1996). Strength: compresses
   complex problems into a few parameters, gives orders of magnitude and scaling, and the conclusions often transfer
   across scales. Blind spot: the applicability conditions of a minimal model are often forgotten; reductionism
   cannot explain higher-level emergence—every level has new regularities (Anderson, 1972); when a physics model is
   moved to another discipline, the source domain's assumptions are easily carried along unnoticed (economics'
   physics envy is a cautionary tale; Mirowski, 1989).
3. **Mathematics: definitions first, then proof; a counterexample is stronger than an example; look at structure,
   not just numbers.** The problem-solving heuristics of Polya (1945) (understand the problem, devise a plan, execute,
   look back; specialize, generalize, find a related familiar problem) are usable across fields; Wigner (1960)
   notes that mathematics is unreasonably effective in the natural sciences, but this is an observation awaiting
   explanation, not a guarantee. Strength: once proved, a conclusion is certain and transferable; one counterexample
   can kill a false proposition on the spot. Blind spot: whether the model's assumptions hold is not the proof's
   business; "provable" does not answer "worth doing"; borrowing mathematical terms as metaphors causes conceptual
   confusion (Sokal & Bricmont, 1998).
4. **Statistics: everything has variance; look at sampling and design before talking about conclusions; all models
   are wrong, and you move forward by iterative criticism.** Box (1976) sees statistics as "the science of empirical
   learning": learning through iterative model criticism and data checks—all models are wrong, but some are useful;
   Tukey (1962) argues that data analysis should be a science in its own right: dealing with real data, allowing
   exploratory analysis, and forming its own standards of judgment. Strength: quantifies uncertainty and separates
   signal from noise even without a definite model. Blind spot: correlation is not causation—"what happens if we
   change it" requires structural causal models or identification strategies (Pearl, 2009); "significant" does not
   mean "important" [Experience].
5. **Computer science: abstract the problem into algorithms, data structures, and complexity; first ask at what
   scale and under what assumptions it is feasible.** Simon (1969) sees design as search under bounded rationality,
   and much of computer science is the analysis of search spaces, representations, and heuristics; the causal
   models of Pearl (2009) likewise embody the habit of "answering intervention questions with formal
   representations".
   Strength: abstraction and complexity analysis let methods be reused across problems and make scale predictable.
   Blind spot: benchmarks can drift from real distributions; performance numbers are not mechanism (see
   `bench-worldview.md`); "it runs" does not answer "why" [Experience].
6. **Economics: look at incentives and equilibrium—if everyone best-responds under constraints, what happens in
   aggregate; look at change at the margin.** But "rational man" is a benchmark, not a description: bounded
   rationality (Simon, 1947) points out that decision-makers are limited by information, computation, and cognition,
   and can only seek a "satisfying" rather than optimal solution. Strength: predicts system responses to changed
   incentives and gives comparable counterfactual benchmarks. Blind spot: equilibrium assumptions easily ignore
   power, history, and institutions; importing the physics analogy of energy / value misunderstands both sides at
   once (Mirowski, 1989) [Experience].
7. **Ecology / complex systems: look at scale, feedback, and levels; the same phenomenon at a different scale can
   reverse its conclusion.** The scaling of biological structure, metabolism, and locomotion with body mass is set
   by geometric and physical constraints, explaining why animals cannot be scaled up indefinitely (Schmidt-Nielsen,
   1984); each level has new emergent regularities that cannot be derived directly from lower levels (Anderson,
   1972). Strength: can handle multiple scales, feedback, and thresholds at once. Blind spot: scaling exponents are
   statistical regularities, not universal laws (Schmidt-Nielsen, 1984); single-system observations are easily
   taken as universal regularities [Experience].
8. **Sociology: look for mechanisms (under what conditions X leads to Y), using comparison and counterfactuals, not
   single-case intuition.** The discipline is also clearest that standards are maintained by a community: the study
   of epistemic cultures shows that standards of evidence and "what counts as a discovery" vary by discipline
   (Knorr Cetina, 1999); the splits and mergers of disciplines follow a fractal pattern, and new schools often
   reinvent the basic oppositions (Abbott, 2001). Strength: can state the mechanisms that work "under what
   conditions", and restrains treating correlation as causation. Blind spot: mechanisms are hard to quantify and
   replicate; concepts come first and narratives come after the fact [Experience].
9. **Engineering: find satisfying solutions under constraints, make trade-offs, think first about how it will fail;
   "optimal" is an illusion—feasible, reliable, maintainable are the criteria.** Bounded rationality and "design as
   search" are the theoretical versions of this habit (Simon, 1947; Simon, 1969); Petroski (1985) points out that
   the core of engineering design is anticipating and managing failure; Vincenti (1990) shows that engineering
   knowledge has its own types; Mahajan (2010) advocates educated guesses and approximations for early exploration
   rather than exact derivation. Strength: can deliver feasible, reliable, maintainable solutions under real
   constraints. Blind spot: metric-driven work drives systems into local optima; taking "it runs" for "why"
   [Experience].

## How to use it when giving advice

**One-minute comparison table (glance before a meeting / reading a paper / writing a reply)**

| Discipline | First move on a new problem | What convinces it | Common blind spot | Basis |
|---|---|---|---|---|
| Physics | Find conserved quantities / dimensions / symmetries, estimate orders of magnitude | Dimensional consistency, limiting cases, measurable scaling | Minimal models overreach; reductionism | (Barenblatt, 1996; Anderson, 1972) |
| Mathematics | State definitions clearly, give a proof or counterexample | Logical rigor, construction | Assumptions unchecked; terms turned into metaphors | (Polya, 1945; Sokal & Bricmont, 1998) |
| Statistics | First ask how the data was produced and how big the variance is | Sampling design, intervals, replication | Correlation as causation; significant as important | (Box, 1976; Tukey, 1962; Pearl, 2009) |
| Computer science | Abstract into algorithms / representations, talk complexity and assumptions | Reproducible experiments, complexity, boundaries | Benchmarks drift from real distributions | (Simon, 1969) [Experience] |
| Economics | Look at incentives, constraints, and equilibrium | Counterfactuals, incentive compatibility, data | Ignoring power / history; rational man as description | (Simon, 1947; Mirowski, 1989) |
| Ecology | Change scales, look for feedback and thresholds | Scaling relations, long-term observation | Single cases as universal | (Schmidt-Nielsen, 1984; Anderson, 1972) |
| Sociology | Find mechanisms, find comparison groups | Comparative evidence, counterfactuals, process tracing | Concepts first; hard to replicate | (Abbott, 2001) [Experience] |
| Engineering | List constraints, build prototypes, rehearse failure | Metrics, reliability, cost, maintainability | Local optima, metric-driven | (Simon, 1969; Petroski, 1985; Vincenti, 1990) |

**Cross-disciplinary collaboration / meetings**
- Have each person say in one sentence "how our field would refute this idea", and write each discipline's "what
  would convince you" on one sheet of paper (Hacking, 1992; Knorr Cetina, 1999) [Experience]. A common language
  is not automatic; it needs boundary objects (shared data, diagrams, glossaries) (Star & Griesemer, 1989; Galison,
  1997).
- Before borrowing a tool, check whether the assumptions it relies on hold in the target field: dimensional checks
  and scaling thinking can be borrowed, but dimensional analogies in the social sciences need caution (Bridgman,
  1922; Barenblatt, 1996); economics' physics envy is a cautionary tale of bad borrowing (Mirowski, 1989).
- When a discipline's argument fails to convince you, switch to its "what would convince it" list and look for the
  gap there, rather than repeating your own standards [Experience].

**Writing / presenting, organized by audience discipline**
- To statisticians, talk about the design and how the data was produced first (Box, 1976); to physicists, orders of
  magnitude and limiting cases first (Barenblatt, 1996); to mathematicians, definitions and propositions first
  (Polya, 1945); to engineers, constraints, metrics, and failure modes first (Petroski, 1985) [Experience].
- Use other disciplines' blind spots as a self-check: statisticians ask "what is the causal identification" (Pearl,
  2009); physicists ask "are dimensions and scales right" (Bridgman, 1922); engineers ask "how is it most likely to
  fail" (Petroski, 1985) [Experience].

**Choosing collaborators / choosing an advisor**
- See whether the other discipline's strengths cover your blind spots; but don't treat disciplinary style as a
  personal label—differences within a discipline may exceed differences between disciplines [Experience].

## Common misconceptions

| Common saying | How the field sees it | Basis |
|---|---|---|
| Physics thinking is simply more rigorous | Each style of reasoning has its own objects and standards of truth; it is not a hierarchy | (Hacking, 1992) |
| Mathematicizing makes it more scientific | Borrowing terms is not understanding; whether assumptions hold is not the proof's business | (Wigner, 1960; Sokal & Bricmont, 1998) |
| Statistics is computing p-values | Statistics is a science of learning through iterative model criticism | (Box, 1976; Tukey, 1962) |
| Computers are just tools with no scientific questions of their own | The sciences of the artificial study "what things can become"; design is search | (Simon, 1969) |
| Economics assumes everyone is rational, so it is unrealistic | Rational man is a benchmark; bounded rationality is closer to real decisions | (Simon, 1947) |
| Ecology is about balance | It emphasizes scale, feedback, and levels more; conclusions change with scale | (Anderson, 1972; Schmidt-Nielsen, 1984) |
| Sociology just tells stories | Sociology relies on comparison and mechanism, not single-case intuition | (Abbott, 2001) [Experience] |
| Engineering is finding the optimal solution | It seeks satisfying solutions under constraints and bounded rationality, and anticipates failure | (Simon, 1947; Petroski, 1985) |
| All science ultimately reduces to physics | Each level has new emergent regularities that cannot be derived directly from lower levels | (Anderson, 1972) |
| Interdisciplinarity is moving methods over | Assumptions, boundaries, and failure cases must move along too | (Mirowski, 1989) |
| Statistical significance means importance | With large samples small differences are significant too; look at effect size and decisions | [Experience] |
| Dimensional analysis belongs only to physics | Any relation with units / scale must be dimensionally consistent, but analogies in social science need caution | (Bridgman, 1922) |

## Controversies and frontiers

- **Disciplinary styles are ideal types, not personal labels**: the hard / soft and pure / applied dimensions of
  Becher & Trowler (2001) are descriptive; Abbott (2001) notes that disciplinary oppositions are fractal and recur.
  Differences within a discipline may exceed differences between disciplines [Experience].
- **Reductionism vs. emergence**: Anderson (1972) argues that every level has new regularities; physical-style
  unification is still an ideal for many. Both sides have supporters; only the emergence side's classic statement
  is given here [Experience].
- **Are multiple styles of reasoning incommensurable**: Hacking (1992) holds that each style has its own standards;
  whether there is a cross-style universal standard of rationality is philosophically unsettled.
- **The relation between economics and physics**: Mirowski (1989) criticizes economics' physics envy; complex
  systems / econophysics in turn borrow physical tools on their own initiative. Both practices coexist [Experience].
- **Has "data science / machine learning" formed a new disciplinary style**: preliminary; at present it looks more
  like a blend of statistics, computer science, and engineering than an independent style [Experience; unsettled].
- **Will AI tools weaken disciplinary barriers**: unsettled; they lower terminology thresholds but cannot decide
  "what counts as a good answer" for you [Experience].

## Citation boundaries

- Hacking (1992): a work of philosophical history, not a survey of each discipline's current practice.
- Knorr Cetina, 1999: laboratory ethnography of two disciplines, high-energy physics and molecular biology; cannot
  stand for all disciplines.
- Anderson (1972): a short commentary using physics as its example, not an empirical cross-disciplinary comparison.
- Bridgman (1922): mainly physics; dimensional analogies in the social sciences need caution; the ISBN used is the
  AMS reprint.
- Barenblatt (1996): mainly scaling and asymptotics in physics / continua, not a general operating manual.
- Box (1976): a president's address / methodological essay, not empirical research.
- Tukey (1962): a programmatic article, not a concrete methods paper.
- Pearl (2009): a causal-inference framework oriented toward computer science and statistics; identification
  problems in the social sciences still need design.
- Wigner (1960): a talk / philosophical essay; "unreasonable effectiveness" is a rhetorical phrase.
- Polya (1945): mainly mathematical problem solving; extending it to other fields requires judgment.
- Sokal & Bricmont (1998): a polemical work; its targets and representativeness are contested.
- Mirowski (1989): a history of economic thought, not contemporary empirical research.
- Simon (1947): takes administrative organizations as its object, not a universal conclusion for all disciplines;
  the ISBN used is the 1976 reprint.
- Simon (1969): a philosophical argument, not empirical research on concrete engineering practice; the ISBN used is
  for the 1981 second edition, first published 1969.
- Petroski (1985): mostly case essays, not a systematic study of engineering history.
- Vincenti (1990): cases concentrated in the history of aeronautical engineering; applying it to other engineering
  fields requires judgment.
- Schmidt-Nielsen (1984): mainly animal morphology and physiology; scaling exponents are statistical regularities,
  not universal laws.
- Abbott (2001): a macrosociological essay with limited empirical testing.
- Mahajan (2010): mainly heuristic estimation, suited to early exploration and not a substitute for rigorous
  derivation.
- Disciplinary styles are ideal types: don't use "you physicists / statisticians are all like that" to label
  individuals [Experience].
