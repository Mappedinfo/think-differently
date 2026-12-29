# Conceptual tools: Dimensional analysis, limits, scaling, and estimation — checks shared across disciplines

Use when answering questions such as "is this conclusion obviously wrong", "roughly how big is this quantity", "which
parameters should the model include", or "can this scaling / equation be trusted". Read it when the user is modeling,
writing theory, quickly judging feasibility, reviewing someone else's model, or borrowing tools across disciplines;
for how to find analogies see `analogy-and-transfer.md`, and for when analogies fail see `analogy-pitfalls.md`.

## Core claims

1. **Dimensional consistency is the cheapest correctness check across disciplines: if the two sides of an equation
   have different dimensions, it is wrong; if the dimensions match, it is only "not yet wrong".** Bridgman (1922)
   starts from the requirement that relations among physical quantities be dimensionally consistent and derives from
   it which dimensionless combinations can appear and what form the relations can take. How to use: write the unit for
   every variable, then align the dimensions on both sides; a mismatch means a parameter or assumption is missing.
   Conversely, dimensions determine only the functional form; proportionality constants must come from experiment or
   theory. Boundary: Bridgman is mainly about physics; dimensional analogies in the social sciences must be made
   cautiously. Strength of evidence: methodological consensus (standard practice in physics).

2. **Nondimensionalization turns "a problem in this field" into "a problem shared by all scales".** Barenblatt (1996)
   gives the route: identify the controlling parameters, combine them into dimensionless groups, then derive scaling
   laws and intermediate asymptotics—small-scale details wash out at large scales, leaving a universal form.
   Schmidt-Nielsen (1984) uses this to explain why animals cannot be scaled up indefinitely: the scaling of structure,
   metabolism, and locomotion with body weight is set by geometric and physical constraints. Bettencourt et al. (2007)
   apply the same method to cities: infrastructure, economic output, crime, and so on scale sublinearly or
   superlinearly with population size. **The same tool for "how things change with scale" can go from animals to
   cities.** Strength of evidence: scaling relations are robust empirical regularities; the mechanism is still
   contested (see "Controversies and frontier").

3. **Check limiting cases and extreme values first: if a model behaves absurdly at 0, ∞, very large, or very small
   values, it is probably wrong.** Mahajan (2010) treats dimensions, extreme cases, analogy, and approximation as the
   four heuristics of street-fighting mathematics for quickly estimating and checking answers; extreme cases include
   pushing parameters to 0 or infinity, setting every quantity to 1, and looking at the worst case. Specialization
   in Polya (1945) is the same move: solve a special case first, then generalize, and check whether the general
   formula really contains the special case. **If a general conclusion fails on a special case, the conclusion must
   change.**

4. **Fermi estimation is not guessing: split the problem into factors that can be estimated independently, and use
   orders of magnitude to rule out directions.** Weinstein & Adam (2008) break the problem into factors that can each
   be estimated, using order-of-magnitude reasoning to give a rough but useful answer; Mahajan (2014) treats
   divide-and-conquer, abstraction, and proportional reasoning as general means of mastering complexity. **The purpose
   of estimation is elimination, not proof**: when two options differ by two orders of magnitude, arguing details is
   pointless; only when they are close is it worth going back to precise calculation. Boundary: estimation cannot
   replace precise measurement or go into a conclusion that needs exact numbers. Strength of evidence: practical
   methodology, not an empirical finding.

5. **Conservation laws and symmetry first mark out what cannot change, and only then discuss what can.** The standard
   move in physics is to look first for conserved quantities (energy, momentum, probability normalization, total
   budget), then for symmetries (translation, rotation, scaling, permutation invariance)—symmetry determines which
   conclusions are structurally impossible. Anderson (1972) uses symmetry breaking to explain hierarchy: higher-level
   emergent regularities appear only after the lower-level symmetry is broken, so "lower-level laws imply everything"
   does not hold. **For non-physical problems, asking first "is the total conserved, does swapping the axes matter,
   does reordering change it" is often faster than modeling directly.** Boundary: conservation laws and symmetry are
   modeling assumptions, not rhetoric; Anderson is a short physics commentary, not a cross-disciplinary empirical
   study.

6. **All models are wrong, some are useful: the value of a toy model is to isolate one mechanism, not to predict.**
   Box (1976) makes the central claim that all models are inexact, but they can become useful through iterations of
   "build—criticize—test". Hesse (1966) adds an operating rule: a model is an analogical construct, and one must
   distinguish which relations are positive analogies, which are negative, and which are merely neutral. How to use: a
   toy model keeps only one or two variables to show that "this mechanism alone is enough to produce that
   phenomenon"; it should not be treated as a prediction tool. **When writing a toy model, put "what I deliberately
   ignored" in the first paragraph.** Strength of evidence: methodological consensus.

