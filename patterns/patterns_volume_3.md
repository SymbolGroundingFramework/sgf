# Volume III — Evidence, Uncertainty, and Authority

*Pattern Card Library — volume 3 of 6*


This volume governs the transition from **what sources say** to **what the system may responsibly accept, act on, and explain**.

A source claim may be plausible, supported, disputed, ambiguous, or procedurally incomplete. Evidence may be strong but not yet institutionally accepted. An expert may be knowledgeable but lack authority to decide. A Finding may establish a position without authorizing a remedy. A Decision may authorize action while still requiring an explanation of its policy basis, time, and audience boundary.

The six patterns in this volume preserve those distinctions.

```text
P-13 Candidate, Ghost, and Gap
P-14 Evidence and Proof Trace
P-15 Conflict and Supersession
P-16 Authority Reference
P-17 Finding Record
P-18 Decision Record
```

> **A system becomes unsafe when it treats uncertainty as absence, evidence as conclusion, expertise as authority, or a conclusion as an action.**

***

## In this volume

- [P-13 — Candidate, Ghost, and Gap](#p-13--candidate-ghost-and-gap)
- [P-14 — Evidence and Proof Trace](#p-14--evidence-and-proof-trace)
- [P-15 — Conflict and Supersession](#p-15--conflict-and-supersession)
- [P-16 — Authority Reference](#p-16--authority-reference)
- [P-17 — Finding Record](#p-17--finding-record)
- [P-18 — Decision Record](#p-18--decision-record)

## P-13 — Candidate, Ghost, and Gap
### Give Uncertainty a Place to Live

#### Classification

```text
Family:
  Evidence, Uncertainty, and Authority

Pattern type:
  Uncertainty-preservation pattern

Primary transition protected:
  Ambiguous, missing, or incomplete material → explicit uncertainty state

Unauthorized transition refused:
  Insufficient information → guessed answer
```

### One-line purpose

Represent plausible alternatives, unresolved references, missing expected information, known absence, and semantic ambiguity as first-class system objects rather than forcing a clean answer.

### Trigger

Use this pattern when the system encounters:

```text
Ambiguous reference.

Competing interpretations.

Incomplete evidence.

Missing expected records.

Conflicting source values.

Uncertain term grounding.

Candidate identity resolution.

Unknown policy applicability.

No result from a source that should have contained a result.

A model output that presents alternatives but cannot justify selection.
```

### Problem

Systems often have storage for:

```text
True.

False.

Present.

Absent.

Accepted.

Rejected.
```

They lack durable structures for:

```text
Candidate.

Unknown.

Unresolved.

Insufficient evidence.

Potentially missing.

Not found in searched source.

Conflicting.

Not applicable.

Awaiting review.
```

When uncertainty has no model, the system tends to manufacture closure.

```text
Best match becomes the match.

Most likely meaning becomes the meaning.

No retrieved record becomes “does not exist.”

Missing evidence becomes evidence of absence.

A language model’s answer becomes a system conclusion.
```

### Why the simple model fails

A nullable field does not distinguish:

```text
Unknown.

Not collected.

Withheld.

Not applicable.

Not found.

Deleted.

Redacted.

Conflict unresolved.
```

A confidence score does not distinguish:

```text
Candidate identity.

Candidate grounding.

Weak evidence.

Ambiguous source language.

Model uncertainty.

Institutional non-acceptance.
```

The system needs a named uncertainty state with provenance and scope.

### Minimum semantic form

```text
UncertaintyRecord
  uncertainty_id
  uncertainty_kind
  target question, claim, term, identity, or expected record
  scope
  status
  candidate alternatives where applicable
  evidence basis
  review path
  time
```

Typical kinds:

```text
CANDIDATE_SET

AMBIGUOUS_REFERENCE

UNRESOLVED_GROUNDING

EVIDENCE_GAP

EXPECTED_RECORD_MISSING

CONFLICT_UNRESOLVED

IDENTITY_UNRESOLVED

POLICY_APPLICABILITY_UNCLEAR

NOT_FOUND_IN_SEARCH_SCOPE
```

### Canonical example

```text
Source:
  “Bob met Bill. He left.”

Uncertainty record:
  U-101

Kind:
  AMBIGUOUS_REFERENCE

Question:
  Who does “he” refer to?

Candidates:
  Bob
  Bill

Status:
  unresolved

Source span:
  “He left.”

Basis:
  Pronoun resolver v4.2 identified two plausible antecedents.
```

The correct system answer is not a guessed referent. It is:

```text
The source does not resolve whether “he” refers to Bob or Bill.
```

### What it preserves

```text
Unknown state.

Alternative candidates.

Uncertainty type.

Question scope.

Search or review boundary.

Evidence and method basis.

Temporal status.

Resolution path.

Difference between missing, absent, and unresolved.
```

### What it does not establish

This pattern does not establish:

```text
That any candidate is correct.

That a missing record proves absence.

That uncertainty justifies inaction or action.

That a user may see all alternatives.

That a model score is calibrated.

That a later resolution applies retroactively.
```

### Why it matters

A system that cannot preserve uncertainty will eventually overstate.

This is especially consequential when uncertainty affects:

```text
Identity.

Eligibility.

Coverage.

Fraud.

Safety.

Medical assessment.

Legal interpretation.

Security attribution.

Customer disclosure.
```

> **“Unknown” is not a system failure. An unmarked guess is.**

### Cost

```text
Additional data structures.

Review queues.

User-interface complexity.

Need for uncertainty-aware queries and projections.

Potential pressure from consumers who want a single answer.

Need for time-bounded search-scope documentation.
```

### When not to use

Do not create uncertainty objects for trivial incompleteness that does not affect interpretation, action, or explanation.

Do not preserve ambiguity after a governed process has clearly resolved it. Retain the historical uncertainty and record the resolution transition.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE uncertainty_record (
  uncertainty_id TEXT PRIMARY KEY,
  uncertainty_kind TEXT NOT NULL,
  target_resource_id TEXT,
  question_text TEXT,
  scope_description TEXT,
  uncertainty_status TEXT NOT NULL,
  basis_resource_id TEXT,
  created_at TEXT NOT NULL,
  resolved_at TEXT
);

CREATE TABLE uncertainty_candidate (
  candidate_id TEXT PRIMARY KEY,
  uncertainty_id TEXT NOT NULL REFERENCES uncertainty_record(uncertainty_id),
  candidate_resource_id TEXT,
  candidate_label TEXT,
  rank_value INTEGER,
  score_value REAL,
  candidate_status TEXT NOT NULL
);
```

#### Property graph

```cypher
(:Uncertainty {
  id: "U-101",
  kind: "AMBIGUOUS_REFERENCE",
  status: "unresolved",
  question: "Who does 'he' refer to?"
})
  -[:HAS_CANDIDATE {rank: 1, score: 0.55}]->
(:Entity {id: "bob"})

(:Uncertainty {id: "U-101"})
  -[:HAS_CANDIDATE {rank: 2, score: 0.45}]->
(:Entity {id: "bill"})
```

#### RDF / semantic graph

```turtle
:uncertainty101 a sgf:UncertaintyRecord ;
  sgf:uncertaintyKind sgf:AmbiguousReference ;
  sgf:uncertaintyStatus sgf:Unresolved ;
  sgf:questionText "Who does 'he' refer to?" ;
  sgf:hasCandidate :candidateBob, :candidateBill .

:candidateBob a sgf:UncertaintyCandidate ;
  sgf:candidateResource :bob ;
  sgf:scoreValue 0.55 .
```

#### TypeDB

```typeql
define
uncertainty-record sub entity,
  owns uncertainty-id,
  owns uncertainty-kind,
  owns uncertainty-status,
  owns question-text;

uncertainty-candidate sub relation,
  relates uncertainty,
  relates candidate,
  owns score-value,
  owns rank-value;
```

### Good-case query

```sql
SELECT
  u.uncertainty_id,
  u.uncertainty_kind,
  u.question_text,
  uc.candidate_label,
  uc.rank_value,
  uc.score_value,
  uc.candidate_status
FROM uncertainty_record u
LEFT JOIN uncertainty_candidate uc
  ON uc.uncertainty_id = u.uncertainty_id
WHERE u.uncertainty_id = 'U-101'
ORDER BY uc.rank_value;
```

### Guard

```text
Guard:
  No unresolved candidate may be used as an accepted identity,
  accepted grounding, Finding basis, or Decision basis without an
  explicit authorized resolution transition.
```

```sql
SELECT
  u.uncertainty_id,
  u.uncertainty_kind,
  dcu.use_type,
  dcu.resource_id
FROM uncertainty_record u
JOIN uncertainty_candidate uc
  ON uc.uncertainty_id = u.uncertainty_id
JOIN downstream_canonical_use dcu
  ON dcu.resource_id = uc.candidate_resource_id
WHERE u.uncertainty_status = 'unresolved'
  AND dcu.use_type IN (
    'accepted-identity',
    'accepted-grounding',
    'finding-basis',
    'decision-basis'
  );
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Create an unresolved candidate identity set for “J. Morgan.”
2. Use the highest-ranked candidate as the approving authority
   on a refund Decision.
3. Run the guard.
4. Expect a violation.
5. Either resolve identity through an authorized outcome or mark
   the Decision as pending review.
6. Run the guard again.
7. Expect zero violations.
```

### Round-trip test

```text
Out:    uncertainty_record P-13, its uncertainty_candidate rows, the
        unresolved reference, and the ghost for the missing delivery
        record — each with its unresolved status and its candidate set.
Back:   rehydration restores the unresolved reference and the ghost.
Result: incomplete claim
Lost:   the *ranking* of the candidate set. The candidates survive;
        the order in which they were scored does not, unless the
        scoring trace is itself stored. A round trip that returns an
        ordered list where an unordered candidate set existed has
        changed the claim.
```

### Provenance requirement

```text
Minimum:   uncertainty_id, uncertainty_kind, uncertainty_status,
           and the source span or reference the uncertainty arose from
Source:    the extractor's declared uncertainty type, or the review
           that opened the gap — never "the system"
Time:      recorded_at on the uncertainty record
Identity:  the candidate set must resolve to a canonical_id or to an
           explicitly unresolved reference
Absent ->  an unresolved reference degrades into a null, and a null is
           indistinguishable from an absent fact. That is the failure
           this pattern exists to prevent, so a missing uncertainty
           record is not a smaller record — it is the defect.
```

### Common failure modes

1. Highest-ranked candidate treated as the identity -> the approving
   authority is a guess -> the guard in this card returns the row
2. Ghost collapsed into "no record exists" -> known absence and
   missing data become the same thing -> the guard returns the row
3. Gap closed by inference rather than review -> a semantic
   ambiguity becomes a settled value with no source -> the guard
   returns the row

### Canonical objects

```text
Creates:   uncertainty_record, uncertainty_candidate, and the
           downstream_canonical_use rows this card's guard reads
Requires:  candidate identity sets and an authorized review outcome
           — neither may be created by this pattern
Touches:   synapse (as the object whose claim is unresolved), and the
           downstream use rows that are forbidden from consuming an
           unresolved record
```

### Walkthrough

#### Input

```text
Case note:
  “The caller said the product was damaged when it arrived,
  but the delivery record is missing.”
```

#### Pattern-based treatment

```text
1. Preserve source claim:
   Caller reported product damage on arrival.

2. Create EvidenceGap:
   expected delivery record is missing.

3. State search scope:
   carrier system queried from shipment date through current date.

4. Distinguish:
   “record not found in searched source”
   from
   “damage did not occur.”

5. Prevent automated denial based solely on absent delivery record.

6. Route to evidence review or request additional records.
```

### FAQ

#### Is “unknown” always safer than a probability?

No. Probabilities are useful when their meaning, calibration, source, and permitted use are explicit. The error is using a probability as if it were a resolved conclusion.

#### Can uncertainty expire?

The uncertainty record should preserve when it was created and what scope it covered. Its status may become resolved, superseded, or no-longer-relevant, but history should remain.

#### Is a negative search result a Gap?

Often. It should say exactly what was searched, when, under what access, and what was not found. “Not found in this source” is not “does not exist.”

### Related patterns

```text
Often paired with:
  P-09 Candidate Entity Resolution
  P-10 Dictionary Grounding
  P-14 Evidence and Proof Trace
  P-15 Conflict and Supersession

Required for safe output:
  P-24 Projection Fidelity Contract
  P-26 Qualified Rehydration
  P-30 Semantic CI and Guard Battery
```

***

## P-14 — Evidence and Proof Trace
### Make “How Do You Know?” Answerable

#### Classification

```text
Family:
  Evidence, Uncertainty, and Authority

Pattern type:
  Provenance and support pattern

Primary transition protected:
  Claim or conclusion → inspectable basis

Unauthorized transition refused:
  Confidence score or citation list → proof
```

### One-line purpose

Record the evidence, source basis, derivation, review, and policy context that support a claim, Finding, or Decision.

### Trigger

Use this pattern when a reader may ask:

```text
How do you know?

Which evidence supported this?

What source wording was used?

What evidence was excluded or contradicted?

Which rule or model produced this result?

Who reviewed it?

Which policy clause applies?

Why did the system act?
```

### Problem

A system displays:

```text
Manufacturing defect likely.
Confidence: 0.82.
```

The reader still cannot tell:

```text
What observation supports the conclusion.

What measurement supports it.

What source or model generated the claim.

What contradictory evidence exists.

Whether a human reviewer accepted it.

What policy made the result actionable.

Whether the evidence was current at the Decision time.
```

A score is an attribute. A proof trace is a structure.

### Why the simple model fails

A single `source_url`, `confidence`, or `evidence_count` field cannot preserve:

```text
Multiple evidence items.

Different support types.

Contradictory evidence.

Evidence strength or quality.

Derivation steps.

Model or rule versions.

Human review.

Policy basis.

Time of availability.

Source spans.

The difference between supporting a claim and authorizing a Decision.
```

### Minimum semantic form

```text
EvidenceItem
  evidence identity
  kind
  source or observation basis
  time
  quality or reliability metadata where relevant

SupportRelation
  evidence → claim / Finding / Decision
  support type
  scope
  status
  rationale

DerivationRecord
  inputs
  rule, model, or method
  output
  version
  time
  reviewer or authority where needed
```

Common support types:

```text
DIRECT_OBSERVATION

MEASUREMENT

DOCUMENTARY_RECORD

EXPERT_ASSESSMENT

POLICY_CLAUSE

DERIVED_INFERENCE

CORROBORATION

QUALIFICATION

CONTRADICTION
```

### Canonical example

```text
Finding:
  F-88
  Manufacturing defect likely

Evidence:
  E-01
    Technician observed scorch marks
    source span: technician report paragraph 4

  E-02
    Laboratory measured winding resistance at 0.4 ohm
    source: test record TR-17

  E-03
    Engineering review noted water exposure cannot be ruled out
    source: engineering report ER-9

Relations:
  E-01 SUPPORTS F-88
  E-02 SUPPORTS F-88
  E-03 QUALIFIES F-88

Review:
  Quality reviewer accepted F-88 under procedure Q-17.
```

### What it preserves

```text
Evidence identity.

Support type.

Source basis.

Derivation method.

Model and rule version.

Contradictory or qualifying evidence.

Review path.

Policy basis.

Time of evidence availability.

Path from Decision back to source material.
```

### What it does not establish

Evidence and Proof Trace does not establish:

```text
That evidence is sufficient.

That support proves truth.

That evidence is admissible for every purpose.

That a reviewer accepted the conclusion.

That a Decision is authorized.

That every audience may inspect every evidence item.
```

### Why it matters

Evidence is not merely an attachment. It is the bridge between:

```text
Source material
→ claim
→ assessment
→ Finding
→ Decision
→ explanation
```

Without the bridge, the system produces conclusions that cannot be defended, corrected, or meaningfully challenged.

### Cost

```text
Evidence modeling.

Source and derivation capture.

Potentially complex graph traversal.

Evidence lifecycle management.

Access controls.

Reviewer workflow.

Need to avoid treating quantity of evidence as quality of evidence.
```

### When not to use

Do not impose a full proof graph on trivial, stable facts with no realistic challenge path.

Use a lighter provenance record where the consequence is low.

The more a result can affect rights, money, safety, access, or trust, the more explicit the trace should be.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE evidence_item (
  evidence_id TEXT PRIMARY KEY,
  evidence_kind TEXT NOT NULL,
  source_resource_id TEXT,
  observed_at TEXT,
  recorded_at TEXT,
  quality_status TEXT,
  description TEXT
);

CREATE TABLE evidence_relation (
  evidence_relation_id TEXT PRIMARY KEY,
  evidence_id TEXT NOT NULL REFERENCES evidence_item(evidence_id),
  target_resource_id TEXT NOT NULL,
  relation_type TEXT NOT NULL,
  rationale TEXT,
  status TEXT NOT NULL
);

CREATE TABLE derivation_record (
  derivation_id TEXT PRIMARY KEY,
  output_resource_id TEXT NOT NULL,
  method_type TEXT NOT NULL,
  method_version TEXT,
  rule_reference TEXT,
  executed_at TEXT NOT NULL,
  reviewer_id TEXT
);

CREATE TABLE derivation_input (
  derivation_id TEXT NOT NULL REFERENCES derivation_record(derivation_id),
  input_resource_id TEXT NOT NULL,
  PRIMARY KEY (derivation_id, input_resource_id)
);
```

#### Property graph

```cypher
(:Evidence {
  id: "E-02",
  kind: "MEASUREMENT",
  description: "Winding resistance measured at 0.4 ohm"
})
  -[:SUPPORTS {
    rationale: "Outside expected tolerance range",
    status: "active"
  }]->
(:Finding {
  id: "F-88",
  conclusion: "Manufacturing defect likely"
})
```

#### RDF / semantic graph

```turtle
:evidence02 a sgf:EvidenceItem ;
  sgf:evidenceKind sgf:Measurement ;
  sgf:description "Winding resistance measured at 0.4 ohm" ;
  prov:wasDerivedFrom :testRecord17 .

:support02 a sgf:EvidenceRelation ;
  sgf:evidence :evidence02 ;
  sgf:target :finding88 ;
  sgf:relationType sgf:Supports ;
  sgf:rationale "Outside expected tolerance range" .
```

#### TypeDB

```typeql
define
evidence-item sub entity,
  owns evidence-id,
  owns evidence-kind,
  owns description;

evidence-support sub relation,
  relates evidence,
  relates supported-resource,
  owns relation-type,
  owns rationale;
```

### Good-case query

```sql
SELECT
  f.finding_id,
  f.conclusion_text,
  e.evidence_id,
  e.evidence_kind,
  e.description,
  er.relation_type,
  er.rationale
FROM finding f
JOIN evidence_relation er
  ON er.target_resource_id = f.finding_id
JOIN evidence_item e
  ON e.evidence_id = er.evidence_id
WHERE f.finding_id = 'F-88'
ORDER BY er.relation_type, e.evidence_id;
```

Expected result:

```text
F-88 | Manufacturing defect likely | E-01 | DIRECT_OBSERVATION | Scorch marks | SUPPORTS   | Physical damage pattern
F-88 | Manufacturing defect likely | E-02 | MEASUREMENT        | 0.4 ohm      | SUPPORTS   | Outside tolerance
F-88 | Manufacturing defect likely | E-03 | EXPERT_ASSESSMENT  | Water exposure possible | QUALIFIES | Alternative cause not excluded
```

### Guard

```text
Guard:
  A Finding or Decision that requires evidence under its active profile
  must have a non-empty, inspectable support path to source, measurement,
  observation, policy, or authorized derivation records.
```

```sql
SELECT f.finding_id
FROM finding f
JOIN semantic_profile p
  ON p.profile_id = f.profile_id
LEFT JOIN evidence_relation er
  ON er.target_resource_id = f.finding_id
 AND er.relation_type IN ('SUPPORTS', 'DIRECT_OBSERVATION', 'MEASUREMENT')
WHERE f.status = 'accepted'
GROUP BY f.finding_id
HAVING COUNT(er.evidence_relation_id) = 0;
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Create an accepted Finding with no evidence relations.
2. Run the guard.
3. Expect one violation.
4. Attach evidence items and support relations, or mark the Finding
   as not accepted.
5. Run the guard again.
6. Expect zero violations.
```

### Round-trip test

```text
Out:    proof_trace rows linking the accepted Finding to its evidence
        items and support relations, each with the relation that
        carries the support.
Back:   rehydration reconstructs which evidence supported which claim.
Result: same claim
Lost:   nothing — provided the trace is stored as relations rather
        than as a single serialized blob. A blob round-trips as a
        blob and the support structure is gone inside it.
```

### Provenance requirement

```text
Minimum:   a proof_trace row per accepted Finding, with at least one
           evidence item and one support relation
Source:    the extractor or reviewer that recorded the evidence; the
           Finding's author is not automatically its evidence
Time:      recorded_at on the trace, distinct from the Finding's own
           acceptance time — an accepted Finding whose trace is
           newer than the Finding is a finding revised after the fact
Identity:  every evidence item resolves to a source span or record
Absent ->  an accepted Finding with no trace is the exact failure this
           pattern exists to prevent. It does not degrade to "weakly
           supported"; it is unsupported and must not be accepted.
```

### Common failure modes

1. Evidence item attached but no support relation -> the Finding names
   a document without saying what it says -> the guard returns the row
2. Proof trace stored as one serialized blob -> support structure
   disappears inside the blob and cannot be queried -> the guard
   returns the row
3. Trace timestamp equal to the Finding's acceptance time -> a
   Finding appears to have been supported at the moment it was made,
   when the evidence arrived later -> the guard returns the row

### Canonical objects

```text
Creates:   proof_trace and its support relations
Requires:  evidence items, which must already exist as source-anchored
           records — this pattern does not create them
Touches:   Finding, whose accepted status depends on the trace existing
```

### Walkthrough

#### Input

```text
Technician report:
  “Visible scorch marks were observed near the heating element.”

Lab record:
  “Winding resistance measured at 0.4 ohm.”

Engineering note:
  “External water exposure remains possible.”
```

#### Pattern-based treatment

```text
1. Preserve three source-grounded claims.

2. Create EvidenceItems:
   technician observation,
   laboratory measurement,
   engineering assessment.

3. Attach SourceSpans or structured-record provenance.

4. Relate evidence:
   observation SUPPORTS defect hypothesis,
   measurement SUPPORTS defect hypothesis,
   engineering note QUALIFIES defect hypothesis.

5. Preserve any model or rule derivation separately.

6. Route the evidence bundle to an authorized reviewer.

7. Create an accepted Finding only after review under the active profile.

8. Make the output explanation show support and qualification,
   not merely a single confidence score.
```

### FAQ

#### Is evidence the same as provenance?

Not exactly. Provenance describes origin and processing history. Evidence describes what bears on a claim or conclusion. One record can serve both roles, but the semantic relation should be explicit.

#### Does more evidence always mean a stronger Finding?

No. Evidence varies in relevance, reliability, scope, and conflict. The pattern preserves the basis; it does not reduce judgment to counting.

#### Can model output be evidence?

It can be an evidence item or derivation input if the profile allows it, but it should include model identity, version, prompt or feature basis where feasible, method limitations, and standing restrictions.

#### Can a Decision cite policy but no evidence?

A Decision can cite policy, but consequential Decisions generally need both an evidentiary basis and a policy basis unless the action is purely procedural.

### Related patterns

```text
Requires:
  P-01 Canonical Synapse Card
  P-03 Source-Span Anchor
  P-07 Typed Beside Link

Often paired with:
  P-13 Candidate, Ghost, and Gap
  P-15 Conflict and Supersession
  P-16 Authority Reference
  P-17 Finding Record

Feeds:
  P-18 Decision Record
  P-27 Progressive Explanation Ladder
```

***

## P-15 — Conflict and Supersession
### Preserve Disagreement Without Overwriting History

#### Classification

```text
Family:
  Evidence, Uncertainty, and Authority

Pattern type:
  Conflict and revision pattern

Primary transition protected:
  Multiple incompatible claims → explicit conflict or governed replacement

Unauthorized transition refused:
  Later record → silent erasure of earlier record
```

### One-line purpose

Represent competing claims, incompatible evidence, revisions, and governed replacements without collapsing them into a single overwritten value.

### Trigger

Use this pattern when:

```text
Sources disagree.

A later record corrects an earlier record.

A new measurement changes interpretation.

A policy interpretation changes.

An appeal challenges a prior Finding.

A source retracts a statement.

A record is amended.

A model version produces a different output.

A fact is valid at different times under different conditions.
```

### Problem

A system receives:

```text
Technician report:
  “Damage likely caused by manufacturing defect.”

Engineering report:
  “Damage likely caused by water exposure.”

Later laboratory result:
  “Component fault is consistent with manufacturing defect.”

Appeal review:
  “Prior denial did not consider lab result.”
```

A weak system overwrites one cause with another.

A slightly stronger system stores several values but cannot tell:

```text
Which claims conflict.

Which one replaced another.

Which one was accepted at the time of the Decision.

Whether the earlier record remains historically relevant.

Whether a later claim corrects, qualifies, or merely competes with an earlier claim.
```

### Why the simple model fails

A mutable `current_value` field hides the semantic history.

```text
cause = manufacturing_defect
```

later becomes:

```text
cause = water_exposure
```

The system loses:

```text
The prior claim.

The reason for change.

The evidence that triggered change.

The authority that accepted change.

The time the change became effective.

Whether the new record actually superseded the old one.

Whether both remain plausible.
```

### Minimum semantic form

```text
ConflictSet or TypedLink
  competing claims
  conflict type
  scope
  status

SupersessionRecord
  prior resource
  successor resource
  relation reason
  authority
  effective time
  source basis
  status
```

Useful relation types include:

```text
CONTRADICTS

QUALIFIES

ALTERNATIVE_TO

CORRECTS

SUPERSEDES

RETRACTS

NARROWS

BROADENS
```

### Canonical example

```text
Claim C-1:
  Technician reported likely manufacturing defect.

Claim C-2:
  Engineering reported likely water exposure.

Conflict:
  C-1 ALTERNATIVE_TO C-2
  status: unresolved

Finding F-1:
  Prior Finding accepted water exposure as primary cause.

Laboratory evidence arrives.

Finding F-2:
  Manufacturing defect likely.

Supersession:
  F-2 SUPERSEDES F-1
  reason: newly reviewed laboratory evidence
  authority: quality appeals board
  effective_at: 2026-05-11
```

The earlier Finding remains in history. The successor governs current use within its scope.

### What it preserves

```text
Competing positions.

Conflict type.

Conflict scope.

Historical claims.

Supersession reason.

Authority.

Effective time.

Appeal path.

Difference between correction, qualification, and contradiction.

Current versus historical standing.
```

### What it does not establish

Conflict and Supersession does not establish:

```text
That the latest claim is correct.

That the superseding claim is universally applicable.

That a contradiction is logically absolute.

That a retraction proves the negation.

That a replacement automatically changes every past projection or Decision.
```

### Why it matters

Conflict is not dirt to be cleaned away. It is often the most important part of the record.

A system that overwrites disagreement cannot answer:

```text
Why did the Decision change?

What did the institution believe at the time?

Which evidence was newly available?

What remains contested?

What should the appeal reviewer see?

Which customer explanation applies to which period?
```

### Cost

```text
Additional relationship and lifecycle records.

Conflict-resolution workflow.

Current-state computation.

Temporal queries.

Potentially more complex UI.

Need to prevent cycle and scope errors in supersession chains.
```

### When not to use

Do not use formal conflict structures for harmless routine updates that have no semantic, institutional, or historical consequence.

Do not call every difference a contradiction. Some differences are:

```text
Different scope.

Different time.

Different measurement method.

Different confidence.

Different question.

Complementary observations.
```

Use the precise link type.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE conflict_record (
  conflict_id TEXT PRIMARY KEY,
  conflict_type TEXT NOT NULL,
  scope_description TEXT,
  conflict_status TEXT NOT NULL,
  created_at TEXT NOT NULL
);

CREATE TABLE conflict_member (
  conflict_id TEXT NOT NULL REFERENCES conflict_record(conflict_id),
  resource_id TEXT NOT NULL,
  member_position TEXT,
  PRIMARY KEY (conflict_id, resource_id)
);

CREATE TABLE supersession_record (
  supersession_id TEXT PRIMARY KEY,
  prior_resource_id TEXT NOT NULL,
  successor_resource_id TEXT NOT NULL,
  supersession_reason TEXT NOT NULL,
  authority_id TEXT,
  effective_at TEXT NOT NULL,
  basis_resource_id TEXT,
  status TEXT NOT NULL
);
```

#### Property graph

```cypher
(:Finding {id: "F-2"})
  -[:SUPERSEDES {
    reason: "New laboratory evidence reviewed on appeal",
    authorityId: "appeals-board-1",
    effectiveAt: "2026-05-11"
  }]->
(:Finding {id: "F-1"})
```

#### RDF / semantic graph

```turtle
:finding2 sgf:supersedes :finding1 .

:supersession22 a sgf:SupersessionRecord ;
  sgf:priorResource :finding1 ;
  sgf:successorResource :finding2 ;
  sgf:supersessionReason "New laboratory evidence reviewed on appeal" ;
  sgf:effectiveAt "2026-05-11"^^xsd:date ;
  sgf:authorizedBy :appealsBoard1 .
```

#### TypeDB

```typeql
define
supersession sub relation,
  relates prior,
  relates successor,
  relates authority,
  owns supersession-reason,
  owns effective-at,
  owns status;
```

### Good-case query

```sql
SELECT
  sr.prior_resource_id,
  sr.successor_resource_id,
  sr.supersession_reason,
  sr.authority_id,
  sr.effective_at,
  sr.status
FROM supersession_record sr
WHERE sr.prior_resource_id = 'F-1'
ORDER BY sr.effective_at;
```

### Guard

```text
Guard:
  Every active supersession must identify prior and successor resources,
  a reason, authority, effective time, and basis. Supersession chains
  must not contain cycles.
```

```sql
SELECT supersession_id
FROM supersession_record
WHERE prior_resource_id IS NULL
   OR successor_resource_id IS NULL
   OR supersession_reason IS NULL
   OR authority_id IS NULL
   OR effective_at IS NULL
   OR basis_resource_id IS NULL
   OR status <> 'active';
```

A second cycle check should recursively traverse successor-to-prior links and return zero cycles.

### Prove it can fire

```text
1. Create a supersession record from F-2 to F-1 without authority.
2. Run the completeness guard.
3. Expect one violation.
4. Add the authorized appeals board reference and basis evidence.
5. Run the guard again.
6. Expect zero violations.

Then:

1. Add F-1 as a successor of F-2.
2. Run the cycle guard.
3. Expect a violation.
4. Remove the invalid relation.
5. Confirm zero violations.
```

### Round-trip test

```text
Out:    the supersession chain, each link carrying prior, successor,
        reason, authority, effective_at, and basis.
Back:   rehydration walks successor-to-prior and reconstructs what was
        true at any date on the chain.
Result: same claim
Lost:   nothing, and that is the point of this card — the chain is the
        claim. A supersession that cannot be walked back cannot show
        what was believed before, which is the only reason to record
        it. This is the one card where the round trip is the whole
        test rather than a check on the side.
```

### Provenance requirement

```text
Minimum:   prior_resource_id, successor_resource_id,
           supersession_reason, authority_id, effective_at,
           basis_resource_id, and status — all seven, as the guard
           above enumerates
Source:    the authority named in authority_id, which must be a
           principal whose grant covers supersession
Time:      effective_at, the date the supersession took force — not the
           date the record was written, and these are routinely
           different
Identity:  both endpoints resolve to canonical ids
Absent ->  a supersession missing authority_id is not a supersession;
           it is a deletion wearing one, and the record it overwrote
           remains the live claim. A chain missing basis_resource_id
           cannot answer "on what evidence", which is the first
           question any reviewer asks.
```

### Common failure modes

1. Cycle introduced -> the chain has no starting point and no date
   resolves -> the cycle guard returns the row
2. effective_at set to the write date rather than the effective date
   -> a later correction appears to have been known earlier, which
   rewrites what was available when an earlier decision was made
   -> the guard returns the row
3. Successor marked active while the prior is also still active ->
   two live claims where one is intended -> the guard returns the row

### Canonical objects

```text
Creates:   supersession_record
Requires:   the prior and successor records, and an authority whose
           grant covers supersession — this pattern may reference an
           authority but may never mint one
Touches:   the prior record's status; the successor's
```

### Walkthrough

#### Input sequence

```text
April 10:
  Initial reviewer denies refund, citing water exposure.

April 14:
  Lab result indicates abnormal winding resistance.

April 19:
  Appeals reviewer reopens the case.

April 22:
  Appeals Finding accepts manufacturing defect as likely.

April 23:
  Refund approval issued.
```

#### Pattern-based treatment

```text
1. Preserve the original evidence, Finding, and Decision.

2. Preserve the lab result as new evidence with its own source,
   time, and support relation.

3. Preserve the appeals review as a new procedure and authority path.

4. Create a new Finding rather than editing the original Finding.

5. Create a supersession record:
   new Finding supersedes prior Finding for current claim disposition.

6. Create a new Decision rather than overwriting the denial.

7. Explain the change:
   the appeals review considered new laboratory evidence not used
   in the earlier Decision.
```

### FAQ

#### Does a superseded claim become false?

Not necessarily. It may be replaced for policy, scope, evidence, or time reasons. Supersession states current governance, not universal metaphysical falsity.

#### Can two Findings both remain active?

Yes, if they apply to different scopes, times, questions, or audiences. Do not force a total order where the domain does not support one.

#### Is a correction the same as a retraction?

No. A correction typically supplies a successor. A retraction withdraws a claim. Both should preserve prior history and reason.

### Related patterns

```text
Requires:
  P-07 Typed Beside Link
  P-19 Multi-Clock Time Anchor

Often paired with:
  P-14 Evidence and Proof Trace
  P-20 Correction and Supersession Row
  P-21 Retraction, Deletion, and Redaction Split

Feeds:
  P-17 Finding Record
  P-18 Decision Record
  P-27 Progressive Explanation Ladder
```

***

## P-16 — Authority Reference
### Record Who Has Standing to Accept, Decide, or Disclose

#### Classification

```text
Family:
  Evidence, Uncertainty, and Authority

Pattern type:
  Institutional standing pattern

Primary transition protected:
  Person, system, or body → scoped authority for a governed act

Unauthorized transition refused:
  Expertise, job title, or system role → blanket authority
```

### One-line purpose

Represent the mandate, scope, validity period, delegation, and basis that give an actor standing to accept a Finding, issue a Decision, approve a projection, or perform another governed action.

### Trigger

Use this pattern when the system must distinguish:

```text
Who said something.

Who knows something.

Who reviewed something.

Who is authorized to accept something.

Who is authorized to decide something.

Who may disclose something.

Who may override or appeal something.

Who delegated authority to whom.
```

### Problem

A record says:

```text
Approved by A. Rao.
```

That is insufficient.

A reviewer needs to know:

```text
Which A. Rao?

What authority did they hold?

For what action?

At what time?

Within what monetary, geographic, or case-type scope?

Was the authority delegated?

Was it active?

Could they approve but not deny?

Could they act only after a particular Finding?
```

### Why the simple model fails

A title, role, or boolean flag loses scope.

```text
is_authoritative = true

role = manager

approved_by = A. Rao
```

These fields cannot reliably answer:

```text
Authorized for which action?

Under which policy?

For which case type?

At what threshold?

During which effective period?

As primary authority or delegate?

With what limitations?

With what evidence of appointment?
```

Authority is not a personal property. It is a governed relation among actor, action, scope, policy, time, and sometimes delegation.

### Minimum semantic form

```text
AuthorityGrant
  authority_id
  actor
  permitted act
  scope
  policy or mandate basis
  effective interval
  delegation chain if any
  status
  issuer or granting body

AuthorityUse
  authority grant
  governed act
  target Finding / Decision / projection
  time
```

### Canonical example

```text
Authority grant:
  AG-42

Actor:
  A. Rao

Permitted act:
  APPROVE_REFUND

Scope:
  Consumer appliance warranty claims
  Amount under $5,000
  United States region
  Non-escalated cases

Mandate:
  Warranty Operations Delegation 2026-01

Effective:
  2026-01-01 through 2026-12-31

Status:
  active

Use:
  Decision D-11 invoked AG-42 on 2026-04-23.
```

### What it preserves

```text
Actor identity.

Permitted action.

Scope.

Effective time.

Delegation.

Granting body.

Mandate or policy basis.

Revocation status.

Authority use in a specific transition.
```

### What it does not establish

Authority Reference does not establish:

```text
That the actor’s conclusion is correct.

That the evidence is sufficient.

That policy conditions are met.

That the Decision is fair.

That disclosure is permitted for every audience.

That an authority grant remains active forever.
```

### Why it matters

Authority separates:

```text
A source claim
from
an institutional Finding

An expert opinion
from
a binding Decision

A review note
from
an authorized action

An internal record
from
a permitted external disclosure
```

Without this separation, systems often turn expertise or organizational hierarchy into unbounded system power.

### Cost

```text
Authority modeling.

Mandate and delegation management.

Time-sensitive validation.

Identity assurance.

Revocation handling.

Policy integration.

Potentially complex scope rules.
```

### When not to use

Do not model authority grants for informal, low-consequence collaboration where no formal acceptance, action, or disclosure depends on standing.

For consequential workflow, authority should be explicit.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE authority_grant (
  authority_grant_id TEXT PRIMARY KEY,
  actor_entity_id TEXT NOT NULL REFERENCES canonical_entity(entity_id),
  permitted_action TEXT NOT NULL,
  scope_description TEXT NOT NULL,
  mandate_resource_id TEXT,
  granted_by_entity_id TEXT,
  effective_from TEXT NOT NULL,
  effective_to TEXT,
  authority_status TEXT NOT NULL
);

CREATE TABLE authority_use (
  authority_use_id TEXT PRIMARY KEY,
  authority_grant_id TEXT NOT NULL REFERENCES authority_grant(authority_grant_id),
  governed_action TEXT NOT NULL,
  target_resource_id TEXT NOT NULL,
  used_at TEXT NOT NULL
);
```

#### Property graph

```cypher
(:CanonicalEntity {id: "person:a-rao"})
  <-[:GRANTED_TO]-
(:AuthorityGrant {
  id: "AG-42",
  action: "APPROVE_REFUND",
  scope: "Warranty claims below $5,000",
  effectiveFrom: "2026-01-01",
  effectiveTo: "2026-12-31",
  status: "active"
})
  -[:BASED_ON]->
(:Policy {id: "Warranty-Operations-Delegation-2026-01"})
```

#### RDF / semantic graph

```turtle
:authorityGrant42 a sgf:AuthorityGrant ;
  sgf:grantedTo :aRao ;
  sgf:permitsAction sgf:ApproveRefund ;
  sgf:scopeDescription "Consumer appliance warranty claims under $5,000" ;
  sgf:effectiveFrom "2026-01-01"^^xsd:date ;
  sgf:effectiveTo "2026-12-31"^^xsd:date ;
  sgf:authorityStatus sgf:Active ;
  sgf:basedOn :warrantyDelegation202601 .
```

#### TypeDB

```typeql
define
authority-grant sub relation,
  relates authority-holder,
  relates grantor,
  relates mandate,
  owns permitted-action,
  owns scope-description,
  owns effective-from,
  owns effective-to,
  owns authority-status;
```

### Good-case query

```sql
SELECT
  ag.authority_grant_id,
  e.entity_id AS authority_holder,
  ag.permitted_action,
  ag.scope_description,
  ag.effective_from,
  ag.effective_to,
  ag.authority_status
FROM authority_grant ag
JOIN canonical_entity e
  ON e.entity_id = ag.actor_entity_id
WHERE e.entity_id = 'person:a-rao'
  AND ag.authority_status = 'active';
```

### Guard

```text
Guard:
  Every accepted Finding, Decision, or governed projection must cite an
  authority grant that is active, in scope, and effective at the time
  of the act.
```

```sql
SELECT
  d.decision_id,
  d.decided_at,
  au.authority_grant_id
FROM decision d
LEFT JOIN authority_use au
  ON au.target_resource_id = d.decision_id
LEFT JOIN authority_grant ag
  ON ag.authority_grant_id = au.authority_grant_id
WHERE au.authority_use_id IS NULL
   OR ag.authority_status <> 'active'
   OR d.decided_at < ag.effective_from
   OR (ag.effective_to IS NOT NULL AND d.decided_at > ag.effective_to)
   OR ag.permitted_action <> d.decision_type;
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Create a refund Decision dated 2027-01-04.
2. Cite A. Rao’s authority grant that expired on 2026-12-31.
3. Run the guard.
4. Expect a violation.
5. Attach a valid renewed grant or route the Decision for correction.
6. Run the guard again.
7. Expect zero violations.
```

### Round-trip test

```text
Out:    the Decision, its authority_use row, and the authority_grant
        it cited including effective_from and effective_to.
Back:   rehydration answers "who was permitted to decide this, and
        when" by joining the two.
Result: same claim
Lost:   nothing — with one condition. If the grant row is projected
        as a current-state row rather than a dated one, the
        effective window is gone and the round trip returns "Rao had
        authority", which is the false answer this card exists to
        prevent. A grant that expired must not round-trip as held.
```

### Provenance requirement

```text
Minimum:   an authority_use row per Decision, and a resolvable
           authority_grant whose permitted_action covers the
           decision_type
Source:    the named principal, via the grant — never the role title
           alone, because a role outlives the person holding it
Time:      decided_at on the Decision, effective_from and effective_to
           on the grant, and the guard above requires decided_at to
           fall inside that window
Identity:  the grant resolves to a principal and an authority id
Absent ->  a Decision with no authority_use row is an action with no
           accountable principal. It does not degrade to "assumed
           authority"; it is an unattributed act, which is the single
           thing this family refuses.
```

### Common failure modes

1. Expired grant cited -> a Decision nobody was permitted to make
   -> the guard returns the row
2. Role cited without a principal -> the person who held the role is
   unrecoverable after they leave -> the guard returns the row
3. decided_at outside the grant window because decided_at was set to
   the write date rather than the decision date -> a Decision appears
   authorised during a period when it was not -> the guard returns the
   row

### Canonical objects

```text
Creates:   authority_use
Requires:  authority_grant, which must exist and be active for the
           action — this pattern may cite a grant and may never create
           or extend one
Touches:   Decision, whose validity depends on the grant window
```

### Walkthrough

#### Input

```text
Workflow event:
  “A. Rao approved refund of $7,500.”
```

#### Pattern-based treatment

```text
1. Resolve A. Rao’s canonical identity.

2. Retrieve authority grants effective at the event time.

3. Check action:
   APPROVE_REFUND.

4. Check scope:
   Does the grant permit $7,500?
   Does it apply to this claim type and geography?

5. If grant scope is under $5,000:
   preserve the approval claim but do not treat it as an authorized Decision.

6. Route for escalation or additional authority.

7. Record any final authorized Decision with the valid grant used.
```

### FAQ

#### Is authority the same as authentication?

No. Authentication answers “who performed the action?” Authority answers “were they permitted to perform this action in this scope at this time?”

#### Can a system hold authority?

Yes, where an organization delegates bounded automated authority. The grant should identify the system version, action scope, thresholds, monitoring requirements, and human override path.

#### Can a person be authoritative but wrong?

Absolutely. Authority gives standing to act; it does not guarantee correctness. Evidence, policy, appeal, and correction patterns remain necessary.

### Related patterns

```text
Requires:
  P-08 Canonical Identity and Alias
  P-19 Multi-Clock Time Anchor

Often paired with:
  P-14 Evidence and Proof Trace
  P-17 Finding Record
  P-18 Decision Record
  P-25 ProjectionContract

Guarded by:
  P-30 Semantic CI and Guard Battery
```

***

## P-17 — Finding Record
### Mark the Point Where the Institution Accepts a Position

#### Classification

```text
Family:
  Evidence, Uncertainty, and Authority

Pattern type:
  Institutional acceptance pattern

Primary transition protected:
  Claims and evidence → authorized institutional conclusion

Unauthorized transition refused:
  Evidence or model output → accepted conclusion
```

### One-line purpose

Represent an authorized institutional acceptance about a claim, condition, classification, or case record, separate from the raw source claims and separate from the action that may follow.

### Trigger

Use this pattern when the organization must explicitly record:

```text
What it accepts as likely, established, applicable, or not established.

A reviewed classification.

An investigative conclusion.

A diagnosis or assessment.

A risk determination.

A policy interpretation.

A case disposition premise.

A fact accepted for workflow purposes.

A conclusion that may later support one or more Decisions.
```

### Problem

A source claim, evidence item, model output, and reviewer note may all indicate a conclusion.

```text
Technician observed scorch marks.

Lab measured abnormal resistance.

Model score indicates defect likelihood.

Reviewer notes manufacturing defect likely.
```

Without a separate Finding, systems often treat the most recent or strongest-looking evidence as an accepted institutional position.

That makes it impossible to distinguish:

```text
What sources reported.

What evidence supports.

What a reviewer considered.

What the institution accepted.

What action was later taken.
```

### Why the simple model fails

A boolean field such as:

```text
defect_confirmed = true
```

cannot answer:

```text
Who accepted this?

On what basis?

Under which procedure?

At what time?

With what scope?

Was it a definitive determination or a workflow-limited finding?

What evidence qualified it?

Was it later superseded?
```

A Finding is not just a value. It is a governed acceptance event and record.

### Minimum semantic form

```text
Finding
  finding_id
  finding proposition or conclusion
  scope
  status
  profile
  evidence basis
  authority use
  accepted time
  validity interval where relevant
  qualifiers
  supersession state
```

### Canonical example

```text
Finding:
  F-88

Conclusion:
  Manufacturing defect likely.

Scope:
  Warranty claim WC-44, heating element failure.

Status:
  accepted

Evidence basis:
  Technician observation E-01.
  Laboratory measurement E-02.
  Engineering qualification E-03.

Authority:
  Quality reviewer A. Rao under procedure Q-17.

Accepted:
  2026-04-22.

Qualifier:
  External water exposure remains possible but not supported
  as the primary cause on the current record.
```

### What it preserves

```text
Institutional acceptance.

Scope.

Evidence basis.

Authority.

Profile and procedure.

Acceptance time.

Qualification.

Current status.

Supersession or appeal history.

Difference between source claim and accepted conclusion.
```

### What it does not establish

A Finding does not establish:

```text
A remedy.

A payment.

A denial.

A disclosure decision.

Universal truth outside its scope.

That all future evidence is irrelevant.

That every audience may see internal reasoning.
```

### Why it matters

The Finding is the boundary between epistemic material and institutional standing.

```text
Evidence says:
  Here is what supports or challenges a proposition.

Finding says:
  Under this authority, procedure, scope, and time,
  the institution accepts this position.
```

That boundary prevents evidence from silently becoming action.

### Cost

```text
Review workflow.

Authority validation.

Evidence linkage.

Finding status lifecycle.

Appeal and supersession handling.

Scope and qualifier modeling.

Potential reviewer training.
```

### When not to use

Do not create formal Findings for every low-consequence operational observation.

Use Findings where institutional acceptance affects workflow, rights, money, safety, compliance, policy, or a later Decision.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE finding (
  finding_id TEXT PRIMARY KEY,
  case_resource_id TEXT,
  conclusion_text TEXT NOT NULL,
  finding_type TEXT NOT NULL,
  finding_status TEXT NOT NULL,
  profile_id TEXT NOT NULL,
  accepted_at TEXT,
  valid_from TEXT,
  valid_to TEXT,
  qualifier_text TEXT
);

CREATE TABLE finding_basis (
  finding_id TEXT NOT NULL REFERENCES finding(finding_id),
  resource_id TEXT NOT NULL,
  basis_type TEXT NOT NULL,
  PRIMARY KEY (finding_id, resource_id)
);

CREATE TABLE finding_authority (
  finding_id TEXT PRIMARY KEY REFERENCES finding(finding_id),
  authority_grant_id TEXT NOT NULL REFERENCES authority_grant(authority_grant_id)
);
```

#### Property graph

```cypher
(:Finding {
  id: "F-88",
  type: "CAUSE_ASSESSMENT",
  conclusion: "Manufacturing defect likely",
  status: "accepted",
  acceptedAt: "2026-04-22",
  qualifier: "External water exposure remains possible but not primary on current evidence."
})
  -[:BASED_ON]->
(:Evidence {id: "E-02"})

(:Finding {id: "F-88"})
  -[:AUTHORIZED_BY]->
(:AuthorityGrant {id: "AG-42"})
```

#### RDF / semantic graph

```turtle
:finding88 a sgf:Finding ;
  sgf:findingType sgf:CauseAssessment ;
  sgf:conclusionText "Manufacturing defect likely" ;
  sgf:findingStatus sgf:Accepted ;
  sgf:acceptedAt "2026-04-22"^^xsd:date ;
  sgf:basedOn :evidence01, :evidence02, :evidence03 ;
  sgf:authorizedBy :authorityGrant42 .
```

#### TypeDB

```typeql
define
finding sub entity,
  owns finding-id,
  owns finding-type,
  owns conclusion-text,
  owns finding-status,
  owns accepted-at;

finding-basis sub relation,
  relates finding,
  relates basis-resource,
  owns basis-type;

finding-authorization sub relation,
  relates finding,
  relates authority-grant;
```

### Good-case query

```sql
SELECT
  f.finding_id,
  f.conclusion_text,
  f.finding_status,
  f.accepted_at,
  f.qualifier_text,
  ag.authority_grant_id,
  ag.permitted_action,
  fb.resource_id,
  fb.basis_type
FROM finding f
JOIN finding_authority fa
  ON fa.finding_id = f.finding_id
JOIN authority_grant ag
  ON ag.authority_grant_id = fa.authority_grant_id
LEFT JOIN finding_basis fb
  ON fb.finding_id = f.finding_id
WHERE f.finding_id = 'F-88';
```

### Guard

```text
Guard:
  An accepted Finding must have:
  - a defined scope,
  - evidence or rule basis required by profile,
  - an active authority grant,
  - acceptance time,
  - and no unresolved mandatory conflict that the profile requires
    to be addressed before acceptance.
```

```sql
SELECT f.finding_id
FROM finding f
LEFT JOIN finding_authority fa
  ON fa.finding_id = f.finding_id
LEFT JOIN authority_grant ag
  ON ag.authority_grant_id = fa.authority_grant_id
LEFT JOIN finding_basis fb
  ON fb.finding_id = f.finding_id
WHERE f.finding_status = 'accepted'
GROUP BY f.finding_id
HAVING
  f.case_resource_id IS NULL
  OR f.accepted_at IS NULL
  OR COUNT(fb.resource_id) = 0
  OR MAX(CASE
      WHEN ag.authority_status = 'active' THEN 1
      ELSE 0
    END) = 0;
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Create an accepted Finding without an authority grant.
2. Run the guard.
3. Expect one violation.
4. Attach a valid authority grant and evidence basis.
5. Run the guard again.
6. Expect zero violations.
```

### Round-trip test

```text
Out:    the Finding with its acceptance state, the authority grant that
        accepted it, and its evidence basis.
Back:   rehydration answers "who accepted this, on what basis, and
        when".
Result: same claim
Lost:   nothing. Note what does not travel: a Finding does not carry
        the authority to *act*, and a projection that returns the
        Finding and its grant together invites a reader to treat
        acceptance as permission. The round trip is faithful; the
        inference a reader draws from it is not, which is why the
        Decision card is a separate object rather than an attribute.
```

### Provenance requirement

```text
Minimum:   an accepted Finding must carry both an authority grant and
           an evidence basis — the guard above requires neither to be
           optional
Source:    the authority for acceptance and the extractor or reviewer
           for the evidence; these are different sources and one does
           not substitute for the other
Time:      accepted_at on the Finding, checked against the grant's
           window as in the Authority Reference card
Identity:  the accepted entity resolves to a canonical_id
Absent ->  a Finding with an authority grant but no evidence basis is
           an authorised opinion. The grant says who may accept; it
           does not say there was anything to accept. Missing either
           one is a different defect, and the guard names both.
```

### Common failure modes

1. Authority grant attached but no evidence basis -> an authorised
   opinion recorded as a Finding -> the guard returns the row
2. Evidence basis attached but no grant -> a finding nobody was
   entitled to accept -> the guard returns the row
3. Acceptance treated as permission to act -> the Finding is consumed
   by a Decision without that Decision carrying its own authority
   -> this card's guard does not catch it; the Decision card does

### Canonical objects

```text
Creates:   Finding
Requires:  authority_grant and a proof trace or evidence basis — both,
           and neither created here
Touches:   the accepted entity's state, which is a consequence of the
           Finding and not a field this pattern owns
```

### Walkthrough

#### Input

```text
Evidence:
  E-01 technician observed scorch marks.
  E-02 lab measured abnormal resistance.
  E-03 engineer notes water exposure remains possible.
```

#### Pattern-based treatment

```text
1. Preserve evidence items and relations.

2. Do not mark any raw claim as “the truth.”

3. Assign the evidence packet to an authorized quality reviewer.

4. The reviewer evaluates evidence under procedure Q-17.

5. Create Finding F-88:
   Manufacturing defect likely.

6. Preserve qualification:
   water exposure remains possible but is not accepted as primary
   cause on current evidence.

7. Use F-88 as a possible basis for a Decision—but do not
   automatically create the Decision.
```

### FAQ

#### Is a Finding the same as a fact?

No. A Finding is an institutional acceptance under scope, authority, evidence, procedure, and time. It may be revised, appealed, qualified, or superseded.

#### Can a Finding be probabilistic?

Yes. The conclusion can include qualified or likelihood language if the profile permits it. Avoid forcing nuanced assessments into a binary field.

#### Can a machine create a Finding?

Only if the organization has explicitly delegated that authority to a system under a profile, with bounded scope, evidence requirements, monitoring, and correction/appeal mechanisms.

### Related patterns

```text
Requires:
  P-14 Evidence and Proof Trace
  P-16 Authority Reference
  P-19 Multi-Clock Time Anchor

Often paired with:
  P-13 Candidate, Ghost, and Gap
  P-15 Conflict and Supersession
  P-20 Correction and Supersession Row

Feeds:
  P-18 Decision Record
  P-27 Progressive Explanation Ladder
```

***

## P-18 — Decision Record
### Separate What Was Accepted from What Was Done

#### Classification

```text
Family:
  Evidence, Uncertainty, and Authority

Pattern type:
  Governed action pattern

Primary transition protected:
  Finding, policy, and authority → institutional action

Unauthorized transition refused:
  Evidence or Finding → action without policy, authority, and time
```

### One-line purpose

Represent an authorized institutional action or determination as a distinct record with its own policy basis, authority, effective time, target, remedy, and explanation path.

### Trigger

Use this pattern when the system performs or records:

```text
Approval.

Denial.

Payment.

Refund.

Escalation.

Hold.

Release.

Eligibility determination.

Access grant or revocation.

Treatment action.

Compliance disposition.

Case closure.

Customer notification.

Enforcement action.
```

### Problem

A system has an accepted Finding:

```text
Manufacturing defect likely.
```

It then displays:

```text
Refund approved.
```

The transition is missing.

A reviewer cannot determine:

```text
Which policy clause authorized refund.

Who had authority.

Whether the claim was eligible.

When the Decision became effective.

What remedy was chosen.

Whether the Decision was provisional.

What customer explanation is allowed.

Whether an appeal remains available.
```

### Why the simple model fails

A status field such as:

```text
claim_status = approved
```

collapses several distinct questions.

```text
Approved for what?

Under which policy version?

On which Finding?

By whom?

At what time?

For which amount?

With which conditions?

Is this final, provisional, or pending execution?

What is the appeal route?
```

A Decision must be a first-class record because action has a different lifecycle from evidence and Findings.

### Minimum semantic form

```text
Decision
  decision_id
  decision type
  target case or resource
  disposition
  remedy or action payload
  policy basis
  Finding or evidence basis
  authority use
  effective time
  status
  conditions
  appeal or review path
  audience-specific explanation basis
```

### Canonical example

```text
Decision:
  D-11

Type:
  APPROVE_REFUND

Target:
  Warranty claim WC-44

Disposition:
  approved

Remedy:
  Refund $249.99 to original payment method

Basis:
  Finding F-88
  Warranty Policy clause 4.2
  Eligibility record E-19

Authority:
  AG-42, A. Rao

Effective:
  2026-04-23

Status:
  issued

Appeal:
  Customer may request review within 30 days.
```

### What it preserves

```text
Action identity.

Action type.

Target and scope.

Policy basis.

Finding and evidence basis.

Authority.

Effective time.

Remedy details.

Conditions.

Status lifecycle.

Appeal and review path.

Difference between Decision and execution.
```

### What it does not establish

A Decision Record does not establish:

```text
That the remedy has been executed.

That the underlying Finding is universally true.

That the Decision is irreversible.

That every audience may receive all basis material.

That a customer has received notice.

That a later correction has already been applied.
```

### Why it matters

The Decision Record preserves the moment where the system or institution turns accepted information into consequence.

```text
Finding:
  What the institution accepts.

Decision:
  What the institution does under policy and authority.
```

This distinction is essential for:

```text
Audit.

Appeal.

Workflow execution.

Customer explanation.

Correction.

Policy changes.

Historical reconstruction.

Access and disclosure control.
```

### Cost

```text
Decision workflow.

Policy version management.

Authority validation.

Remedy schema.

Execution integration.

Appeal handling.

Temporal status handling.

Projection contracts for external communication.
```

### When not to use

Do not create formal Decision records for ordinary internal suggestions or non-consequential recommendations.

Use them when a result changes rights, money, access, treatment, compliance status, case disposition, or a customer-facing commitment.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE decision (
  decision_id TEXT PRIMARY KEY,
  target_resource_id TEXT NOT NULL,
  decision_type TEXT NOT NULL,
  disposition TEXT NOT NULL,
  policy_resource_id TEXT,
  decision_status TEXT NOT NULL,
  decided_at TEXT NOT NULL,
  effective_at TEXT,
  remedy_description TEXT,
  conditions_text TEXT,
  appeal_path_text TEXT,
  profile_id TEXT NOT NULL
);

CREATE TABLE decision_basis (
  decision_id TEXT NOT NULL REFERENCES decision(decision_id),
  resource_id TEXT NOT NULL,
  basis_type TEXT NOT NULL,
  PRIMARY KEY (decision_id, resource_id)
);

CREATE TABLE decision_authority (
  decision_id TEXT PRIMARY KEY REFERENCES decision(decision_id),
  authority_grant_id TEXT NOT NULL REFERENCES authority_grant(authority_grant_id)
);
```

#### Property graph

```cypher
(:Decision {
  id: "D-11",
  type: "APPROVE_REFUND",
  disposition: "approved",
  remedy: "Refund $249.99 to original payment method",
  status: "issued",
  decidedAt: "2026-04-23",
  effectiveAt: "2026-04-23"
})
  -[:DECIDES_FOR]->
(:Case {id: "WC-44"})

(:Decision {id: "D-11"})
  -[:BASED_ON]->
(:Finding {id: "F-88"})

(:Decision {id: "D-11"})
  -[:UNDER_POLICY]->
(:PolicyClause {id: "Warranty-4.2"})
```

#### RDF / semantic graph

```turtle
:decision11 a sgf:Decision ;
  sgf:decisionType sgf:ApproveRefund ;
  sgf:target :warrantyClaim44 ;
  sgf:disposition sgf:Approved ;
  sgf:remedyDescription "Refund $249.99 to original payment method" ;
  sgf:basedOn :finding88, :eligibilityRecord19 ;
  sgf:underPolicy :warrantyClause42 ;
  sgf:authorizedBy :authorityGrant42 ;
  sgf:decidedAt "2026-04-23"^^xsd:date ;
  sgf:decisionStatus sgf:Issued .
```

#### TypeDB

```typeql
define
decision sub entity,
  owns decision-id,
  owns decision-type,
  owns disposition,
  owns decision-status,
  owns decided-at,
  owns remedy-description;

decision-basis sub relation,
  relates decision,
  relates basis-resource,
  owns basis-type;

decision-authorization sub relation,
  relates decision,
  relates authority-grant;
```

### Good-case query

```sql
SELECT
  d.decision_id,
  d.decision_type,
  d.disposition,
  d.remedy_description,
  d.decided_at,
  d.effective_at,
  d.decision_status,
  db.resource_id AS basis_resource,
  db.basis_type,
  da.authority_grant_id
FROM decision d
LEFT JOIN decision_basis db
  ON db.decision_id = d.decision_id
LEFT JOIN decision_authority da
  ON da.decision_id = d.decision_id
WHERE d.decision_id = 'D-11';
```

### Guard

```text
Guard:
  Every issued Decision must have:
  - a target,
  - an allowed decision type under the active profile,
  - policy basis,
  - required Finding or evidence basis,
  - valid authority,
  - decision time,
  - and a declared remedy or disposition.
```

```sql
SELECT d.decision_id
FROM decision d
LEFT JOIN decision_authority da
  ON da.decision_id = d.decision_id
LEFT JOIN decision_basis db
  ON db.decision_id = d.decision_id
WHERE d.decision_status = 'issued'
GROUP BY d.decision_id
HAVING
  d.target_resource_id IS NULL
  OR d.decision_type IS NULL
  OR d.policy_resource_id IS NULL
  OR d.decided_at IS NULL
  OR d.disposition IS NULL
  OR COUNT(da.authority_grant_id) = 0
  OR COUNT(db.resource_id) = 0;
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Create an issued APPROVE_REFUND Decision with a Finding basis
   but no policy clause.

2. Run the guard.

3. Expect one violation.

4. Attach the applicable policy clause and validate the authority
   grant and effective time.

5. Run the guard again.

6. Expect zero violations.
```

### Round-trip test

```text
Out:    the Decision, its Finding basis, the policy clause it invoked,
        and the authority grant valid at decided_at.
Back:   rehydration reconstructs a complete account of the act: what
        was found, under which rule, by whom, and when.
Result: same claim
Lost:   nothing in the ledger. In a projection, this is the card most
        likely to lose the policy clause — a clause is a span in a
        document, and spans are the first thing a graph drops. A
        projection that returns the Decision and its authority without
        its clause has produced an act with no stated reason, which
        reads as an arbitrary act. The reverse projection must declare
        that loss.
```

### Provenance requirement

```text
Minimum:   decision_type, decided_at, a Finding basis, a policy
           clause reference, and a valid authority grant — all five
Source:    the policy clause carries its own source document and span;
           the authority carries its grant; the Finding carries its
           own author. Three sources, never collapsed into one.
Time:      decided_at, inside the grant window, and the policy clause
           must be in force at decided_at — a clause issued later
           cannot justify an earlier decision
Identity:  decision_type resolves to the closed act list; the Finding
           and the clause each resolve to their own objects
Absent ->  a Decision without a policy clause is an act with no stated
           reason. It does not become a discretionary act by default;
           it becomes an unexplained one, which is what an authority
           grant cannot repair.
```

### Common failure modes

1. Decision issued with a Finding basis but no policy clause -> an
   act with no stated reason -> the guard returns the row
2. Policy clause attached but out of force at decided_at -> a later
   rule applied retroactively -> the guard returns the row
3. Decision projected without its clause into a graph -> the act
   appears arbitrary to every downstream reader -> the guard returns
   the row

### Canonical objects

```text
Creates:   Decision
Requires:  an accepted Finding, a policy clause in force, and an
           authority grant covering the action — all three must exist
           first; this pattern mints none of them
Touches:   the Finding, whose support status is not altered by being
           acted upon; and the action record the Decision authorises
```

### Walkthrough

#### Input state

```text
Accepted Finding:
  F-88 — Manufacturing defect likely.

Policy:
  Warranty clause 4.2 covers qualifying manufacturing defects.

Authority:
  A. Rao may approve refunds up to $5,000.

Claim:
  WC-44 requests refund of $249.99.
```

#### Pattern-based treatment

```text
1. Confirm F-88 is accepted and current for WC-44.

2. Confirm policy clause 4.2 was active at the decision time.

3. Confirm eligibility and remedy conditions.

4. Confirm A. Rao’s authority grant applies to:
   claim type,
   amount,
   region,
   time.

5. Create D-11:
   APPROVE_REFUND.

6. Attach:
   Finding basis,
   policy basis,
   authority use,
   remedy,
   appeal path,
   effective time.

7. Send customer output only through a ProjectionContract that
   determines which explanation, policy citation, evidence details,
   and internal material may be disclosed.
```

### FAQ

#### Is execution part of the Decision?

No. A Decision authorizes or directs an action. Execution—such as issuing a payment, changing an account, or sending a notice—should have its own operational record and receipt.

#### Can a Decision be automated?

Yes, if the organization delegates bounded automated authority under a profile. The system identity, version, rule basis, monitoring, exception routing, and appeal/correction path must be explicit.

#### Can one Finding support multiple Decisions?

Yes. A Finding may support a refund, a safety recall, and a supplier escalation, each with different authority, policy, and audience rules.

#### Can a Decision be revised?

Yes. Preserve the original Decision, correction or supersession path, authority, effective time, and any downstream execution impact.

### Related patterns

```text
Requires:
  P-14 Evidence and Proof Trace
  P-16 Authority Reference
  P-17 Finding Record
  P-19 Multi-Clock Time Anchor

Often paired with:
  P-15 Conflict and Supersession
  P-20 Correction and Supersession Row
  P-22 Transition Receipt
  P-25 ProjectionContract
  P-27 Progressive Explanation Ladder
```

***

## Volume III integration walkthrough
### From Uncertain Claim to Accountable Decision

This walkthrough connects all six patterns.

#### Source packet

```text
Customer email:
  “J. Morgan approved my refund because the blender failed
  after a flood in the lower storage room.”

Technician report:
  “Scorch marks observed near the heating element.”

Laboratory record:
  “Winding resistance: 0.4 ohm.”

Engineering note:
  “Water exposure cannot be excluded.”
```

### Step 1 — Preserve uncertainty

```text
J. Morgan:
  unresolved identity candidate set.

Flood:
  candidate policy grounding.

Delivery and exposure history:
  potentially incomplete evidence.
```

The system does not yet say that a valid approver approved anything, that policy-defined flood occurred, or that a refund is due.

### Step 2 — Build the evidence trace

```text
E-01:
  customer email reports an approval claim.

E-02:
  technician observation of scorch marks.

E-03:
  laboratory resistance measurement.

E-04:
  engineering qualification about water exposure.
```

Relations:

```text
E-02 SUPPORTS manufacturing-defect hypothesis.

E-03 SUPPORTS manufacturing-defect hypothesis.

E-04 QUALIFIES manufacturing-defect hypothesis.

E-01 reports a prior approval claim but does not itself establish
a valid Decision.
```

### Step 3 — Preserve conflict

```text
Hypothesis A:
  manufacturing defect.

Hypothesis B:
  water exposure.

Status:
  competing and not yet resolved.
```

The system must not collapse the conflict simply because one source is more recent or more confident.

### Step 4 — Validate authority

```text
J. Morgan:
  unresolved identity.

Therefore:
  prior approval cannot yet be treated as an authorized Decision.
```

The system searches workflow records or signed approvals for a valid authority basis.

### Step 5 — Create a Finding

An authorized quality reviewer examines the evidence under the active profile.

```text
Finding F-88:
  Manufacturing defect likely.

Qualification:
  Water exposure remains possible but is not accepted as the
  primary cause on the evidence currently available.

Authority:
  Quality reviewer grant AG-42.

Time:
  2026-04-22.
```

### Step 6 — Create a Decision

A valid refund authority evaluates the Finding, policy, eligibility, amount, and scope.

```text
Decision D-11:
  Approve refund of $249.99.

Basis:
  F-88 + warranty clause 4.2 + eligibility record.

Authority:
  A. Rao’s active grant.

Effective:
  2026-04-23.
```

### Step 7 — Explain without overstating

A customer explanation can say:

> “Your refund was approved under warranty clause 4.2 after review found the available evidence supported a likely manufacturing defect. You may request a review within 30 days.”

It should not say:

```text
“The blender definitely failed because of a manufacturing defect”
```

unless the canonical Finding and permitted projection actually support that stronger language.

> **Evidence supports. Authority accepts. Policy permits. A Decision acts.**
---

*Part of [Knowledge Graph Design Patterns](README.md).*
