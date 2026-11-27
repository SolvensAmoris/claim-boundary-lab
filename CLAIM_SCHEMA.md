# CBL Claim and Evidence Schema
## Design Draft v0.1

**Status:** DESIGN DRAFT  
**Protocol:** PROTOCOL v0.1  
**Implementation status:** NOT IMPLEMENTED

This document defines the conceptual records required by CBL. It is not yet a machine-validated JSON Schema. Field names and constraints remain subject to review before implementation.

## 1. Claim record

Every claim record must contain:

| Field | Requirement | Meaning |
|---|---|---|
| claim_id | required, unique | Stable identifier |
| original_text | required | Exact wording as captured |
| source_ref | required | Source locator and capture metadata |
| normalized_proposition | required | Explicit proposition preserving original meaning |
| scope | required | Domain, population, time, conditions, exclusions |
| quantifier | required | Universal, existential, probabilistic, conditional, unspecified |
| assumptions | required, may be empty | Premises not established by the claim itself |
| subclaim_ids | required, may be empty | Atomic claims derived from this claim |
| status | required | Lifecycle status, not truth assessment |
| version | required | Record version |

The source record must preserve author or publisher where known, publication or capture date, URL or archival locator, and the exact excerpt or location used. Unknown metadata must be marked unknown, not guessed.

## 2. Evidence record

Each evidence item is a separate immutable record:

| Field | Requirement | Meaning |
|---|---|---|
| evidence_id | required, unique | Stable identifier |
| evidence_type | required | Observation, measurement, document, dataset, testimony, artifact, or other declared type |
| source_ref | required | Origin and retrieval/capture details |
| content_digest | conditional | Integrity digest when bytes are available |
| observed_at | required when applicable | Time of observation |
| collected_at | required | Time collected |
| method | required | How the evidence was obtained |
| supports | required, may be empty | Claim or inference-edge IDs supported |
| contradicts | required, may be empty | Claim or inference-edge IDs contradicted |
| limitations | required, may be empty | Known constraints |
| independence_group | required | Group for identifying shared underlying sources |
| reproducibility_ref | optional | Procedure or materials for reproduction |

Evidence does not become independent merely by being copied, republished, summarized, or cited by another source.

## 3. Scope object

Scope must be explicit and structured:

- domain;
- target population or system;
- sampling frame, if applicable;
- geographic boundary, if applicable;
- time interval;
- operating conditions and configurations;
- inclusion criteria;
- exclusion criteria;
- quantifier and its reference class;
- known blind spots.

If a field is not applicable, record that explicitly. If it is relevant but unknown, record UNKNOWN. Do not conflate the two.

## 4. Inference edge

Every nontrivial transition must be represented:

- edge_id;
- from_id;
- to_id;
- relation: SUPPORTS, CONTRADICTS, DERIVES, DEPENDS_ON, or ASSUMES;
- warrant: the stated reasoning connecting source and conclusion;
- conditions;
- evidence_ids;
- assessment;
- limitations.

An ASSUMES edge is not evidence. A SUPPORTS edge does not imply that downstream claims are supported without evaluating each intervening edge.

## 5. Evaluation record

Evaluation results must preserve separate dimensions:

**Proposition assessment:** SUPPORTED, CONTRADICTED, INDETERMINATE, NOT_EVALUATED.

**Scope assessment:** IN_SCOPE, PARTIALLY_IN_SCOPE, OUT_OF_SCOPE.

Also required:
- evaluation_id and protocol_version;
- claim_id and claim_version;
- evaluator and execution identity;
- preconditions and validation result;
- evidence set and evidence versions;
- criteria and analysis method;
- result rationale;
- unresolved issues;
- limitations and permitted conclusion;
- timestamp and reproducibility references.

Execution state, evidence availability, and evidence quality are separate fields. They must not be encoded by reusing proposition-assessment labels.

## 6. Structural validity before semantic evaluation

The future validator must validate record shape, required fields, types, enumerations, references, and dependency integrity before evaluating evidence or logic.

Malformed or incomplete records must produce a structural validation error or an explicit unresolved state. They must not pass because a missing field is interpreted as a favorable default. Nor should malformed input be mislabeled as empirical contradiction.

The exact error taxonomy and totality requirements remain open design items.

## 7. Lifecycle status

Lifecycle status is distinct from proposition assessment. Proposed values:

- DRAFT
- READY_FOR_REVIEW
- FROZEN
- SUPERSEDED
- WITHDRAWN

A claim may be FROZEN as a research object while its proposition assessment remains NOT_EVALUATED. Freezing a record preserves what is being tested; it does not endorse the claim.

## 8. Example: deliberately incomplete record

The following is illustrative only. It is not a real finding and must not be treated as an evaluated claim.

    claim_id: BTC-001-C1
    original_text: "[exact source wording to be inserted]"
    normalized_proposition: "[not yet operationalized]"
    scope:
      domain: Bitcoin network
      target_population: UNKNOWN
      time_interval: UNKNOWN
      conditions: UNKNOWN
    quantifier: UNSPECIFIED
    assumptions: []
    subclaim_ids: []
    status: DRAFT
    version: 0.1

This record is intentionally incomplete and therefore not eligible for evaluation.

## 9. Open design decisions

Before implementation, resolve:
- canonical serialization format;
- strict typing and schema-version migration;
- identifiers and immutable version references;
- source archival and digest policy;
- evidence quality representation;
- independence-group semantics;
- graph validation and cycle policy;
- structural error taxonomy;
- handling of partial and censored records.
