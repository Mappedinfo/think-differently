# Cross-disciplinary case bank: How other disciplines "move" their own problem into another discipline's problem

Read this when answering questions such as "is there a precedent", "how has another field handled a similar
problem", or "can this method be moved over from X". It gives only cases and boundaries: how transfer works is in
`analogy-and-transfer.md`, common failures in `analogy-pitfalls.md`. Each case marks "what structure was moved" and
"what was not moved"—memorizing only the conclusion will ruin the analogy.

## Core claims

1. **Successful transfer moves relational structure or functional principles, not nouns.** McCulloch & Pitts (1943)
   describe neural networks with logical calculus, showing that neural activity can implement propositional
   logic—a classic transfer from neuroscience to computing and artificial intelligence; Vincent et al. (2006)
   define biomimetics as abstracting the functional principles of biological systems and reusing them in
   engineering. Conversely, borrowing words without structure is a failure case (see item 7).

2. **Scaling is one of the most widely influential "universal grammars" transferred from physics to other fields.**
   The dimensional analysis and self-similarity methods of Barenblatt (1996), the biological scaling of
   Schmidt-Nielsen (1984) (body size–metabolism–locomotion set by geometric and physical constraints), and urban
   scaling (Bettencourt et al., 2007) (infrastructure sublinear, economy and innovation superlinear)—the same move
   of "first find control parameters and dimensionless combinations, then derive power laws" recurs from animal body
   size to city indicators. Boundary: scaling relations are statistical regularities, not causal mechanisms in themselves; the
   robustness and universality of urban scaling exponents are contested (Arcaute et al., 2015).

3. **Every level has its own emergent regularities, and cross-level transfer has a ceiling.** Anderson (1972) puts
   it as "more is different": higher-level complex systems show new regularities that cannot be derived directly from
   lower-level ones. So "taking a curve from a physics paper to explain the city" gets you the shape, not the
   city's mechanism—urban scaling research itself stresses that scaling exponents are not causation (Bettencourt
   et al., 2007).

4. **Algorithmic transfer "nature → artifact" works by cutting the biological mechanism down to operators.**
   The genetic algorithm of Holland (1975) keeps only selection, mutation, and replication; the ant colony
   algorithm of Dorigo et al. (1996) keeps only pheromone positive feedback. What is moved is a mechanism simplified into operators,
   not a full biological explanation—the parts cut away (ecology, physiology, colony behavior) are not omissions
   but the precondition for this kind of transfer to work.

5. **Some transfers "borrow language" rather than "borrow phenomena": mathematics → natural science.** Wigner
   (1960) marvels that mathematical concepts are unreasonably effective in the natural sciences and notes that
   this effectiveness is both surprising and hard to explain: mathematics is a structure that exists first, and
   natural science looks for the part that can correspond to it. It is a reminder: some cross-disciplinary
   "borrowing" is really the target discipline discovering that its own problem can be expressed by a ready-made
   mathematical structure (scaling, symmetry, optimization), a different direction from "moving phenomena".

6. **New methods often come from the mutual embedding of two disciplines, not one-way transfer.** Raissi et al.
   (2019) embed physical equations as constraints in neural networks (physics-informed neural network), so machine
   learning moves from pure data fitting to "data + mechanism"; neural networks in turn provide a new tool for
   solving PDEs. Conditions: the equations are known; validation is concentrated on a few benchmark PDEs, not a
   general solver.

7. **Failure cases belong in the case bank too.** Mirowski (1989): economics imported the physics analogy of
   energy / value into its theory, misunderstanding physics and naturalizing value theory; Sokal & Bricmont (1998):
   using mathematical and physical terms as loose metaphors. The lesson is not "don't go cross-disciplinary" but
   "before moving, say clearly how the source concept is defined and tested in its own field".

8. **The output of cross-disciplinary transfer is mostly tinkering, not deduction from a blueprint.** Jacob (1977)
   says evolution does not design from a blueprint but assembles new functions from ready-made parts.
   Cross-disciplinary borrowing is often like this too: taking tools that evolved for other problems and modifying
   them for use in one's own field—so "does it look like the original" is not the criterion; "does it work in this
   field, and where are its boundaries" is.

## Case bank