7. **Thought experiments and counterfactuals are close cousins of the toy model: push the conditions to the impossible
   and see which assumption is doing the work.** Pearl (2009) uses structural causal models and the do-operator to
   distinguish "observing X" from "intervening on X"—a formalization of counterfactuals; the analysis in Nersessian
   (2008) of cases such as Maxwell's electromagnetism shows that scientific concepts are often generated through
   analogy, visual reasoning, and thought experiments. How to use: write down an idealized experiment, make the boundary
   conditions and "what if we intervened" explicit; if the conclusion depends on an unobservable assumption, flag it.
   **The output of a thought experiment is a hypothesis, not evidence.**

8. **The level of abstraction decides whose problem it is: change the level and both the variables and the
   regularities change.** Anderson (1972) gives the standard statement, "more is different": each level has emergent
   regularities that cannot be derived directly from the level below, so different levels need different disciplinary
   tools. Mahajan (2014) lists abstraction as the first step in mastering complexity: decide what to ignore, then
   decide what to compute. The "find a related familiar problem" and "auxiliary problem" moves in Polya (1945) are
   entry-level versions of changing representation; duality in mathematics and optimization (primal–dual, Fourier
   transform, Lagrange multipliers) is a strong version of the same idea: turn constraints into variables, turn minimization into
   maximization, and the problem may become simpler (duality is disciplinary common knowledge, with no dedicated
   source in the list; marked [Experience]). Counterexamples are the final check: a universal claim is refuted by a
   single counterexample, and specialization in Polya (1945) often forces one out.

## How to use it when giving advice

**Starting a new problem: write out three sheets first**
- Sheet 1, quantities and units: list all variables and their dimensions, check that both sides of each equation agree
  (Bridgman, 1922); form candidate dimensionless groups and see which parameters cancel (Barenblatt, 1996).
- Sheet 2, order of magnitude: split the answer into independently estimable factors and do a Fermi estimate
  (Weinstein & Adam, 2008); go coarse to fine—if the order of magnitude is off, do not move on to precise calculation.
- Sheet 3, extreme cases: set each parameter to 0, 1, ∞ and see whether the conclusion contradicts itself or violates
  a conserved quantity (Mahajan, 2010; Polya, 1945).

**Testing someone else's model or conclusion**
- Dimensional check: reject outright any formula whose units do not balance (Bridgman, 1922).
- Limit check: push the model to parameter boundaries and ask "is it still reasonable here" (Mahajan, 2010).
- Scale check: is the scaling exponent the conclusion relies on stable across scales, and do the samples fall in the
  same scale range (Barenblatt, 1996; Schmidt-Nielsen, 1984).
- Conservation check: does the model allow total budget, probability, mass, or permutations to decrease? If they
  cannot and the model decreases them, it is wrong [Experience].
- Counterexample check: try to construct a case that satisfies all premises but violates the conclusion (Polya, 1945).
- Mechanism check: a scaling exponent and a correlation are not themselves causal mechanisms; ask "what process
  produced this number" (Bettencourt et al., 2007).

**Tool quick reference: which to use when**

| Tool | Answers | How to use | When it fails |
|---|---|---|---|
| Dimensional analysis | Is the structure of the formula right | Form dimensionless groups, align units (Bridgman, 1922) | Gives no constants; analogies to social science need caution |
| Nondimensionalization / scaling laws | Is there a universal regularity across scales | Find controlling parameters and exponents (Barenblatt, 1996) | Fails when scale separation does not hold |
| Limits / extreme values | Is the model absurd at its boundaries | Set parameters to 0, 1, ∞ (Mahajan, 2010) | Only a necessary, not sufficient, check: passing it does not make the model right |
| Fermi estimation | How big is it, is it worth computing precisely | Split into factors and multiply (Weinstein & Adam, 2008) | When exact numbers and precision are required |
| Conservation laws / symmetry | Which conclusions are structurally impossible | Find invariants and transformation invariances [Experience] | Treating approximate conservation as exact leads to error |
| Toy model | Which mechanism is sufficient to produce the phenomenon | Keep only 1–2 variables, state what is ignored (Box, 1976) | Cannot be used for prediction; extrapolation distorts |
| Thought experiment / counterfactual | Which assumption is doing the work | State the intervention and boundary conditions explicitly (Pearl, 2009) | The output is a hypothesis, not evidence |
| Level of abstraction | Which level the problem belongs to, what to ignore | Specify the level and the ignored terms (Anderson, 1972; Mahajan, 2014) | Cross-level inference misses emergent regularities |
| Related / auxiliary problems / duality | Can a change of representation simplify it | Change variables, change the objective function [Experience] | Constraints and boundaries may change under the transformation |
| Counterexample | Does a universal claim hold | Specialize to the simplest case (Polya, 1945) | No counterexample only means none found yet, not proved |

**When borrowing a tool across disciplines**
- First check whether the assumptions the tool relies on (continuity, equilibrium, identical distribution, linearity,
  scale separation) hold in the target field, then borrow it (Barenblatt, 1996; Bridgman, 1922).
- Borrow the "how to test it" along with the tool: examine dimensions, limits, and data fitting together (Mahajan,
  2010; Box, 1976).
