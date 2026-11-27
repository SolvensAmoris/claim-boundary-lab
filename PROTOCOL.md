# CBL Evaluation Protocol
## Design Draft v0.1

**Status:** DESIGN DRAFT  
**Charter:** MANIFEST v0.1  
**Execution status:** NOT AUTHORIZED BY THIS DOCUMENT

## 1. Evaluation unit

The primary unit is an explicitly scoped claim, not a source, experiment, technology, or narrative.

A claim must be decomposed when it contains multiple independently testable propositions or inference steps. The original wording is retained alongside the normalized proposition so that normalization cannot silently strengthen or weaken it.

## 2. Required evaluation sequence

1. **Capture:** preserve the exact claim, source, date, context, and wording.
2. **Normalize:** express the proposition without changing its meaning; record ambiguities.
3. **Scope:** specify domain, population, time window, conditions, exclusions, and quantifiers.
4. **Decompose:** identify atomic subclaims and the dependencies between them.
5. **Operationalize:** define what observation would count for or against each subclaim.
6. **Map evidence:** associate each evidence item with the exact proposition and inference edge it bears on.
7. **Assess quality:** examine provenance, integrity, relevance, independence, coverage, limitations, and reproducibility.
8. **Evaluate:** apply predeclared verification conditions and record contrary evidence.
9. **Bound inference:** determine which conclusions are licensed and where extrapolation begins.
10. **Report:** publish results, uncertainty, unresolved dependencies, and reproducibility materials.

The sequence is a required logical order. A later stage must not conceal a failure or unresolved ambiguity in an earlier stage.

## 3. Claim decomposition and inference graph

Represent reasoning as a directed graph:

- nodes: claims, observations, evidence items, and conclusions;
- edges: support, contradiction, derivation, dependency, or assumption.

Every conclusion must have a traceable path to its supporting evidence. An edge marked as an assumption must never be rendered as an observed fact.

A source may support one subclaim while failing to support the next inference. Support does not propagate automatically across graph edges.

## 4. Evidence assessment

Each evidence item is assessed separately for:

- provenance and source identity;
- integrity and version;
- temporal relevance;
- directness and relevance to the proposition;
- independence from other evidence;
- completeness and coverage;
- known limitations and plausible alternative explanations;
- reproducibility or independent verification.

Multiple reports derived from one underlying source do not count as independent corroboration merely because they are separate publications.

## 5. Result dimensions

Do not collapse all evaluation results into one Boolean.

At minimum, report two separate dimensions:

**A. Proposition assessment**
- SUPPORTED: the specified evidence and criteria support the scoped proposition.
- CONTRADICTED: qualifying evidence conflicts with the scoped proposition.
- INDETERMINATE: available evidence cannot resolve the proposition.
- NOT_EVALUATED: required evaluation has not been performed.

**B. Scope assessment**
- IN_SCOPE: the proposition is within the declared evaluation boundary.
- PARTIALLY_IN_SCOPE: only identified parts can be evaluated.
- OUT_OF_SCOPE: the proposition cannot be assessed under this protocol or declared boundary.

SUPPORTED does not mean universally true. CONTRADICTED applies to the proposition as operationalized and scoped; it does not automatically refute a broader or differently worded claim. OUT_OF_SCOPE is not a negative empirical result.

Evidence availability, evidence quality, and execution status must also be reported as explicit fields, not inferred from these labels.

## 6. Universal and high-scope claims

Claims containing terms such as “all”, “every”, “always”, “never”, or equivalent quantifiers require explicit population and boundary definitions.

A valid counterexample may contradict a genuinely universal proposition. A finite sample that contains no counterexample does not, by itself, establish universality.

Any generalization must state:
- target population;
- sampling frame and selection method;
- sample size and coverage;
- relevant configurations and environmental conditions;
- uncertainty and known blind spots;
- the inference rule connecting sample to population.

## 7. Missing, conflicting, and censored information

Missing evidence is not automatically evidence against a claim. Conflicting evidence must not be averaged away without a justified model. Censored or unavailable observations must remain distinguishable from negative observations.

If a required precondition, source, or observation is unavailable, the evaluator must not silently substitute a favorable or unfavorable value.

## 8. Experiment boundary

No experiment may begin until a separate experiment specification defines:
- question and scoped hypotheses;
- environment and authorization;
- variables, controls, and sampling;
- procedure and instrumentation;
- success, failure, and inconclusive criteria;
- safety and privacy constraints;
- analysis plan and reproducibility package.

This protocol draft does not authorize network probing, third-party testing, deanonymization, or interaction with systems without permission.

## 9. Reporting minimum

Every evaluation report must include:
- exact original claim and normalized claim;
- scope and assumptions;
- decomposition and inference graph;
- evidence register and provenance;
- method and predeclared criteria;
- results by dimension;
- contradictory, missing, and censored evidence;
- limitations and alternative explanations;
- permitted conclusion and prohibited extrapolations;
- reproducibility record.

## 10. Open design questions

The following remain unresolved and must be settled before implementation:
- formal schema and validation rules;
- evidence quality rubric and whether it is ordinal or categorical;
- independence/corroboration model;
- confidence or uncertainty representation, if any;
- graph semantics and cycle handling;
- evaluator conformance tests;
- versioning and immutable result records.