| Direction | Source field → target field | Structure moved over | Literature | What was not moved (boundary) |
|---|---|---|---|---|
| Scaling | Physics / complex systems → urban science | Scaling laws of city indicators with population (infrastructure sublinear, economy and innovation superlinear) | (Bettencourt et al., 2007) | Cross-sectional scaling is not a causal mechanism; a city is not a particle |
| Scaling | Geometry / physics → animal morphology and physiology | Body surface area ratio, scaling of metabolism and locomotion | (Schmidt-Nielsen, 1984) | Scaling exponents are statistical regularities, not universal laws |
| Tool | Dimensional analysis → general problems | Dimensionless combinations, self-similarity, intermediate asymptotics | (Barenblatt, 1996; Bridgman, 1922) | You must first pick the right control parameters; dimensional analogies in social science need caution |
| Language | Mathematics → natural science | Correspondence between mathematical structures and natural laws | (Wigner, 1960) | The effectiveness itself is hard to explain; it is a talk essay, not empirical research |
| Mechanism | Neuroscience → computing and AI | Logical calculus describing neural networks: neural activity can express propositional logic | (McCulloch & Pitts, 1943) | Ignores continuity and learning mechanisms; the model is highly simplified |
| Mechanism | Evolutionary biology → optimization algorithms | Selection, mutation, replication | (Holland, 1975) | Early theory; performance discussion limited by the computing conditions of the time |
| Mechanism | Social insects → combinatorial optimization | Cooperative pathfinding by pheromone positive feedback | (Dorigo et al., 1996) | It is an abstract mechanism, not a full model of ant behavior |
| Principle | Biological functional principles → engineering | Abstracted functional principles, not appearance | (Vincent et al., 2006) | Requires cross-disciplinary teams and systems methods; not surface mimicry |
| Constraint | Physical equations → machine learning | Embedding PDEs as constraints in a network | (Raissi et al., 2019) | Equations must be known; validation concentrated on benchmark PDEs |
| Mode | Evolution → innovation | Tinkering: assembling new functions from ready-made parts | (Jacob, 1977) | Essayistic argument, not a testable methodology |
| Counterexample | Physics → economics | Energy / value analogy | (Mirowski, 1989) | Misreads physics, naturalizes value; history of thought, not contemporary empirical work |
| Counterexample | Mathematical / physical terms → humanities and social sciences | Terms as metaphors | (Sokal & Bricmont, 1998) | Polemical work; targets and representativeness contested |

