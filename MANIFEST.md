# Claim Boundary Lab (CBL)
## MANIFEST — Project Charter v0.1

**Status:** FROZEN  
**Version:** 0.1  
**Freeze date:** 2026-11-27  
**Repository:** https://github.com/SolvensAmoris/claim-boundary-lab

## 1. Purpose

Claim Boundary Lab (CBL) is a research laboratory for examining the validity and limits of claims as they move from observations to evidence, verification, inference, and generalization.

Its central task is to identify which transitions are supported, which remain unverified, and which exceed the available evidence.

CBL evaluates claims and their evidentiary boundaries. It does not presume that a claim is true because one component, demonstration, correlation, or test is valid.

## 2. Foundational separation

The project preserves the following distinctions:

`CLAIM ≠ OBSERVATION ≠ EVIDENCE ≠ VERIFICATION ≠ GENERALIZATION`

These terms must not be treated as interchangeable. Their operational definitions and validation rules belong to the protocol design phase, not this charter.

## 3. Objectives

- Represent claims in a form that can be examined and challenged.
- Make scope, assumptions, conditions, and dependencies explicit.
- Trace each inference from its supporting evidence.
- Identify unsupported transitions and unjustified universal quantifiers.
- Preserve uncertainty, missing evidence, contradictory evidence, and negative results.
- Define reproducible procedures for evaluating claims.
- Separate empirical findings from interpretation and generalization.

## 4. Non-objectives

CBL is not intended to:
- certify the truth of arbitrary claims automatically;
- infer identity or authorization from correlation alone;
- treat a successful demonstration as proof of a complete system;
- replace domain-specific verification engines;
- establish universal conclusions from narrow samples;
- conduct tests against third-party systems or people without authorization;
- turn absence of evidence into evidence of absence.

## 5. Initial research cases

Two candidate cases define the initial research scope:

- **BTC-001:** claims about Bitcoin transaction rebroadcast, node observation, IP attribution, and the reach of the resulting inference.
- **ZKP-001:** claims about age-verification demonstrations using zero-knowledge proofs, credential provenance, holder binding, revocation, and action authorization.

These are research cases, not accepted findings. Their inclusion does not imply that any associated claim has been verified.

## 6. Methodological constraints

- Every claim must have an explicit scope.
- Evidence must be linked to the exact proposition it supports.
- Observations, interpretations, and conclusions must remain distinguishable.
- Conditions and limitations must be recorded, not hidden in prose.
- Contradictory evidence must remain visible.
- Unknown, unavailable, or insufficient evidence must not silently become a pass or fail.
- Reproducibility and independent corroboration must be assessed explicitly.
- No experiment is considered executed until its procedure, environment, inputs, and results are recorded.

## 7. Relationship to existing work

CBL may reuse methods and components from other projects, but it must not inherit their conclusions by association.

- **Error Mathematics:** methodological foundations, falsifiable distinctions, treatment of uncertainty and negative results.
- **Criptocromo:** potentially reusable mechanisms for behavioral comparison, observables, tolerances, coverage, and censored outcomes.

Reuse requires an explicit interface and suitability assessment. Neither project is presumed to provide a complete claim-evaluation engine.

## 8. Phase boundary

This charter freezes the project's purpose, scope, initial cases, and constraints.

It does **not** freeze:
- the claim data model;
- the evaluation protocol;
- outcome-state semantics;
- evidence-dependency rules;
- engine interfaces;
- experiment designs or thresholds.

Those items belong to the next design phase and must be specified before implementation or execution.

## 9. Change control

Changes to purpose, objectives, non-objectives, initial research scope, or methodological constraints require a new charter version and a documented rationale.

Design documents may evolve beneath this charter, provided they do not silently alter its frozen scope.

---

**Freeze statement:** CBL v0.1 is a bounded research laboratory for evaluating claim boundaries and evidentiary transitions. No claim, case, engine, or experimental result is pre-approved by this manifest.