- Transferring scaling laws is a success story, but exponents are only empirical regularities: do not treat urban
  scaling exponents as causal mechanisms (Bettencourt et al., 2007).

**When addressing decision-makers**
- Give orders of magnitude and ranges, not falsely precise decimals; state which assumption each estimate used
  [Experience].
- Write the estimate as a testable prediction: say what data would refute it (Box, 1976).

## Common misconceptions

| Common saying | How the field sees it | Basis |
|---|---|---|
| Dimensions and units are just formalism | Dimensional inconsistency is certain error; this is the cheapest correctness check | (Bridgman, 1922) |
| Change of scale does not affect the laws | Scaling laws are set by geometric and physical constraints; exponents are empirical regularities | (Barenblatt, 1996; Schmidt-Nielsen, 1984) |
| The more detailed the model, the more reliable | All models are wrong, some are useful; toy models isolate mechanisms | (Box, 1976) |
| Estimates are inaccurate, so they are worthless | Order-of-magnitude estimates suffice to rule out directions and options | (Weinstein & Adam, 2008; Mahajan, 2010) |
| A good fit within the data range is enough | Also check extreme cases, cross-scale behavior, and counterexamples | (Mahajan, 2010; Polya, 1945) |
| Lower-level laws explain higher-level phenomena | Each level has emergent regularities that cannot be derived directly | (Anderson, 1972) |
| If it works in physics it applies directly to society | Dimensional and conservation assumptions may not hold; analogies must be tested | (Bridgman, 1922; Anderson, 1972) |
| Correlation is causation | Distinguish observation from intervention | (Pearl, 2009) |
| Tools transfer across disciplines unconditionally | Tools rely on assumptions such as scale, equilibrium, and identical distribution | (Barenblatt, 1996) |
| Estimation is for giving precise answers | Estimation is for elimination, not proof | (Mahajan, 2010) |

## Controversies and frontier

- **The mechanism behind urban scaling laws** (contested): Bettencourt et al. (2007) report superlinear / sublinear
  scaling relations, but the exponents come from cross-sectional data, not from a causal mechanism; the robustness
  and universality of the exponents are also contested (Arcaute et al., 2015); later work offers different
  explanations for "why the exponent has this value". Do not write "scaling laws" as "cities run by laws like
  organisms".
- **Whether dimensional analysis applies to the social sciences**: the framework in Bridgman (1922) is mainly about
  physics; dimensional analogies in the social sciences often remain at the level of metaphor, a mild version of
  "physics envy" (see `analogy-pitfalls.md`).
- **Why mathematics is unreasonably effective in the natural sciences**: Wigner (1960) raises this as a philosophical
  wonder; it is a rhetorical formulation, not empirical research, and cannot be used to prove that "mathematics must
  be effective".
- **The boundary of "all models are wrong, some are useful"**: Box (1976) is a methodological essay, not empirical
  work; it does not imply that "more precise models are unnecessary".
- **Where the boundary of a good heuristic lies**: the heuristics in Mahajan (2010) are for early exploration, not
  proof; there is no algorithm for "which approximation to use"—it depends on judgment [Experience].
- **A new combination of mechanistic constraints and data** (frontier, preliminary): embedding equations as
  constraints in neural networks (e.g., Raissi et al., 2019) is a new "data + mechanism" approach, with validation
  concentrated on a set of PDE benchmark problems; it cannot be taken as a general rule.

## Citation boundaries

- Bridgman (1922): mainly physics; dimensional analogies in the social sciences need caution; the ISBN used is the
  AMS reprint.
- Barenblatt (1996): dimensional analysis gives structure, not constants; intermediate asymptotics rely on the
  assumption of scale separation.
- Schmidt-Nielsen (1984): mainly animal morphology and physiology; scaling exponents are statistical regularities,
  not universal laws.
- Bettencourt et al. (2007): scaling relations based on cross-sectional data; the scaling exponent itself is not a
  causal mechanism.
- Mahajan (2010): heuristics are for early exploration and checking, not proof, and do not replace rigorous
  derivation.
- Mahajan (2014): a strategy for breaking complexity into estimable parts, not a concrete measurement method.
- Weinstein & Adam (2008): order-of-magnitude estimation, not for situations requiring exact numbers.
- Polya (1945): mainly mathematical problem solving; extending it to other fields requires judgment.
- Box (1976): a presidential address / methodological essay, not empirical research.
- Anderson (1972): a short commentary using physics as its example, not a cross-disciplinary empirical comparison.
- Pearl (2009): a causal inference framework leaning toward computer science and statistics; identification problems in
  the social sciences still require design.
- Hesse (1966): a work in philosophy of science, using history of physics as its example, not an operating manual.
- Nersessian (2008): a cognitive-historical analysis based on history-of-science cases, not a controlled experiment.
- Wigner (1960): a lecture / philosophical essay; "unreasonable effectiveness" is a rhetorical formulation.
- Raissi et al. (2019): a methods paper whose validation is concentrated on a set of PDE benchmark problems.