**Background cases (not in this skill's reference list; verify separately before citing in an answer)**

- The quantitative revolution in geography: in the 1950s–60s geography turned from regional description to the
  search for spatial regularities, introducing statistical tests and spatial interaction models. Schaefer is often
  named as the standard-bearer. This episode appears in disciplinary histories, but this table has no matching
  reference.
- Spatial interaction models in urban and regional science: around 1970 Wilson derived gravity-type models by
  entropy maximization, bringing statistical-physics reasoning into urban modeling. Also not in this table.
- Econophysics: since the 1990s, statistical-physics tools for distributions and correlations have been used to
  analyze financial and economic data. The table has only the failure case Mirowski (1989), no positive case
  reference.
- Later "biology → algorithm" cases such as artificial immune algorithms: the table has only the genetic algorithm
  and ant colony examples; do not fill in references for the rest from memory.
- Popularization of biomimetics (Benyus): the often-cited popular book on biomimetics is not in this table; for
  academic citation on biomimetics methods and boundaries, use Vincent et al. (2006).

## How to use it when giving advice

**Finding precedents**

- First distinguish which kind you want to borrow: phenomena (a similar structure exists elsewhere), methods
  (mature tools exist), language (a ready-made mathematical structure exists), constraints (embedding domain
  knowledge in a method)—each corresponds to a different row of the case bank [Experience].
- Once you find a precedent, the first thing is to read its boundaries and criticisms, not just its successes
  (Hesse, 1966; Vincent et al., 2006).
- When citing a precedent, give three things: the source field, what was moved, and what was not. Writing
  "drawing on field X" alone is as good as saying nothing.

**Judging whether a cross-disciplinary direction is mature**

- See whether "abstracted general-purpose tools" have appeared: scaling and dimensions (Barenblatt, 1996),
  algorithmic operators (Holland, 1975; Dorigo et al., 1996), embedding equations in models (Raissi et al., 2019).
  Work that stays at the level of borrowing words is probably not yet mature (Sokal & Bricmont, 1998).
- See whether there are testable within-field predictions: urban scaling gives testable exponents, but the causal
  mechanism needs a separate design (Bettencourt et al., 2007).
- See whether the source field is being misread: problems of the Mirowski (1989) type recur in cross-disciplinary
  booms.

**Writing a "cross-disciplinary" contribution for a paper**

- State your position in the transfer chain: source method → the abstraction or adaptation you made → results on
  the target problem [Experience].
- Rewrite "we borrowed X's framework" as "which relation of X corresponds to what in Y, what we changed, and where
  it does not hold" [Experience].
- Don't hide the negative conditions: state the source field's failure conditions (Hesse, 1966).

## Common misconceptions

| Common saying | How insiders see it | Basis |
|---|---|---|
| Physics scaling laws can explain cities | Scaling relations are statistical regularities, not causal mechanisms; cross-level emergence exists | (Bettencourt et al., 2007; Anderson, 1972) |
| Neural networks are modeled on the brain | The source is a highly simplified formal neuron model that ignores continuity and learning mechanisms | (McCulloch & Pitts, 1943) |
| Genetic algorithms and ant colony algorithms prove evolution or ant behavior | The algorithms moved only the operators of selection / mutation / replication or pheromone positive feedback; they do not explain biology | (Holland, 1975; Dorigo et al., 1996) |
| Biomimetics is looking like a living thing | Biomimetics moves abstracted functional principles, not appearance | (Vincent et al., 2006) |
| Mathematics works so well in physics that it must be the language of nature | Wigner himself says this effectiveness is surprising and hard to explain; it is a question, not a conclusion | (Wigner, 1960) |
| If economics models itself on physics, it can become a science | The lesson of the energy / value analogy gone wrong | (Mirowski, 1989) |
| Interdisciplinarity is using another discipline's theory to explain your own | Successful cases are mostly mutual tool embedding or abstracting mechanisms into operators; one-way transfer is rarer | (Raissi et al., 2019; Holland, 1975) |
| The more the transfer resembles the original, the better | Transfer works through abstraction and adaptation; not resembling the original is not a flaw | (Jacob, 1977; Vincent et al., 2006) |

## Controversies and frontiers

- **Can scaling laws explain cities** (mainstream view contested): Bettencourt et al. (2007) give influential
  scaling relations (infrastructure sublinear, socioeconomic output superlinear); Arcaute et al. (2015) test with
  thousands of boundary divisions and find most indicators are approximately linear with population, with no
  universal scaling law confirmed; another critique holds that cross-sectional scaling does not provide a causal
  mechanism. This is the old debate of "describing regularities vs. explaining mechanisms"—give both sides; when
  citing the former's conclusions, carry the latter's qualification.
- **"Mechanism + data" methods** (frontier, preliminary evidence): Raissi et al. (2019) embed equations in a
  network, with validation concentrated on several PDE benchmarks; known equations are a precondition, and this
  cannot be extrapolated into a general "scientific machine learning" conclusion.
- **The position of econophysics** (no positive reference in the table): this table has only the failure case
  Mirowski (1989) and cannot give a literature-based evaluation; when asked, say so and look for other references.

## Citation boundaries

- Bettencourt et al. (2007): scaling relations from cross-sectional data; scaling exponents are not causal
  mechanisms and cannot be written as "cities getting bigger causes…".
- Schmidt-Nielsen (1984): mainly animal morphology and physiology; scaling exponents are statistical regularities,
  not universal laws.
- Barenblatt (1996), Bridgman (1922): mainly physics and applied mathematics; dimensional analogies in the social
  sciences need caution.
- Wigner (1960): a talk / philosophical essay; "unreasonable effectiveness" is a rhetorical phrase, not an
  empirical finding.
- McCulloch & Pitts (1943): a highly simplified formal model, cited only as an intellectual-history source.
- Holland (1975): an early theoretical work; discussion of algorithm performance is limited by the computing
  conditions of its time.
- Dorigo et al. (1996): abstracts ant behavior into an algorithm, not a complete theory of ant behavior itself.
- Vincent et al. (2006): a review of biomimetics practice; its conclusions apply most directly to the biomimetics
  field.
- Raissi et al. (2019): a methods paper, with validation concentrated on several PDE benchmark problems.
- Jacob (1977): an essayistic argument using biological evolution as its example, not a testable cross-disciplinary
  methodology.
- Mirowski (1989): a history of economic thought, not contemporary empirical research.
- Sokal & Bricmont (1998): a polemical work; targets and representativeness contested.
- Background cases (the quantitative revolution in geography, Wilson's spatial interaction models, econophysics,
  artificial immune algorithms): not in this table; if used in an answer, mark [Citation to verify] or check
  separately; do not write them as cited judgments.
