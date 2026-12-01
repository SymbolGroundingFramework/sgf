# Volume V — Projection and Explanation

*Pattern Card Library — volume 5 of 6*


This volume governs the transition from canonical semantic material to the views, graph edges, search results, APIs, reports, workflow payloads, model contexts, and explanations that people and systems actually consume.

A projection is useful precisely because it simplifies.

```text
A property graph may need a fast direct edge.

A dashboard may need one status and one reason.

A workflow may need an action payload.

A customer may need a concise explanation.

An AI system may need a bounded evidence context.

An auditor may need source-level rehydration.
```

Simplification becomes dangerous when the projection forgets what it omitted, strengthens what it inherited, or is mistaken for the canonical record.

> **A projection may reduce complexity. It must not increase semantic standing.**

This volume covers:

```text
P-23 Convenience Relation Projection
P-24 Projection Fidelity Contract
P-25 ProjectionContract
P-26 Qualified Rehydration
P-27 Progressive Explanation Ladder
```

***

## In this volume

- [P-23 — Convenience Relation Projection](#p-23--convenience-relation-projection)
- [P-24 — Projection Fidelity Contract](#p-24--projection-fidelity-contract)
- [P-25 — ProjectionContract](#p-25--projectioncontract)
- [P-26 — Qualified Rehydration](#p-26--qualified-rehydration)
- [P-27 — Progressive Explanation Ladder](#p-27--progressive-explanation-ladder)

## P-23 — Convenience Relation Projection
### Materialize Useful Edges Without Replacing the Record

#### Classification

```text
Family:
  Projection and Explanation

Pattern type:
  Serving-layer projection pattern

Primary transition protected:
  Canonical claim, Finding, or Decision → efficient graph relation

Unauthorized transition refused:
  Convenience edge → canonical truth
```

### One-line purpose

Create a fast, readable serving relation from a richer canonical record while retaining a traceable path back to the claim, Finding, Decision, evidence, authority, and source basis that justify it.

### Trigger

Use this pattern when a consumer needs:

```text
Fast graph traversal.

Simple relationship visualization.

Search indexing.

Dashboard labels.

Recommendation features.

Workflow joins.

Read-optimized APIs.

Graph-algorithm input.

Vector or retrieval metadata.

A relation that would be expensive to reconstruct from canonical structure.
```

### Problem

The canonical record may contain:

```text
Source-grounded claims.

Nested belief or reporting structure.

Candidate grounding.

Evidence.

Conflict.

Authority.

Finding.

Decision.

Time.

Projection rules.
```

A graph consumer may need a direct traversal:

```text
Damage ──HAS_ACCEPTED_CAUSE──► Manufacturing Defect
```

If the consumer traverses every canonical object each time, the graph may be slow or difficult to use.

If the system stores only the direct edge, it loses the reason the edge is allowed to exist.

### Why the simple model fails

A bare graph edge looks like an independent assertion.

```text
(:Damage)-[:CAUSED_BY]->(:ManufacturingDefect)
```

It hides whether the edge derives from:

```text
A source allegation.

A model prediction.

A candidate grounding.

An accepted Finding.

A Decision.

A policy rule.

A direct observation.

An outdated or superseded record.
```

The edge may be convenient. It must not become semantically self-authorizing.

### Minimum semantic form

```text
ProjectionRelation
  projection relation identity
  edge type
  source endpoint
  target endpoint
  projection contract
  canonical basis resource(s)
  derivation or receipt
  status
  generated time
  validity interval where needed
```

The relation may be physically materialized as a direct edge, but the basis must remain recoverable.

### Canonical example

```text
Canonical Finding:
  F-88

Conclusion:
  Manufacturing defect likely caused damage.

Scope:
  Warranty claim WC-44.

Authority:
  Quality reviewer under Q-17.

Projection:
  ClaimsGraph-v3.

Convenience edge:
  Damage-42 ──HAS_ACCEPTED_CAUSE──► ManufacturingDefect

Metadata:
  projection_id: ClaimsGraph-v3
  basis_finding: F-88
  generated_by_receipt: TR-2026-04-22-17
  status: active
```

The relation says `HAS_ACCEPTED_CAUSE`, not simply `CAUSED_BY`, because the serving edge reflects institutional standing rather than universal causal truth.

### What it preserves

```text
Efficient traversal.

Projection identity.

Canonical basis.

Derivation receipt.

Status.

Time.

Rehydration path.

Difference between projected relation and canonical source material.
```

### What it does not establish

A Convenience Relation Projection does not establish:

```text
Universal truth.

Source-level wording.

Independence from the canonical basis.

That the relation is valid outside the profile or scope that produced it.

That the edge remains current after its basis is superseded.

That every consumer may access the edge.
```

### Why it matters

The pattern gives teams a practical answer to a common false choice.

```text
Option A:
  Preserve rich canonical semantics but make graph use painful.

Option B:
  Flatten everything into direct edges and lose accountability.
```

The pattern enables both:

```text
Canonical richness for accountability.

Simplified relations for performance and usability.
```

> **The serving graph can be simple as long as it is not sovereign.**

### Cost

```text
Projection pipeline.

Basis tracking.

Invalidation and refresh.

Staleness handling.

More storage.

Need to prevent direct edits to projected relations.

Potential confusion between projected and canonical edges.
```

### When not to use

Do not materialize convenience edges when direct canonical traversal is already simple and performant.

Do not create an edge that cannot name its projection contract and canonical basis.

Do not expose a convenience relation as a direct fact when its basis is only candidate, reported, or otherwise qualified.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE projected_relation (
  projected_relation_id TEXT PRIMARY KEY,
  projection_id TEXT NOT NULL,
  source_resource_id TEXT NOT NULL,
  target_resource_id TEXT NOT NULL,
  relation_type TEXT NOT NULL,
  basis_resource_id TEXT NOT NULL,
  transition_receipt_id TEXT,
  relation_status TEXT NOT NULL,
  generated_at TEXT NOT NULL,
  valid_from TEXT,
  valid_to TEXT
);
```

#### Property graph

```cypher
(:Damage {id: "damage-42"})
  -[:HAS_ACCEPTED_CAUSE {
    projectedRelationId: "PR-88",
    projectionId: "ClaimsGraph-v3",
    basisFindingId: "F-88",
    receiptId: "TR-2026-04-22-17",
    status: "active",
    generatedAt: "2026-04-22T15:21:00-05:00"
  }]->
(:Concept {id: "manufacturing-defect"})
```

#### RDF / semantic graph

```turtle
:projectedRelation88 a sgf:ProjectedRelation ;
  sgf:projection :claimsGraphV3 ;
  sgf:source :damage42 ;
  sgf:target :manufacturingDefect ;
  sgf:relationType sgf:HasAcceptedCause ;
  sgf:basedOn :finding88 ;
  sgf:generatedBy :receipt17 ;
  sgf:relationStatus sgf:Active .
```

#### TypeDB

```typeql
define
projected-relation sub relation,
  relates projected-source,
  relates projected-target,
  relates basis-resource,
  relates projection-contract,
  owns relation-type,
  owns relation-status,
  owns generated-at;
```

### Good-case query

```sql
SELECT
  pr.source_resource_id,
  pr.relation_type,
  pr.target_resource_id,
  pr.projection_id,
  pr.basis_resource_id,
  pr.transition_receipt_id,
  pr.relation_status
FROM projected_relation pr
WHERE pr.source_resource_id = 'damage-42'
  AND pr.relation_status = 'active';
```

Expected result:

```text
damage-42 | HAS_ACCEPTED_CAUSE | manufacturing-defect |
ClaimsGraph-v3 | F-88 | TR-2026-04-22-17 | active
```

### Guard

```text
Guard:
  Every consequential projected relation must name an active projection
  contract, a canonical basis resource, and a successful transition receipt.
  It must be invalidated or refreshed when its basis is superseded,
  retracted, deleted, or no longer valid.
```

```sql
SELECT pr.projected_relation_id
FROM projected_relation pr
LEFT JOIN projection_contract pc
  ON pc.projection_id = pr.projection_id
LEFT JOIN transition_receipt tr
  ON tr.receipt_id = pr.transition_receipt_id
LEFT JOIN resource_status rs
  ON rs.resource_id = pr.basis_resource_id
WHERE pc.projection_id IS NULL
   OR tr.receipt_status <> 'succeeded'
   OR rs.current_status IN ('superseded', 'retracted', 'deleted')
   OR pr.basis_resource_id IS NULL;
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Materialize HAS_ACCEPTED_CAUSE from Finding F-88.

2. Supersede F-88 with F-99.

3. Leave the projected edge active.

4. Run the guard.

5. Expect a violation.

6. Invalidate the edge or regenerate it from the current basis.

7. Run the guard again.

8. Expect zero violations.
```

### Round-trip test

```text
Out:    the projected_relation row — endpoints, relation_type, projection_id,
        basis_resource_id, transition_receipt_id, status, generated_at, and
        validity interval.
Back:   rehydration expands the edge back to the Finding, the evidence and
        authority under it, and the source behind those.
Result: same claim
Lost:   nothing in the ledger. The condition is that relation_type travels
        with its qualifier and basis_resource_id names the Finding rather
        than the endpoints. Project HAS_ACCEPTED_CAUSE as CAUSED_BY and the
        rehydrated store holds a claim about the world that no reviewer
        accepted; point the basis at Damage-42 instead of F-88 and the
        edge explains itself by its own endpoints, which is the
        self-authorizing edge this card opens by refusing. Leave the
        validity interval off as well and a superseded Finding's edge
        keeps reading as current standing until something asks.
```

### Provenance requirement

```text
Minimum:   projection_id, relation_type, basis_resource_id, and a
           transition_receipt_id — an active contract, a canonical basis,
           and a successful receipt, which are the three the guard above
           names
Source:    the projection contract that admits the edge type, and the
           transition that generated it. The Finding is the basis and the
           source behind the Finding is the evidence; an edge whose only
           named source is another edge has no source at all
Time:      generated_at, plus valid_from and valid_to wherever the basis
           is scoped to a period. A convenience edge with no interval is
           current until a guard asks it a question
Identity:  both endpoints and the basis resolve to canonical ids. An
           endpoint that is a projected label rather than a canonical id
           is how a serving edge starts addressing things that do not
           exist
Absent ->  a projected relation with no basis degrades into an assertion
           the ledger never made. It does not degrade into a plausible
           relationship or a pending one; it is an edge whose only support
           is that two nodes were adjacent in a graph, and the
           projection becomes the sole home of it — which makes it
           unrecoverable and unfalsifiable at the same time.
```

### Common failure modes

1. Basis superseded by a later Finding and the edge left active -> the
   graph reports a position the institution has withdrawn, and the
   consumer has no way to know it is stale -> the guard in this card
   returns the row
2. Edge materialized with no transition_receipt_id -> the edge exists
   with no process that produced it and no profile that admitted it
   -> the guard in this card returns the row
3. Edge materialized under a projection_id with no active contract -> a
   serving graph carrying edge types no profile permits -> the guard in
   this card returns the row
4. Basis a candidate identity or a reported claim rather than an accepted
   Finding -> the edge reads as accepted institutional standing, and the
   basis is alive, so the check finds nothing wrong -> the guard in this
   card returns no row at all, which is the failure that looks like
   success

### Canonical objects

```text
Creates:   projected_relation
Requires:  an active projection_contract and a canonical basis resource
           that already exists; this pattern materializes an edge and may
           never create a Finding, an entity, or a contract
Touches:   the endpoints, by reference; and the basis resource's standing,
           which it reads to decide invalidation and never sets itself
```

### Walkthrough

#### Canonical state

```text
Finding F-88:
  Manufacturing defect likely caused damage.

Status:
  accepted.

Authority:
  valid.

Projection:
  ClaimsGraph-v3 permits accepted causal relations.
```

#### Projection process

```text
1. Select eligible accepted Findings under ClaimsGraph-v3.

2. Confirm F-88 is active and within projection scope.

3. Generate:
   Damage-42 ──HAS_ACCEPTED_CAUSE──► ManufacturingDefect.

4. Store:
   projection ID,
   basis Finding,
   receipt,
   generation time,
   validity.

5. Let graph consumers traverse the edge.

6. When F-88 is superseded:
   invalidate or rebuild the edge.
```

### FAQ

#### Why not just query the Finding directly?

For low-volume or rich-review views, direct canonical queries may be ideal. Materialize a convenience edge when it improves performance, product usability, or graph algorithms enough to justify the projection discipline.

#### Can a convenience relation be used for machine learning?

Yes, provided training and feature pipelines record projection contract, basis, date, and standing. Do not treat projected labels as ground truth without understanding what they encode.

#### Can an edge represent a source claim rather than a Finding?

Yes, but name the relation honestly.

```text
REPORTED_CAUSE

CANDIDATE_CAUSE

MODEL_SUGGESTED_CAUSE
```

Do not use `CAUSED_BY` when the canonical basis is only a report or candidate.

### Related patterns

```text
Requires:
  P-17 Finding Record or another named canonical basis
  P-24 Projection Fidelity Contract
  P-22 Transition Receipt

Often paired with:
  P-19 Multi-Clock Time Anchor
  P-20 Correction and Supersession Row
  P-28 Canonical Semantic Store
```

***

## P-24 — Projection Fidelity Contract
### Declare What the Projection Keeps, Loses, and Can Restore

#### Classification

```text
Family:
  Projection and Explanation

Pattern type:
  Projection-governance pattern

Primary transition protected:
  Canonical semantic record → derived view

Unauthorized transition refused:
  Derived view → assumed complete, canonical, or stronger record
```

### One-line purpose

Specify the source basis, preservation requirements, declared loss, validation rules, refresh behavior, and rehydration path for every consequential projection.

### Trigger

Use this pattern when producing a:

```text
Property graph.

RDF export.

Search index.

Dashboard.

API response.

Data warehouse table.

Feature store.

Vector index.

LLM context.

Workflow payload.

Customer explanation.

Partner feed.

Audit report.

CSV or document export.
```

### Problem

A projection almost always omits or transforms something.

```text
A graph omits source spans.

A dashboard omits conflict.

A workflow payload omits evidence.

A customer letter omits internal notes.

A search index omits authority.

A vector store chunks documents and loses document structure.

A summary omits modality and attribution.

An API converts an interval into one date.
```

Omission can be correct. The defect begins when the projection does not declare what it preserved, what it lost, and how a reader can recover canonical basis.

### Why the simple model fails

A view definition or ETL job rarely captures semantic commitments explicitly.

```text
SELECT case_id, status, cause
FROM claims;
```

This query may omit:

```text
Whether cause is reported, inferred, accepted, or decided.

Which Finding supports it.

Which evidence qualifies it.

Which policy version applies.

Whether the status is current or historical.

What data was withheld.

Which audience may consume the result.
```

A derived table can look authoritative even when it is only a partial serving view.

### Minimum semantic form

```text
ProjectionFidelityContract
  projection identity
  canonical source scope
  intended purpose
  required preserved distinctions
  declared loss
  transformation rules
  validation rules
  rehydration path
  refresh and invalidation policy
  status
  authority
```

### Canonical example

```text
Projection:
  CustomerRefundExplanation-v2

Source:
  Decision D-11
  Finding F-88
  policy clause 4.2
  approved customer-disclosure fields

Preserves:
  Decision disposition.
  Effective date.
  Authorized reason.
  Appeal path.
  Qualification level appropriate to customer view.

Declares loss:
  Internal engineering notes.
  Third-party personal information.
  Candidate identity alternatives.
  Draft reviewer comments.
  Full evidence trace.

Rehydrates to:
  Decision → Finding → evidence → source spans → receipts.

Validation:
  No restricted fields.
  No direct claim stronger than canonical standing.
  All Decision explanations cite basis and appeal path.
```

### What it preserves

```text
Projection purpose.

Canonical source boundary.

Preservation requirements.

Declared loss.

Transformation logic.

Validation.

Rehydration path.

Refresh and invalidation rules.

Accountability for simplification.
```

### What it does not establish

A Projection Fidelity Contract does not establish:

```text
Truth of the underlying material.

Authority for a Decision.

Permission for every audience.

That a projection has no errors.

That all canonical information should be exposed.

That an omitted field is irrelevant in every context.
```

### Why it matters

The contract turns a projection from a technical artifact into a governed semantic product.

It answers:

```text
What is this view for?

What does it preserve?

What does it omit?

What is it allowed to claim?

How can a reader return to canonical basis?

When must it be refreshed?

What happens if its basis changes?
```

### Cost

```text
Projection design discipline.

Documentation.

Validation and test fixtures.

Lineage capture.

Refresh and invalidation logic.

Potential resistance from teams accustomed to unmanaged exports.
```

### When not to use

Do not require a formal fidelity contract for temporary local computations that cannot influence a consequential answer, action, disclosure, or interpretation.

For any durable shared view, the contract is usually worth the effort.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE projection_fidelity_contract (
  fidelity_contract_id TEXT PRIMARY KEY,
  projection_id TEXT NOT NULL,
  source_scope_description TEXT NOT NULL,
  purpose_description TEXT NOT NULL,
  preservation_requirements TEXT NOT NULL,
  declared_loss TEXT NOT NULL,
  rehydration_description TEXT NOT NULL,
  refresh_policy TEXT,
  invalidation_policy TEXT,
  contract_status TEXT NOT NULL,
  authority_grant_id TEXT
);

CREATE TABLE projection_validation_rule (
  rule_id TEXT PRIMARY KEY,
  fidelity_contract_id TEXT NOT NULL
    REFERENCES projection_fidelity_contract(fidelity_contract_id),
  rule_name TEXT NOT NULL,
  rule_description TEXT NOT NULL,
  enforcement_level TEXT NOT NULL
);
```

#### Property graph

```cypher
(:ProjectionFidelityContract {
  id: "PFC-CustomerRefundExplanation-v2",
  projectionId: "CustomerRefundExplanation-v2",
  purpose: "Explain refund decisions to customers",
  preserves: [
    "decision disposition",
    "effective date",
    "authorized reason",
    "appeal path"
  ],
  declaredLoss: [
    "internal engineering notes",
    "third-party personal information",
    "draft reviewer comments"
  ],
  rehydrationPath: "Decision→Finding→Evidence→SourceSpan→Receipt",
  refreshPolicy: "regenerate on Decision supersession",
  status: "active"
})
```

#### RDF / semantic graph

```turtle
:customerExplanationFidelityV2 a sgf:ProjectionFidelityContract ;
  sgf:projection :customerRefundExplanationV2 ;
  sgf:purposeDescription "Explain refund decisions to customers" ;
  sgf:preservesDistinction sgf:DecisionDisposition,
                            sgf:EffectiveDate,
                            sgf:AuthorizedReason,
                            sgf:AppealPath ;
  sgf:declaredLoss "Internal engineering notes" ,
                   "Third-party personal information" ,
                   "Draft reviewer comments" ;
  sgf:rehydrationPath "Decision→Finding→Evidence→SourceSpan→Receipt" ;
  sgf:contractStatus sgf:Active .
```

#### TypeDB

```typeql
define
projection-fidelity-contract sub entity,
  owns fidelity-contract-id,
  owns projection-id,
  owns purpose-description,
  owns preservation-requirements,
  owns declared-loss,
  owns rehydration-description,
  owns refresh-policy,
  owns invalidation-policy,
  owns contract-status;

projection-validation-rule sub entity,
  owns rule-id,
  owns rule-name,
  owns rule-description,
  owns enforcement-level;
```

### Good-case query

```sql
SELECT
  projection_id,
  purpose_description,
  preservation_requirements,
  declared_loss,
  rehydration_description,
  refresh_policy,
  invalidation_policy
FROM projection_fidelity_contract
WHERE projection_id = 'CustomerRefundExplanation-v2'
  AND contract_status = 'active';
```

### Guard

```text
Guard:
  Every consequential projection must have an active fidelity contract
  that names its canonical source scope, preservation requirements,
  declared loss, validation rules, rehydration path, and invalidation policy.
```

```sql
SELECT p.projection_id
FROM projection_registry p
LEFT JOIN projection_fidelity_contract pfc
  ON pfc.projection_id = p.projection_id
 AND pfc.contract_status = 'active'
WHERE p.consequence_level IN ('high', 'regulated', 'customer-facing')
  AND (
    pfc.fidelity_contract_id IS NULL
    OR pfc.source_scope_description IS NULL
    OR pfc.preservation_requirements IS NULL
    OR pfc.declared_loss IS NULL
    OR pfc.rehydration_description IS NULL
    OR pfc.invalidation_policy IS NULL
  );
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Register a customer-facing dashboard projection.

2. Give it a schema and a refresh job, but no fidelity contract.

3. Run the guard.

4. Expect a violation.

5. Add a contract that states:
   source scope,
   preserved status semantics,
   omitted evidence and conflicts,
   validation,
   rehydration,
   invalidation.

6. Run the guard again.

7. Expect zero violations.
```

### Round-trip test

```text
Out:    the fidelity contract — source scope, purpose, preservation
        requirements, declared loss, validation rules, rehydration path,
        refresh and invalidation policy — and the projection it governs.
Back:   rehydration reads the contract first, then walks the named path
        back to canonical basis.
Result: same claim
Lost:   nothing in the ledger, and the load-bearing field is
        preservation_requirements. A projection may legitimately drop
        source spans, and may legitimately drop conflict; what it may not
        do is emit a column whose name matches the canonical field while
        the qualifier has gone. "Cause of damage" is a faithful
        projection of an accepted Finding and a false projection of a
        contractor's allegation, and both round-trip to the same rows.
        The second condition is that declared_loss be specific: a contract
        saying "some detail omitted" has declared nothing a reader can
        check, and a reader who cannot tell an omission from a fabrication
        has been handed the projection's output with no way back to it.
```

### Provenance requirement

```text
Minimum:   source scope, preservation requirements, declared loss, a
           rehydration path, and an invalidation policy — the five the
           guard above enumerates
Source:    the person who owns the projection's purpose, and the profile
           under which it may be consumed. "The pipeline" is not a source;
           a contract nobody owns is a contract nobody updates when the
           ledger changes
Time:      the contract's status is versioned against the projection's
           version, and the refresh policy names the event that makes a
           built view stale — a supersession, a redaction, a profile
           change — rather than a wall-clock interval alone
Identity:  projection_id resolves to a registered projection, and every
           path named in the rehydration description resolves to an object
           that exists in the ledger
Absent ->  a consequential projection with no contract degrades into an
           authoritative-looking artifact. It does not degrade to "a plain
           view": an undeclared view is read as the record, and every
           strengthening the canonical ledger refused — reported promoted
           to established, qualified promoted to decided, historical
           promoted to current — happens quietly in a table nobody has
           promised anything about.
```

### Common failure modes

1. Customer-facing projection registered with a schema and a refresh job
   but no contract -> the view reads as the record and nobody can say
   what it omitted -> the guard in this card returns the row
2. Contract written with declared_loss filled in and invalidation_policy
   left null -> the view outlives the supersession that made it wrong and
   no rule says it should not -> the guard in this card returns the row
3. Consequence level recorded as low, so the projection never enters the
   guard's scope, while it feeds a customer-facing decision -> an
   undeclared view reaches a consequential reader under a classification
   nobody checked -> the guard in this card returns no row at all, which
   is the failure that looks like success

### Canonical objects

```text
Creates:   projection_fidelity_contract, and the
           projection_validation_rule rows attached to it
Requires:  a row in projection_registry, and the canonical resources its
           source scope names; this pattern declares what a projection
           keeps and may never change what the canonical store holds
Touches:   the projection's build and its outputs, which it governs but
           does not own; and the rehydration path it names, which it
           declares and does not perform
```

### Walkthrough

#### Projection request

```text
Build a dashboard column:
  “Cause of damage.”
```

#### Weak implementation

```text
SELECT cause_label
FROM claims_current;
```

The resulting value may be:

```text
Reported cause.

Candidate cause.

Accepted Finding.

Decision basis.

Outdated value.

A mixture of all five.
```

#### Pattern-based implementation

```text
1. Define intended audience:
   internal claims operations.

2. Define purpose:
   triage and case routing, not final customer explanation.

3. Define acceptable source standing:
   display accepted Finding when present;
   otherwise show reported cause labeled “reported.”

4. Preserve:
   standing label,
   Finding ID,
   effective time,
   current/superseded state.

5. Declare loss:
   full evidence trace and source wording omitted.

6. Define rehydration:
   dashboard row → case → Finding/claim → evidence/source spans.

7. Define invalidation:
   regenerate row when Finding supersedes, retracts, or expires.

8. Test:
   a reported cause must never appear with the accepted-cause label.
```

### FAQ

#### Is a schema enough to define a projection?

No. A schema tells you what fields exist. A fidelity contract tells you what the fields mean, what they omit, and how they relate to canonical standing.

#### Can a projection preserve everything?

Sometimes, but then it is likely another canonical representation rather than a projection. Most serving views intentionally omit structure; the contract makes this intentional and inspectable.

#### What is “declared loss”?

A concise account of distinctions removed or transformed by the projection: source spans, conflict, uncertainty, author, provenance, temporal granularity, authority, protected content, and so on.

### Related patterns

```text
Required by:
  P-23 Convenience Relation Projection
  P-25 ProjectionContract
  P-26 Qualified Rehydration
  P-27 Progressive Explanation Ladder

Often paired with:
  P-21 Retraction, Deletion, and Redaction Split
  P-22 Transition Receipt
  P-28 Canonical Semantic Store
```

***

## P-25 — ProjectionContract
### Govern What This Audience May Receive

#### Classification

```text
Family:
  Projection and Explanation

Pattern type:
  Audience, purpose, and disclosure pattern

Primary transition protected:
  Canonical record → audience-specific output

Unauthorized transition refused:
  Internal availability → external entitlement
```

### One-line purpose

Define the authorized audience, purpose, scope, disclosure rules, output shape, and basis requirements for a specific class of outputs.

### Trigger

Use this pattern when producing outputs for distinct consumers:

```text
Customer.

Reviewer.

Auditor.

Regulator.

Partner.

Workflow engine.

Internal analyst.

Executive dashboard.

Public report.

AI assistant.

Search user.

Vendor or insurer.
```

### Problem

The canonical record may contain:

```text
Source documents.

Internal assessments.

Candidate identities.

Evidence.

Legal notes.

Sensitive personal data.

Policy interpretations.

Findings.

Decisions.

Appeal history.

Restricted information.
```

Different audiences legitimately need different portions of that record.

A weak system assumes:

```text
If data exists internally, it can be shown externally.
```

That converts availability into entitlement.

### Why the simple model fails

Access control alone is insufficient.

A user may be authorized to access a system yet still receive the wrong output for the current purpose.

For example:

```text
A customer may receive the Decision and appeal route,
but not protected third-party information.

A reviewer may receive evidence and candidate alternatives,
but not legal strategy notes.

A workflow engine may receive action codes,
but not narrative source spans.

An AI assistant may receive bounded retrieved claims,
but not unrestricted canonical history.
```

The system needs a contract that combines:

```text
Audience.

Purpose.

Scope.

Disclosure rules.

Allowed standing.

Output shape.

Time and retention.

Explanation level.

Rehydration permissions.
```

### Minimum semantic form

```text
ProjectionContract
  contract_id
  audience
  purpose
  scope
  allowed source standing
  disclosure rules
  excluded content classes
  output schema or template
  required explanation fields
  temporal validity
  authority or policy basis
  rehydration permissions
  status
```

### Canonical example

```text
Projection contract:
  PC-Customer-Refund-v2

Audience:
  Customer associated with warranty claim WC-44.

Purpose:
  Explain the issued refund Decision and appeal path.

Allowed standing:
  Issued Decision.
  Approved policy clause.
  Customer-safe Finding summary.

Exclude:
  Internal reviewer notes.
  Third-party personal data.
  Candidate identity alternatives.
  Security metadata.
  Draft assessments.

Required output:
  Disposition.
  Effective date.
  Customer-safe reason.
  Remedy.
  Appeal path.
  Contact route.

Rehydration:
  Customer can request formal review;
  staff interface rehydrates full basis under proper access.
```

### What it preserves

```text
Audience identity or class.

Purpose limitation.

Disclosure boundary.

Allowed source standing.

Required output content.

Excluded content.

Temporal validity.

Policy and authority basis.

Rehydration permissions.

Difference between internal and external output.
```

### What it does not establish

A ProjectionContract does not establish:

```text
Truth of the output.

That the canonical basis is valid.

That audience identity has been authenticated.

That every output is understandable.

That disclosure is lawful without applicable policy and jurisdictional review.

That a user may access canonical source material directly.
```

### Why it matters

The contract prevents a common architecture failure:

```text
Canonical graph
→ generic API
→ every consumer sees whatever fields happen to be available.
```

Instead:

```text
Canonical graph
→ projection contract for a defined audience and purpose
→ constrained output
→ accountable rehydration path
```

This is essential for privacy, safety, fairness, confidentiality, and understandable explanation.

### Cost

```text
Audience modeling.

Purpose management.

Disclosure rules.

Output templates.

Contract review.

Testing against restricted content.

Potential proliferation of contracts.

Need for policy and legal alignment.
```

### When not to use

Do not create separate audience contracts for every harmless internal query.

Use the pattern where output affects rights, privacy, policy, customer communication, regulated disclosure, or cross-organization exchange.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE projection_contract (
  projection_contract_id TEXT PRIMARY KEY,
  audience_type TEXT NOT NULL,
  purpose_description TEXT NOT NULL,
  scope_description TEXT,
  allowed_standing TEXT NOT NULL,
  disclosure_rules TEXT NOT NULL,
  excluded_content_classes TEXT,
  output_template_id TEXT,
  required_explanation_fields TEXT,
  effective_from TEXT NOT NULL,
  effective_to TEXT,
  policy_resource_id TEXT,
  authority_grant_id TEXT,
  rehydration_permissions TEXT,
  contract_status TEXT NOT NULL
);
```

#### Property graph

```cypher
(:ProjectionContract {
  id: "PC-Customer-Refund-v2",
  audienceType: "customer",
  purpose: "Explain issued refund Decision and appeal path",
  allowedStanding: ["issued-decision", "customer-safe-finding-summary"],
  excludes: [
    "internal-reviewer-notes",
    "third-party-personal-data",
    "candidate-identities",
    "security-metadata"
  ],
  requiredFields: [
    "disposition",
    "effective-date",
    "reason",
    "remedy",
    "appeal-path"
  ],
  status: "active"
})
```

#### RDF / semantic graph

```turtle
:customerRefundContractV2 a sgf:ProjectionContract ;
  sgf:audienceType sgf:Customer ;
  sgf:purposeDescription "Explain issued refund Decisions and appeal paths" ;
  sgf:allowsStanding sgf:IssuedDecision,
                     sgf:CustomerSafeFindingSummary ;
  sgf:excludesContentClass sgf:InternalReviewerNote,
                            sgf:ThirdPartyPersonalData,
                            sgf:CandidateIdentity,
                            sgf:SecurityMetadata ;
  sgf:requiresExplanationField sgf:Disposition,
                               sgf:EffectiveDate,
                               sgf:Reason,
                               sgf:Remedy,
                               sgf:AppealPath ;
  sgf:contractStatus sgf:Active .
```

#### TypeDB

```typeql
define
projection-contract sub entity,
  owns projection-contract-id,
  owns audience-type,
  owns purpose-description,
  owns allowed-standing,
  owns disclosure-rules,
  owns excluded-content-classes,
  owns required-explanation-fields,
  owns effective-from,
  owns effective-to,
  owns contract-status;
```

### Good-case query

```sql
SELECT
  projection_contract_id,
  audience_type,
  purpose_description,
  allowed_standing,
  excluded_content_classes,
  required_explanation_fields,
  rehydration_permissions
FROM projection_contract
WHERE projection_contract_id = 'PC-Customer-Refund-v2'
  AND contract_status = 'active';
```

### Guard

```text
Guard:
  A generated output must use an active ProjectionContract whose audience,
  purpose, effective time, allowed standing, and disclosure rules match the
  request. The output may not include excluded content classes.
```

```sql
SELECT o.output_id
FROM generated_output o
LEFT JOIN projection_contract pc
  ON pc.projection_contract_id = o.projection_contract_id
LEFT JOIN output_content_class occ
  ON occ.output_id = o.output_id
WHERE pc.contract_status <> 'active'
   OR o.generated_at < pc.effective_from
   OR (pc.effective_to IS NOT NULL AND o.generated_at > pc.effective_to)
   OR occ.content_class IN (
     SELECT excluded_class
     FROM projection_contract_exclusion
     WHERE projection_contract_id = o.projection_contract_id
   );
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Generate a customer explanation using the customer contract.

2. Include an internal reviewer note or a third-party employee name.

3. Run the guard.

4. Expect a violation.

5. Remove or redact the prohibited material through the contract.

6. Regenerate the output.

7. Run the guard again.

8. Expect zero violations.
```

### Round-trip test

```text
Out:    the generated output, the contract that governed it, the standing
        of every canonical record it drew on, and the content classes it
        withheld.
Back:   rehydration reproduces the same claim for the same audience under
        the same contract version.
Result: same claim
Lost:   nothing, with one condition: the contract must travel with the
        output rather than beside it. Hold the letter and drop the
        contract reference, and the rehydrated store holds an addressed
        claim about a customer with no audience bound to it, no purpose
        limiting it, and no date after which it may be reissued — a
        disclosure that was correct when written and becomes ungoverned
        the moment the contract expires. The withheld content classes
        are the other half of the same condition: an output that records
        what it said and not what it did not say round-trips to a record
        that cannot show anything was ever withheld, or from whom.
```

### Provenance requirement

```text
Minimum:   audience, purpose, allowed standing, disclosure rules,
           excluded content classes, temporal validity, and the output
           template or schema the contract requires
Source:    the principal who owns the disclosure decision and the policy
           or grant that permits disclosure to that audience class. Not
           the authenticated user, whose entitlement to receive an output
           is a separate question from the entitlement to produce it
Time:      effective_from and effective_to on the contract, checked
           against the output's generated_at, and the retention window
           after which the output itself may no longer be reissued
Identity:  the audience resolves to an audience class or to a named party,
           and every canonical record the output draws on resolves to a
           canonical id
Absent ->  an output with no contract degrades into internal material
           that left the building. It does not degrade to "an approved
           disclosure"; it is a copy whose own existence asserts that what
           is inside may be shown, and the ledger has no account of who
           received it or what it left behind — which is why
           rehydration_permissions has to be stated alongside the
           disclosure rules rather than instead of them.
```

### Common failure modes

1. Output generated under a contract whose status is no longer active, or
   after its effective_to -> a disclosure rule that no longer applies is
   applied anyway -> the guard in this card returns the row
2. Third-party employee name or internal reviewer note carried into a
   customer output -> protected material crosses the canonical boundary
   under a contract that excludes it -> the guard in this card returns
   the row
3. Output recorded with no content class on it at all -> the exclusion
   rules have nothing to compare against, because the output does not say
   what it contains -> the guard in this card returns no row at all, which
   is the failure that looks like success

### Canonical objects

```text
Creates:   projection_contract, and the projection_contract_exclusion rows
           that carry the excluded content classes
Requires:  the canonical records and policy resources the contract names;
           this pattern bounds what may be disclosed and may never change
           what the canonical store holds
Touches:   generated_output and its output_content_class rows, which it
           governs by reference; and rehydration_permissions, which it
           states and does not enforce at read time
```

### Walkthrough

#### Request

```text
Generate a response to the customer:
  “Why was my refund approved?”
```

#### Pattern-based treatment

```text
1. Authenticate and scope the audience:
   the customer associated with claim WC-44.

2. Select active ProjectionContract:
   PC-Customer-Refund-v2.

3. Select allowable canonical basis:
   issued Decision D-11,
   approved policy clause,
   customer-safe Finding summary.

4. Exclude:
   internal engineering comments,
   other customer data,
   candidate identity information,
   security metadata.

5. Require:
   disposition,
   reason,
   remedy,
   effective date,
   appeal path.

6. Send canonical material to Qualified Rehydration.

7. Validate resulting language against the contract and fidelity rules.

8. Record output receipt and rehydration link.
```

### FAQ

#### Is a ProjectionContract the same as RBAC?

No. RBAC governs whether an actor may access a capability or resource. ProjectionContract governs what a particular output may contain for a particular audience and purpose.

#### Can the same person receive different outputs?

Yes. A customer may receive a customer explanation, a reviewer may receive an internal evidence packet, and an auditor may receive a fuller trace. The difference must be governed, not accidental.

#### Can AI contexts have ProjectionContracts?

Yes. This is one of the most important uses. An AI system’s retrieved context is an audience-specific projection with disclosure, standing, and rehydration implications.

### Related patterns

```text
Requires:
  P-24 Projection Fidelity Contract
  P-21 Retraction, Deletion, and Redaction Split

Often paired with:
  P-26 Qualified Rehydration
  P-27 Progressive Explanation Ladder
  P-22 Transition Receipt

Applies to:
  Customer, reviewer, auditor, partner, workflow, and AI outputs
```

***

## P-26 — Qualified Rehydration
### Render the Record Without Strengthening It

#### Classification

```text
Family:
  Projection and Explanation

Pattern type:
  Faithful language-generation pattern

Primary transition protected:
  Canonical semantic structure → natural-language output

Unauthorized transition refused:
  Qualified, attributed, or uncertain claim → stronger fluent statement
```

### One-line purpose

Generate readable language from canonical claims, Findings, Decisions, and evidence while preserving the stance, modality, attribution, uncertainty, scope, and audience constraints encoded in the canonical record.

### Trigger

Use this pattern when producing:

```text
Customer explanations.

Analyst summaries.

Case reports.

Executive briefs.

Generated graph narratives.

AI answers.

Search-result snippets.

Investigation summaries.

Policy explanations.

Audit reports.

Decision letters.
```

### Problem

The canonical record may say:

```text
The contractor believes flood caused the damage.

The technician reported possible overheating.

The engineering note says water exposure cannot be excluded.

The reviewer found manufacturing defect likely.

The Decision approved a refund under clause 4.2.
```

A weak renderer produces:

```text
Flood caused the damage.

The product overheated.

Water exposure occurred.

The product had a manufacturing defect.

The company admits fault.
```

The output becomes more fluent by becoming less faithful.

### Why the simple model fails

Natural-language generation tends to flatten distinctions.

```text
Reported → direct assertion.

Possible → actual.

Candidate → accepted.

Denied → false.

Finding → universal fact.

Decision reason → causal explanation.

Internal assessment → customer-facing statement.
```

Templates alone can also fail if they do not read standing, modality, source mode, scope, and ProjectionContract.

### Minimum semantic form

```text
RenderingInput
  canonical resource(s)
  stance
  source mode
  modality
  uncertainty
  scope
  time
  authority and status
  projection contract
  fidelity contract

RenderingPlan
  allowed phrasing class
  required qualifiers
  prohibited strengthening
  citation or rehydration markers
  output language and audience style
```

### Canonical example

```text
Canonical claim:
  BELIEVE(
    EXPERIENCER → Contractor,
    CONTENT → CAUSE(Flood, Damage)
  )

Correct internal rendering:
  “The contractor reported a belief that flood caused the damage.”

Incorrect rendering:
  “Flood caused the damage.”
```

A Finding renders differently:

```text
Canonical Finding:
  Manufacturing defect likely.

Customer-safe rendering:
  “After review, we found that the available evidence supported
  a likely manufacturing defect.”
```

A Decision renders differently again:

```text
Canonical Decision:
  Approve refund under warranty clause 4.2.

Customer rendering:
  “Your refund was approved under warranty clause 4.2.”
```

### What it preserves

```text
Attribution.

Stance.

Modality.

Uncertainty.

Finding and Decision standing.

Time and scope.

Audience-specific terminology.

Policy-approved disclosure boundaries.

Path back to canonical basis.
```

### What it does not establish

Qualified Rehydration does not establish:

```text
Truth beyond canonical standing.

That an explanation is complete.

That every audience can see the same source material.

That a fluent answer is sufficient for an appeal.

That a citation alone makes a statement faithful.
```

### Why it matters

This pattern makes language generation part of the semantic system rather than a cosmetic final step.

A generated answer can be incorrect even if every database row is correct—because the renderer changed:

```text
who said it,

how certain it was,

whether it was accepted,

what it applied to,

or whether the audience was entitled to receive it.
```

### Cost

```text
Rendering rules.

Controlled phrase libraries.

Audience and policy integration.

Tests for semantic strengthening.

Potentially less concise prose.

Need for human review in high-consequence contexts.
```

### When not to use

Do not use full qualified rendering for machine-only identifiers, internal transport payloads, or direct non-linguistic values.

For human-readable statements with meaningful standing, use it.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE rendering_rule (
  rendering_rule_id TEXT PRIMARY KEY,
  source_standing TEXT NOT NULL,
  source_mode TEXT,
  modality TEXT,
  audience_type TEXT NOT NULL,
  template_text TEXT NOT NULL,
  prohibited_strengthening TEXT,
  rule_status TEXT NOT NULL
);

CREATE TABLE generated_output (
  output_id TEXT PRIMARY KEY,
  projection_contract_id TEXT NOT NULL,
  fidelity_contract_id TEXT,
  source_resource_id TEXT NOT NULL,
  rendered_text TEXT NOT NULL,
  generated_at TEXT NOT NULL,
  transition_receipt_id TEXT,
  output_status TEXT NOT NULL
);
```

#### Property graph

```cypher
(:RenderingRule {
  id: "RR-ReportedBelief-Customer-v1",
  standing: "reported-claim",
  sourceMode: "directly-expressed",
  audience: "customer",
  template: "{agent} reported a belief that {content}.",
  prohibits: ["assert-content-as-direct-fact"],
  status: "active"
})
```

#### RDF / semantic graph

```turtle
:renderingRule1 a sgf:RenderingRule ;
  sgf:forStanding sgf:ReportedClaim ;
  sgf:forAudience sgf:Customer ;
  sgf:templateText "{agent} reported a belief that {content}." ;
  sgf:prohibitsStrengthening sgf:AssertContentAsDirectFact .
```

#### TypeDB

```typeql
define
rendering-rule sub entity,
  owns rendering-rule-id,
  owns source-standing,
  owns source-mode,
  owns modality,
  owns audience-type,
  owns template-text,
  owns prohibited-strengthening,
  owns rule-status;
```

### Good-case query

```sql
SELECT
  go.output_id,
  go.rendered_text,
  pc.audience_type,
  go.source_resource_id,
  go.transition_receipt_id
FROM generated_output go
JOIN projection_contract pc
  ON pc.projection_contract_id = go.projection_contract_id
WHERE go.output_id = 'OUT-44';
```

Expected result:

```text
OUT-44 |
“After review, we found that the available evidence supported
a likely manufacturing defect.” |
customer | F-88 | TR-Projection-44
```

### Guard

```text
Guard:
  A rendered output may not use language stronger than the standing,
  modality, or attribution of its canonical basis allows under the
  active rendering rule and ProjectionContract.
```

Illustrative rule checks:

```sql
SELECT go.output_id
FROM generated_output go
JOIN source_standing_view ssv
  ON ssv.resource_id = go.source_resource_id
WHERE ssv.standing = 'reported-claim'
  AND go.rendered_text LIKE '% caused %'
  AND go.rendered_text NOT LIKE '%reported%'
  AND go.rendered_text NOT LIKE '%according to%';
```

A production implementation should use structured rendering annotations rather than only string matching:

```text
Output proposition:
  predicate: CAUSE

Output standing:
  direct assertion

Canonical standing:
  reported belief

Result:
  violation
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Use the belief claim:
   “The contractor believes flood caused the damage.”

2. Render:
   “Flood caused the damage.”

3. Run the semantic-strengthening guard.

4. Expect a violation.

5. Render:
   “The contractor reported a belief that flood caused the damage.”

6. Run the guard again.

7. Expect zero violations.
```

### Round-trip test

```text
Out:    the generated_output row — the source resource, the contract that
        governed it, and the rendered text carrying its structured
        rendering annotation: the output proposition and the standing
        asserted.
Back:   rehydration reads the annotation rather than the sentence, and
        returns a claim at the standing the canonical basis allows.
Result: same claim
Lost:   the prose, which is expected, and the claim with it if the
        annotation does not travel. Text alone is not reversible: "Flood
        caused the damage" read back by anyone is a direct assertion, so
        a ledger holding only sentences has been handed the strongest
        version of a reported belief by a renderer whose job was to
        weaken it. That is why the production form of this card's guard
        calls for a structured rendering annotation rather than only
        string matching — the match detects a strengthening once, while
        the annotation is what stops the strengthening from being written
        back down.
```

### Provenance requirement

```text
Minimum:   source_resource_id, projection_contract_id, the rendering rule
           that matched, and the output proposition with its asserted
           standing
Source:    the rendering rule's author for the phrasing, and the canonical
           record's own writer for the claim. The renderer is neither, and
           a model supplying the surface form does not become the source
           of the proposition by choosing its words
Time:      generated_at, with the rule and contract versions in force at
           that instant; a rendering rule retired afterward cannot be used
           to judge the sentence it produced
Identity:  source_resource_id resolves to the canonical record the output
           describes — an output whose source cannot be resolved is a
           rendering with no basis
Absent ->  an output with no stated standing degrades into a fluent direct
           assertion. It does not degrade into a hedged sentence or a
           neutral summary: hedge words and assertion markers are surface,
           and without the structured annotation the ledger cannot tell
           which one it is holding, which leaves the next reader — human
           or model — to decide.
```

### Common failure modes

1. Reported claim rendered with no attribution marker, producing "Flood
   caused the damage" -> a belief becomes an assertion in the reader's
   record -> the strengthening guard in this card returns the row
2. Denied or retracted claim rendered as "not the case", which reads as a
   finding of falsity -> a withdrawal becomes a refutation -> the
   strengthening guard in this card returns the row
3. Output written for an internal audience and reused verbatim for the
   customer -> an explanation cleared for one audience reaches another,
   carrying qualifiers and citations that audience was never cleared for
   -> the strengthening guard in this card returns the row

### Canonical objects

```text
Creates:   generated_output, with its structured rendering annotation
Requires:  the canonical resource it renders, an active rendering_rule,
           and an active ProjectionContract; this pattern reads all three
           and creates none of them
Touches:   the canonical resource, by reference — a rendering is a view of
           a claim and never revises the claim it describes
```

### Walkthrough

#### Canonical inputs

```text
Reported claim:
  Contractor believes flood caused damage.

Finding:
  Manufacturing defect likely.

Decision:
  Refund approved under policy clause 4.2.
```

#### Different audience outputs

| Canonical basis | Internal reviewer rendering | Customer rendering |
|---|---|---|
| Contractor belief | “The contractor believes flood caused the damage.” | Usually omitted unless necessary and permitted |
| Finding | “The reviewer accepted manufacturing defect as likely, qualified by unresolved water-exposure evidence.” | “After review, the available evidence supported a likely manufacturing defect.” |
| Decision | “D-11 approved refund under clause 4.2; authority AG-42.” | “Your refund was approved under warranty clause 4.2.” |

The output changes by audience. The canonical basis remains recoverable.

### FAQ

#### Is paraphrasing allowed?

Yes, if it preserves standing, scope, attribution, modality, and audience constraints. Paraphrase is not permission to strengthen.

#### Can an LLM perform Qualified Rehydration?

Yes, but it should receive structured rendering constraints, canonical standing labels, prohibited transformations, and a post-generation validation pass. High-consequence outputs should have deterministic templates or human review for critical assertions.

#### Does all customer language need qualifiers?

No. Issued Decisions can often be stated directly. The required qualification depends on whether the output describes a report, candidate, inference, Finding, or Decision.

### Related patterns

```text
Requires:
  P-01 Canonical Synapse Card
  P-04 Nested Content
  P-24 Projection Fidelity Contract
  P-25 ProjectionContract

Often paired with:
  P-13 Candidate, Ghost, and Gap
  P-17 Finding Record
  P-18 Decision Record
  P-27 Progressive Explanation Ladder
```

***

## P-27 — Progressive Explanation Ladder
### Let Readers Move From Answer to Basis

#### Classification

```text
Family:
  Projection and Explanation

Pattern type:
  Explainability and rehydration pattern

Primary transition protected:
  Short output → inspectable chain of basis

Unauthorized transition refused:
  Answer, score, or citation list → presumed explanation
```

### One-line purpose

Provide a structured path from a concise answer to the claim, Finding, Decision, evidence, source material, authority, policy, uncertainty, and projection rules that justify it.

### Trigger

Use this pattern when an output may be:

```text
Questioned.

Appealed.

Audited.

Acted upon.

Used in regulated workflow.

Shown to a customer.

Used by a reviewer.

Generated by AI.

Based on multiple sources.

Potentially incomplete or qualified.
```

### Problem

A system shows:

```text
Refund approved.
Confidence: 0.89.
Sources: 4.
```

The reader still cannot meaningfully understand:

```text
Why was it approved?

Which policy applies?

Which evidence mattered?

Who approved it?

What uncertainty remained?

What was omitted?

How can I challenge or appeal it?

Can I inspect the underlying source material?
```

A citation list gives references. It does not provide a navigable reason structure.

### Why the simple model fails

Explanation is often reduced to one of these:

```text
A confidence score.

A list of citations.

A model feature list.

A generic “because” sentence.

A raw evidence dump.

A link to a source document.
```

Each may be useful. None alone explains the full chain from answer to accountable basis.

### Minimum semantic form

```text
ExplanationLadder
  output or decision
  levels
  audience-specific visibility
  rehydration links
  uncertainty and omission markers
  appeal or challenge path
```

Recommended levels:

```text
Level 1:
  Answer or disposition.

Level 2:
  Immediate reason and policy basis.

Level 3:
  Finding or claim basis.

Level 4:
  Evidence and source summary.

Level 5:
  Full accountable record:
  source spans, derivations, authority, time, profile,
  receipts, conflicts, declared loss, and projection contract.
```

### Canonical example

```text
Level 1:
  Your refund was approved.

Level 2:
  It was approved under warranty clause 4.2.

Level 3:
  The decision relied on a reviewed Finding that the evidence
  supported a likely manufacturing defect.

Level 4:
  That Finding considered a technician observation and a laboratory
  measurement; an engineering note about possible water exposure
  was also considered.

Level 5:
  Authorized reviewers can inspect:
  decision D-11,
  finding F-88,
  evidence items E-01 through E-03,
  source spans,
  authority grant AG-42,
  transition receipts,
  projection contract,
  and any appeal history.
```

### What it preserves

```text
Answer-to-basis path.

Layered detail.

Audience-specific visibility.

Evidence and policy basis.

Authority.

Uncertainty.

Declared omissions.

Appeal path.

Canonical rehydration.
```

### What it does not establish

A Progressive Explanation Ladder does not establish:

```text
That the answer is correct.

That every user may access full detail.

That evidence is complete.

That a simplified level captures all nuance.

That an explanation is a substitute for procedural fairness or appeal.
```

### Why it matters

Different readers need different levels of explanation.

```text
Customer:
  concise reason, remedy, appeal path.

Reviewer:
  Finding, evidence, conflict, policy, authority.

Auditor:
  full lineage, source spans, receipts, profile, and projection rules.
```

The ladder avoids two opposite failures:

```text
Explanation poverty:
  “The system decided.”

Explanation overload:
  Dumping every raw record on every reader.
```

### Cost

```text
Structured navigation.

Audience-specific disclosure.

Rehydration links.

Explanation content maintenance.

Potential UI and API design work.

Need to keep links current after supersession.
```

### When not to use

Do not build an elaborate ladder for a simple non-consequential lookup.

Use it wherever people need to understand, challenge, appeal, or trust a consequential output.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE explanation_ladder (
  ladder_id TEXT PRIMARY KEY,
  output_resource_id TEXT NOT NULL,
  projection_contract_id TEXT NOT NULL,
  ladder_status TEXT NOT NULL,
  generated_at TEXT NOT NULL,
  transition_receipt_id TEXT
);

CREATE TABLE explanation_level (
  ladder_id TEXT NOT NULL REFERENCES explanation_ladder(ladder_id),
  level_number INTEGER NOT NULL,
  content_resource_id TEXT,
  rendered_text TEXT,
  visibility_scope TEXT NOT NULL,
  PRIMARY KEY (ladder_id, level_number)
);
```

#### Property graph

```cypher
(:ExplanationLadder {
  id: "EL-D11-Customer",
  outputResourceId: "D-11",
  audience: "customer",
  status: "active"
})
  -[:HAS_LEVEL {number: 1}]->
(:ExplanationFragment {
  text: "Your refund was approved."
})

(:ExplanationLadder {id: "EL-D11-Customer"})
  -[:REHYDRATES_TO]->
(:Decision {id: "D-11"})
```

#### RDF / semantic graph

```turtle
:explanationD11 a sgf:ExplanationLadder ;
  sgf:explains :decision11 ;
  sgf:usesProjectionContract :customerRefundContractV2 ;
  sgf:hasLevel :level1, :level2, :level3, :level4, :level5 .

:level1 a sgf:ExplanationLevel ;
  sgf:levelNumber 1 ;
  sgf:renderedText "Your refund was approved." ;
  sgf:visibilityScope sgf:Customer .
```

#### TypeDB

```typeql
define
explanation-ladder sub entity,
  owns ladder-id,
  owns ladder-status,
  owns generated-at;

explanation-level sub entity,
  owns level-number,
  owns rendered-text,
  owns visibility-scope;

has-explanation-level sub relation,
  relates ladder,
  relates explanation-level;
```

### Good-case query

```sql
SELECT
  el.ladder_id,
  el.output_resource_id,
  lev.level_number,
  lev.rendered_text,
  lev.visibility_scope
FROM explanation_ladder el
JOIN explanation_level lev
  ON lev.ladder_id = el.ladder_id
WHERE el.ladder_id = 'EL-D11-Customer'
ORDER BY lev.level_number;
```

### Guard

```text
Guard:
  Every consequential external output must provide:
  - a concise answer,
  - a stated reason or policy basis,
  - a path to review or appeal where applicable,
  - and a rehydration path to canonical records for authorized users.
  The ladder must not disclose content prohibited by its ProjectionContract.
```

```sql
SELECT el.ladder_id
FROM explanation_ladder el
LEFT JOIN explanation_level l1
  ON l1.ladder_id = el.ladder_id
 AND l1.level_number = 1
LEFT JOIN explanation_level l2
  ON l2.ladder_id = el.ladder_id
 AND l2.level_number = 2
LEFT JOIN explanation_rehydration er
  ON er.ladder_id = el.ladder_id
WHERE l1.rendered_text IS NULL
   OR l2.rendered_text IS NULL
   OR er.canonical_resource_id IS NULL;
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Generate a customer Decision output containing only:
   “Refund denied.”

2. Create no reason, appeal path, or rehydration record.

3. Run the guard.

4. Expect a violation.

5. Add:
   policy-based reason,
   appeal route,
   staff-accessible canonical rehydration link.

6. Run the guard again.

7. Expect zero violations.
```

### Round-trip test

```text
Out:    the ladder, its levels, each level's content_resource_id and
        visibility_scope, and the rehydration links to the canonical
        records below the answer.
Back:   rehydration follows a reader from the one-line disposition to the
        Finding, the evidence, and the source material beneath it.
Result: same claim
Lost:   the rung, if a level carries rendered_text with a null
        content_resource_id. Level 3 written as "the decision relied on a
        reviewed Finding that the evidence supported a likely
        manufacturing defect" reads well and resolves to nothing: the
        reader who asks which Finding is answered with a paraphrase of it
        rather than with F-88, and the ladder stops being a path and
        becomes three sentences of increasing vagueness. Every rung has to
        have something underneath it or the path is three ledges.
```

### Provenance requirement

```text
Minimum:   an output resource, a ProjectionContract, at least levels 1
           and 2, a rehydration link to a canonical record, and a
           visibility_scope on every level
Source:    the record each level draws on — the Decision at level 1, the
           policy clause at level 2, the Finding at level 3 — together
           with the authority who accepted that record. A level written
           by someone summarizing the record is a rendering, and the
           source remains the record it summarizes
Time:      generated_at on the ladder, and the links must be re-checked
           against supersession, since a rung pointing at a superseded
           record is a rung that has stopped describing anything
Identity:  every content_resource_id must resolve, and every
           visibility_scope must name an audience class the contract
           covers
Absent ->  a level with no content_resource_id degrades into a
           paraphrase. It does not degrade into "a summary level"; a
           summary a reader can challenge is a different object from a
           summary that exists only as text, and this pattern's whole
           claim — that a reader can move from an answer to its basis —
           holds only while every rung has something to stand on.
```

### Common failure modes

1. Customer output carrying only the disposition, with no level 2 -> a
   decision the reader can see but not reason about -> the guard in this
   card returns the row
2. Ladder built with levels 1 and 2 and no rehydration record -> the
   explanation stops above the record and the appeal path points nowhere
   -> the guard in this card returns the row
3. Level 3 written as a summary with content_resource_id null, so the
   Finding it describes cannot be named -> a reader who challenges the
   basis is handed a paraphrase of it -> the guard in this card returns no
   row at all, because levels 1 and 2 are present and the rehydration
   link resolves, which is the failure that looks like success

### Canonical objects

```text
Creates:   explanation_ladder, and the explanation_level rows attached to
           it
Requires:  the output or Decision being explained, an active
           ProjectionContract, and a canonical rehydration target; this
           pattern navigates records and creates no new claim
Touches:   the canonical records it links to, by reference; and the
           output resource, whose explanation it annotates without
           altering the output itself
```

### Walkthrough

#### Decision

```text
D-11:
  Refund approved under clause 4.2.
```

#### Explanation ladder

```text
Level 1:
  Your refund was approved.

Level 2:
  It was approved under warranty clause 4.2.

Level 3:
  The decision relied on a reviewed Finding that the available
  evidence supported a likely manufacturing defect.

Level 4:
  The review considered technician observations and laboratory
  measurement results. Internal material and third-party information
  are not included in this explanation.

Level 5:
  Authorized staff can inspect the Decision, Finding, evidence,
  source records, authority, policy version, transition receipts,
  and appeal history.
```

The customer receives an understandable answer. The organization retains a defensible route to the basis.

### FAQ

#### Does every user need access to Level 5?

No. The ladder’s levels are governed by ProjectionContract. Rehydration may be available only to authorized staff, auditors, or formal appeal procedures.

#### Is a citation an explanation?

A citation is a useful pointer. It becomes explanation only when the system can show what the cited material contributes to the answer and how it connects through the chain of reasoning or authority.

#### Can an AI assistant provide a ladder dynamically?

Yes. The assistant should retrieve only material permitted by the active contract, preserve qualification, identify uncertainty and omissions, and provide links or handoffs to authorized review paths rather than inventing inaccessible detail.

### Related patterns

```text
Requires:
  P-14 Evidence and Proof Trace
  P-17 Finding Record
  P-18 Decision Record
  P-24 Projection Fidelity Contract
  P-25 ProjectionContract
  P-26 Qualified Rehydration

Often paired with:
  P-21 Retraction, Deletion, and Redaction Split
  P-22 Transition Receipt
  P-30 Semantic CI and Guard Battery
```

***

## Volume V integration walkthrough
### From Canonical Decision to Customer Explanation

Consider the canonical record:

```text
Finding F-88:
  Manufacturing defect likely.

Decision D-11:
  Refund approved under warranty clause 4.2.

Evidence:
  Technician observation.
  Laboratory resistance measurement.
  Engineering qualification that water exposure cannot be excluded.

Authority:
  A. Rao under active refund authority AG-42.

Status:
  D-11 issued and effective.
```

### Step 1 — Define the projection

A customer-facing explanation needs:

```text
Audience:
  Customer associated with WC-44.

Purpose:
  Explain the Decision and available appeal path.

Permitted standing:
  Issued Decision.
  Customer-safe Finding summary.
  Approved policy clause.

Excluded:
  Internal reviewer notes.
  Third-party data.
  Candidate identity data.
  Security metadata.
  Draft assessments.
```

This is P-25, the **ProjectionContract**.

### Step 2 — Declare fidelity

The customer output must preserve:

```text
Decision disposition.

Effective date.

Authorized reason.

Policy clause.

Remedy.

Appeal route.

Qualification where needed.
```

It may omit:

```text
Full source spans.

Detailed evidence graph.

Internal competing hypotheses.

Reviewer deliberation.

Protected identities.
```

This is P-24, the **Projection Fidelity Contract**.

### Step 3 — Generate serving relations if needed

The internal graph may expose:

```text
WC-44 ──HAS_ISSUED_DECISION──► APPROVE_REFUND

Damage-42 ──HAS_ACCEPTED_CAUSE──► ManufacturingDefect
```

Each edge names its canonical basis and receipt.

This is P-23, the **Convenience Relation Projection**.

### Step 4 — Render qualified language

A correct customer response is:

> “Your refund was approved under warranty clause 4.2. After review, the available evidence supported a likely manufacturing defect. Your refund of $249.99 will be returned to your original payment method. You may request a review within 30 days.”

The response does not say:

```text
“The product definitely had a manufacturing defect.”

“Water exposure did not occur.”

“Internal engineers agreed.”

“The company was at fault.”
```

unless the canonical basis and contract authorize those statements.

This is P-26, **Qualified Rehydration**.

### Step 5 — Attach the explanation ladder

The customer sees a concise explanation and appeal route. Authorized reviewers can rehydrate:

```text
Decision D-11
→ Finding F-88
→ evidence items
→ source spans
→ authority grant
→ policy version
→ transition receipts
→ supersession and conflict history
```

This is P-27, the **Progressive Explanation Ladder**.

> **A good output is not merely readable. It is bounded, faithful, traceable, and proportionate to its audience.**
---

*Part of [Knowledge Graph Design Patterns](README.md).*
