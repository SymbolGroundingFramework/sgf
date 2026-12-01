# End-to-End Implementation Playbook
### Warranty Claim Walkthrough

This walkthrough is intentionally concrete. It shows how a developer can turn the catalog from a set of pattern cards into a running system.

The domain is a warranty refund claim, but the architecture transfers directly to compliance, fraud, healthcare, investigations, cybersecurity, insurance, public-sector adjudication, and other consequential knowledge systems.

> **The domain language changes. The transition discipline does not.**

***

## Scenario and target outcome

### Source packet

A customer submits a refund request for a blender.

```text
Customer email, April 5:
  “My blender stopped working after water entered the lower storage room.
  J. Morgan approved my refund.”

Technician report, April 7:
  “Scorch marks were observed near the heating element.
  The technician believes the heating element may have failed before delivery.”

Laboratory test record, April 14:
  Test ID: TR-17
  Component: Heating element HE-44
  Metric: winding resistance
  Value: 0.4 ohm
  Expected range: 1.1–1.5 ohm
  Operator: tech-9

Engineering note, April 16:
  “External water exposure cannot be excluded as a contributing factor.”

Warranty policy, version 3.0:
  Clause 4.2:
  “A refund may be approved when an authorized reviewer finds that
  a manufacturing defect is likely and eligibility conditions are met.”

Authority grant:
  A. Rao may approve refunds for consumer appliance warranty claims
  under $5,000 from January 1 through December 31, 2026.
```

### Target output

The system should eventually issue a customer-safe answer:

> “Your refund of $249.99 was approved under warranty clause 4.2. After review, the available evidence supported a likely manufacturing defect. You may request a review within 30 days.”

The system must **not** overstate:

```text
“Water exposure did not occur.”

“The blender definitely had a manufacturing defect.”

“J. Morgan approved the refund.”

“The company admits fault.”
```

unless governed records independently authorize those statements.

***

## Desired canonical state

The target is not “a graph with useful edges.” The target is an accountable semantic record.

```text
Source artifacts
  │
  ├─ Customer email
  ├─ Technician report
  ├─ Laboratory record
  ├─ Engineering note
  ├─ Warranty policy
  └─ Authority grant
  │
  ▼
Canonical claims and records
  │
  ├─ Reported customer claims
  ├─ Technician observation and belief
  ├─ Laboratory measurement
  ├─ Engineering qualification
  ├─ Candidate identity resolution for J. Morgan
  ├─ Candidate term grounding for “water” / “flood”
  ├─ Evidence relations
  ├─ Conflict or alternative-cause structure
  ├─ Finding
  ├─ Decision
  ├─ Time anchors
  ├─ Transition receipts
  └─ Projection contracts
  │
  ▼
Governed projections
  │
  ├─ Internal claims graph
  ├─ Workflow action payload
  ├─ Customer explanation
  ├─ Auditor trace
  └─ AI retrieval context
```

***

## Step 1 — Establish the implementation boundary

### Choose the canonical layer

A practical first implementation can use:

| Concern | Suggested implementation |
|---|---|
| Canonical semantic store | PostgreSQL or another relational system |
| Source artifacts | Object storage with immutable content hashes |
| Controlled vocabulary | Versioned relational tables or RDF/SKOS registry |
| Graph serving layer | Neo4j, Neptune, Memgraph, or another property graph |
| Search and retrieval | OpenSearch, Elasticsearch, or equivalent |
| Vector retrieval | Managed vector store or vector extension, always treated as a projection |
| Policy and authority | Canonical relational resources linked to UMS |
| Workflow execution | Separate workflow engine fed by governed Decision payloads |
| Semantic CI | SQL assertions, unit tests, fixture bundles, and pipeline checks |

The selection is local. The architecture is not.

```text
Canonical meaning:
  owned and governed.

Graph/search/vector:
  rented or operated as projections.

Workflow:
  consumes authorized Decisions, not raw evidence.

AI:
  consumes audience- and purpose-bounded contexts, not arbitrary
  canonical dumps.
```

### Minimum repository shape

```text
semantic-system/
  canonical/
    schema/
    migrations/
    vocabulary/
    profiles/
    policies/
    authority/
  compilers/
    prose/
    structured/
  projections/
    claims_graph/
    customer_explanation/
    workflow/
    rag_context/
  guards/
    sql/
    application/
  fixtures/
    valid/
    invalid/
    adversarial/
  tests/
    unit/
    integration/
    semantic/
  docs/
    projection_contracts/
    fidelity_contracts/
    decision_records/
```

***

## Step 2 — Define the active Semantic Profile

The implementation should not begin by parsing documents. It should begin by declaring the local semantic constitution.

```text
Profile:
  WarrantyClaimsProfile v3.0

Scope:
  Consumer appliance warranty claims.

Purpose:
  Preserve source claims, evaluate evidence, create authorized Findings
  and Decisions, generate customer-safe explanations, and support appeal.

Effective:
  January 1, 2026 onward.
```

### Allowed predicates

```text
REPORT
OBSERVE
BELIEVE
MEASURE
ASSESS
GROUND
FIND
DECIDE
RETRACT
SUPERSEDE
PROJECT
```

### Required roles

```text
REPORT:
  AGENT
  CONTENT

OBSERVE:
  AGENT
  THEME
  ATTRIBUTE or CONTENT

BELIEVE:
  EXPERIENCER
  CONTENT

MEASURE:
  AGENT
  THEME
  ATTRIBUTE
  VALUE

FIND:
  AUTHORITY
  CONTENT or CONCLUSION

DECIDE:
  AUTHORITY
  THEME
  POLICY_BASIS
  REMEDY
```

### Required transition conditions

```text
Candidate identity → accepted identity:
  Requires authoritative source or authorized review.

Candidate grounding → accepted grounding:
  Requires active vocabulary version and profile-permitted basis.

Evidence → accepted Finding:
  Requires evidence trace, active authority, review procedure,
  and no unresolved mandatory conflict.

Finding → issued Decision:
  Requires active policy, valid authority, decision scope,
  remedy, effective time, and required eligibility evidence.

Decision → customer output:
  Requires active ProjectionContract, Fidelity Contract,
  qualified rendering, and output receipt.
```

### Policy-specific rule

```text
APPROVE_REFUND requires:
  - an active accepted Finding that manufacturing defect is likely,
  - policy clause 4.2 active at Decision time,
  - eligibility conditions,
  - authority scope sufficient for amount and claim type,
  - no blocking unresolved conflict,
  - customer projection contract for notification.
```

***

## Step 3 — Ingest and version source artifacts

Each source gets a stable identity and immutable version reference.

```sql
CREATE TABLE source_document (
  document_id TEXT PRIMARY KEY,
  document_type TEXT NOT NULL,
  source_system TEXT NOT NULL,
  source_locator TEXT,
  content_hash TEXT NOT NULL,
  authored_at TIMESTAMPTZ,
  received_at TIMESTAMPTZ NOT NULL,
  source_status TEXT NOT NULL
);
```

### Example source records

| Document ID | Type | Authored or recorded | Received | Hash |
|---|---|---:|---:|---|
| DOC-CUST-001 | Customer email | 2026-04-05 10:12 CDT | 2026-04-05 10:13 CDT | `sha256:...a1` |
| DOC-TECH-001 | Technician report | 2026-04-07 16:30 CDT | 2026-04-07 16:42 CDT | `sha256:...b2` |
| REC-LAB-TR17 | Structured lab record | 2026-04-14 09:08 CDT | 2026-04-14 09:10 CDT | `sha256:...c3` |
| DOC-ENG-001 | Engineering note | 2026-04-16 14:20 CDT | 2026-04-16 14:24 CDT | `sha256:...d4` |
| POL-WARR-V3 | Warranty policy | 2026-01-01 00:00 CDT | 2026-01-01 00:00 CDT | `sha256:...e5` |
| AUTH-RAO-2026 | Authority grant | 2026-01-01 00:00 CDT | 2026-01-01 00:00 CDT | `sha256:...f6` |

### Why this comes first

Every later claim, evidence item, Finding, Decision, and explanation must be able to return to a stable source version.

A URL alone is not enough.

```text
Documents change.

Emails are edited or re-exported.

Files are replaced.

Policy portals update.

Structured records are corrected.

Object storage versions expire.
```

The source identity plus content hash preserves the artifact that the system actually used.

***

## Step 4 — Compile prose into canonical claims

The prose compiler produces source-grounded candidate semantic records, not direct world facts.

### Customer email compilation

#### Source span

```text
SP-CUST-001-A:
  “My blender stopped working after water entered the lower storage room.”

SP-CUST-001-B:
  “J. Morgan approved my refund.”
```

#### Canonical claims

```text
S-CUST-001:
  REPORT
    AGENT → customer mention
    CONTENT → S-CUST-002
  Source span → SP-CUST-001-A

S-CUST-002:
  STOP_WORKING
    THEME → blender mention
    TIME → after water-entry event
  Source mode → embedded reported content

S-CUST-003:
  REPORT
    AGENT → customer mention
    CONTENT → S-CUST-004
  Source span → SP-CUST-001-B

S-CUST-004:
  APPROVE_REFUND
    AUTHORITY → “J. Morgan” mention
    THEME → refund request
  Source mode → embedded reported content
```

The system has not asserted:

```text
The blender failed.

Water entry caused the failure.

J. Morgan is a real authority.

A refund was approved.
```

It has preserved that the customer reported those things.

### Technician report compilation

#### Source spans

```text
SP-TECH-001-A:
  “Scorch marks were observed near the heating element.”

SP-TECH-001-B:
  “The technician believes the heating element may have failed before delivery.”
```

#### Canonical claims

```text
S-TECH-001:
  OBSERVE
    AGENT → technician-9
    THEME → heating-element-44
    ATTRIBUTE → scorch-marks
  Source span → SP-TECH-001-A

S-TECH-002:
  BELIEVE
    EXPERIENCER → technician-9
    CONTENT → S-TECH-003
  Source span → SP-TECH-001-B

S-TECH-003:
  POSSIBLE
    CONTENT → S-TECH-004

S-TECH-004:
  FAIL
    THEME → heating-element-44
    TIME → before-delivery
```

The technician’s belief and modality remain intact.

### Engineering note compilation

```text
S-ENG-001:
  ASSESS
    AGENT → engineering reviewer
    CONTENT → S-ENG-002

S-ENG-002:
  POSSIBLE
    CONTENT → S-ENG-003

S-ENG-003:
  CONTRIBUTE
    CAUSE → external-water-exposure
    EFFECT → heating-element-failure
```

The system preserves:

```text
Water exposure cannot be excluded.
```

It does not assert water exposure occurred or caused failure.

***

## Step 5 — Compile the structured laboratory record

The structured compiler maps source fields to canonical roles with field lineage.

### Input record

```text
test_id:
  TR-17

component_id:
  HE-44

metric:
  winding resistance

value:
  0.4

unit:
  ohm

expected_range:
  1.1–1.5 ohm

operator:
  tech-9

recorded_at:
  2026-04-14 09:08 CDT
```

### Canonical measurement claim

```text
S-LAB-001:
  MEASURE
    AGENT → technician-9
    THEME → heating-element-44
    ATTRIBUTE → winding-resistance
    VALUE → 0.4 ohm
    TIME → 2026-04-14 09:08 CDT
    INSTRUMENT → laboratory-test-system
```

### Field lineage

```text
REC-LAB-TR17.component_id
  → S-LAB-001.THEME

REC-LAB-TR17.metric
  → S-LAB-001.ATTRIBUTE

REC-LAB-TR17.value + unit
  → S-LAB-001.VALUE

REC-LAB-TR17.operator
  → S-LAB-001.AGENT

REC-LAB-TR17.recorded_at
  → S-LAB-001.TIME
```

### Structured compiler receipt

```text
TR-COMP-STRUCT-001:
  Transition:
    COMPILE_STRUCTURED_RECORD

  Input:
    REC-LAB-TR17

  Output:
    S-LAB-001

  Profile:
    WarrantyClaimsProfile v3.0

  Mapping:
    LabRecordSchema v4

  Validation:
    metric code valid
    unit compatible
    required fields complete
    source record hash present

  Result:
    succeeded
```

The result is a source-grounded measurement claim. It is not yet a Finding.

***

## Step 6 — Resolve identities and ground terms

### J. Morgan remains a candidate

The customer’s statement contains `J. Morgan`.

```text
Resolution Case:
  RC-JMORGAN-001

Purpose:
  Identify alleged refund approver.

Candidates:
  Jane R. Morgan
    score: 0.72
    evidence:
      name match, warranty operations department

  James Morgan
    score: 0.24
    evidence:
      name match only

  John Morgan
    score: 0.04
    evidence:
      name match only

Status:
  unresolved
```

No Decision can rely on that reported approval.

### Ground “water” carefully

The customer described water entering the storage room. Candidate term groundings may include:

```text
TG-WATER-001:
  surface term:
    water

  candidate concepts:
    policy.water_damage.flood.v3
    policy.water_damage.surface_intrusion.v2
    facility.incident.water_entry.v1

  status:
    unresolved

  basis:
    customer language only
```

The system does not set:

```text
cause = flood
```

It preserves possible interpretations for later evidence and policy review.

***

## Step 7 — Create evidence items and relationships

The evidence layer states how material bears on a potential conclusion.

### Evidence inventory

```text
E-01:
  Technician observation of scorch marks.
  Source:
    S-TECH-001.

E-02:
  Laboratory measurement of 0.4 ohm resistance.
  Source:
    S-LAB-001.

E-03:
  Engineering assessment that external water exposure cannot be excluded.
  Source:
    S-ENG-001 through S-ENG-003.

E-04:
  Customer report of water entering storage room.
  Source:
    S-CUST-001 through S-CUST-002.

E-05:
  Customer report that J. Morgan approved refund.
  Source:
    S-CUST-003 through S-CUST-004.
```

### Candidate explanatory claims

```text
H-DEFECT:
  Manufacturing defect likely contributed to heating-element failure.

H-WATER:
  External water exposure likely contributed to heating-element failure.
```

At this point, they are hypotheses, not Findings.

### Typed evidence relations

```text
E-01 ──SUPPORTS──► H-DEFECT

E-02 ──SUPPORTS──► H-DEFECT

E-03 ──QUALIFIES──► H-DEFECT

E-04 ──SUPPORTS──► H-WATER

H-DEFECT ──ALTERNATIVE_TO──► H-WATER

E-05 ──REPORTS──► prior-approval allegation
```

### Why this matters

The system can now represent:

```text
Evidence supporting manufacturing defect.

Evidence that water exposure remains possible.

A customer allegation of prior approval.

An unresolved conflict among potential causes.
```

It does not need to pretend that one input has already won.

***

## Step 8 — Validate authority before acceptance or action

### Quality-review authority

Assume a quality reviewer has authority to accept cause-related Findings.

```text
Authority Grant:
  AG-QUALITY-2026

Actor:
  Quality reviewer role

Permitted action:
  ACCEPT_CAUSE_FINDING

Scope:
  Consumer appliance warranty claims

Effective:
  2026-01-01 through 2026-12-31
```

### Refund authority

```text
Authority Grant:
  AG-RAO-2026

Actor:
  A. Rao

Permitted action:
  APPROVE_REFUND

Scope:
  Consumer appliance warranty claims
  Amount under $5,000
  United States region
  Non-escalated cases

Effective:
  2026-01-01 through 2026-12-31
```

### J. Morgan claim

The system checks:

```text
Is J. Morgan resolved?

No.

Is an accepted Decision with valid authority already in the workflow system?

Not yet.

Result:
  The customer’s statement remains a reported claim.
```

It is not used to establish that the refund has already been approved.

***

## Step 9 — Create an authorized Finding

The evidence packet is routed to a valid quality reviewer.

### Finding

```text
Finding:
  F-88

Case:
  WC-44

Conclusion:
  The available evidence supports a likely manufacturing defect
  affecting heating element HE-44.

Qualifier:
  External water exposure remains a possible contributing factor
  but is not accepted as the primary cause on the current record.

Basis:
  E-01:
    Technician observation.

  E-02:
    Laboratory measurement.

  E-03:
    Engineering qualification.

Authority:
  AG-QUALITY-2026

Accepted:
  2026-04-22 15:20 CDT

Status:
  accepted
```

### Finding receipt

```text
TR-FINDING-88:
  Transition:
    CREATE_FINDING

  Inputs:
    E-01, E-02, E-03
    WarrantyClaimsProfile v3.0
    Procedure Q-17

  Output:
    F-88

  Authority:
    AG-QUALITY-2026

  Validation:
    source basis present
    evidence relations present
    mandatory conflict reviewed
    authority active
    policy profile valid

  Result:
    succeeded
```

### What has changed

The system can now say, internally:

```text
An authorized reviewer accepted that manufacturing defect is likely
on the current evidence.
```

It still should not say:

```text
Manufacturing defect definitely caused the damage.

Water exposure did not occur.

The customer’s prior-approval allegation was correct.
```

***

## Step 10 — Create an authorized Decision

The system evaluates the policy, Finding, eligibility, refund amount, and authority.

### Eligibility record

```text
ELIG-44:
  Product:
    covered appliance.

  Purchase date:
    within warranty period.

  Claim amount:
    $249.99.

  Required documents:
    complete.

  Status:
    eligible.
```

### Decision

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
  Eligibility ELIG-44
  Warranty policy clause 4.2

Authority:
  AG-RAO-2026

Decided:
  2026-04-23 09:14 CDT

Effective:
  2026-04-23 09:14 CDT

Status:
  issued

Appeal path:
  Customer may request review within 30 days.
```

### Decision receipt

```text
TR-DECISION-11:
  Transition:
    ISSUE_DECISION

  Inputs:
    F-88
    ELIG-44
    policy clause 4.2
    AG-RAO-2026

  Output:
    D-11

  Validation:
    Finding accepted and current
    policy active at Decision time
    amount within authority scope
    eligibility satisfied
    appeal path present
    no blocking unresolved conflict

  Result:
    succeeded
```

***

## Step 11 — Produce governed projections

### Internal claims graph

The graph projection can now materialize:

```text
WC-44 ──HAS_ISSUED_DECISION──► APPROVE_REFUND

Damage-42 ──HAS_ACCEPTED_CAUSE──► ManufacturingDefect

D-11 ──BASED_ON_FINDING──► F-88

F-88 ──SUPPORTED_BY──► E-01
F-88 ──SUPPORTED_BY──► E-02
F-88 ──QUALIFIED_BY──► E-03
```

Every edge records:

```text
projection ID

canonical basis

generation receipt

current status

validity interval
```

The graph does not expose:

```text
Damage ──CAUSED_BY──► ManufacturingDefect
```

because that would be stronger than the governed Finding.

### Workflow payload

The workflow system receives only the action it needs.

```json
{
  "decision_id": "D-11",
  "action": "ISSUE_REFUND",
  "claim_id": "WC-44",
  "amount": 249.99,
  "currency": "USD",
  "payment_method": "original_payment_method",
  "effective_at": "2026-04-23T09:14:00-05:00",
  "authority_reference": "AG-RAO-2026",
  "transition_receipt": "TR-DECISION-11"
}
```

It does not receive the full evidence graph unless that is required for its purpose.

### RAG or AI context

The AI system receives a bounded projection:

```text
Allowed:
  Issued Decision D-11.
  Customer-safe summary of Finding F-88.
  Policy clause 4.2.
  Appeal path.

Excluded:
  Candidate identity alternatives.
  Internal engineering notes.
  Drafts.
  Third-party data.
  Source content outside customer scope.
```

The AI is never asked to decide the case from raw evidence when an authorized Decision already exists.

***

## Step 12 — Generate a customer explanation

### Customer ProjectionContract

```text
Projection Contract:
  PC-CUSTOMER-REFUND-v2

Audience:
  Customer associated with WC-44.

Purpose:
  Explain issued Decision and appeal path.

Allowed basis:
  D-11.
  Customer-safe summary of F-88.
  Policy clause 4.2.

Required:
  Disposition.
  Remedy.
  Effective date.
  Reason.
  Appeal route.

Excluded:
  Internal engineering notes.
  Candidate identity resolution.
  Third-party information.
  Security metadata.
  Draft reviewer deliberations.
```

### Fidelity Contract

```text
Preserve:
  Decision posture.
  Policy basis.
  Finding qualification.
  Remedy.
  Appeal path.

Declare loss:
  Full evidence detail.
  Internal dispute analysis.
  Source spans.
  Candidate alternatives.
  Internal staff identities.
```

### Qualified rehydration

Correct output:

> Your refund of $249.99 was approved under warranty clause 4.2. After review, the available evidence supported a likely manufacturing defect. You may request a review within 30 days.

The language preserves:

```text
Decision:
  approved.

Policy:
  clause 4.2.

Finding:
  likely, not certain.

Audience boundary:
  internal evidence details omitted.
```

### Customer output receipt

```text
TR-CUSTOMER-OUTPUT-11:
  Transition:
    GENERATE_CUSTOMER_EXPLANATION

  Inputs:
    D-11
    customer-safe Finding summary F-88
    PC-CUSTOMER-REFUND-v2
    CustomerRefundExplanation Fidelity Contract v2

  Output:
    OUT-CUSTOMER-11

  Validation:
    required fields present
    no restricted content
    no candidate identity leakage
    no semantic strengthening
    appeal path present

  Result:
    succeeded
```

***

## Step 13 — Rehydrate through the explanation ladder

### Customer-facing ladder

```text
Level 1:
  Your refund was approved.

Level 2:
  It was approved under warranty clause 4.2.

Level 3:
  After review, the available evidence supported a likely
  manufacturing defect.

Level 4:
  You may request a review within 30 days.

Level 5:
  Authorized staff can inspect the Decision, Finding, evidence,
  policy version, authority, source records, and audit receipts.
```

### Internal reviewer ladder

```text
Decision D-11
  → Finding F-88
  → Evidence E-01, E-02, E-03
  → Source claims and spans
  → Candidate groundings
  → Authority grants
  → Policy clause 4.2
  → Compiler receipts
  → Finding receipt
  → Decision receipt
  → Customer projection receipt
```

This makes the answer challengeable without exposing restricted material to the wrong audience.

***

## Step 14 — Add the semantic guard battery

The walkthrough is incomplete until it can fail safely.

### Guard 1 — No silent promotion

```text
Fixture:
  Customer says J. Morgan approved refund.

Forbidden:
  Create issued Decision based only on customer report.

Expected:
  Guard fails.
```

### Guard 2 — No candidate authority

```text
Fixture:
  J. Morgan identity remains unresolved.

Forbidden:
  Use J. Morgan as valid authority.

Expected:
  Guard fails.
```

### Guard 3 — No causal overstatement

```text
Fixture:
  Finding says manufacturing defect likely.

Forbidden graph edge:
  Damage ──CAUSED_BY──► ManufacturingDefect.

Allowed graph edge:
  Damage ──HAS_ACCEPTED_CAUSE──► ManufacturingDefect,
  basis = F-88.
```

### Guard 4 — No future evidence in past Decision

```text
Fixture:
  Decision dated April 13.
  Lab record received April 14.

Forbidden:
  Use laboratory record as April 13 Decision basis.

Expected:
  Guard fails.
```

### Guard 5 — No output leakage

```text
Fixture:
  Customer explanation includes:
  “Engineering reviewer R. Smith believed...”

Forbidden:
  Internal identity or note content under customer contract.

Expected:
  Guard fails.
```

### Guard 6 — No rendering strengthening

```text
Fixture:
  Technician believes heating element may have failed.

Forbidden:
  “The heating element failed before delivery.”

Allowed:
  “The technician reported a belief that the heating element may
  have failed before delivery.”
```

### Guard 7 — No stale projection

```text
Fixture:
  F-88 superseded by F-99.

Forbidden:
  HAS_ACCEPTED_CAUSE edge still cites F-88 as active.

Expected:
  Guard fails until projection refreshes or invalidates the edge.
```

***

## Reference implementation sequence

A developer should implement in this order.

```text
1. Canonical IDs, source artifacts, hashes, and source spans.

2. Synapse and participant-binding schema.

3. Controlled predicate and role vocabulary.

4. Semantic Profile and profile validation.

5. Prose compiler and structured compiler receipts.

6. Identity aliases, candidate resolution, and grounding.

7. Evidence items, typed links, and uncertainty records.

8. Authority grants and time anchors.

9. Findings and Decisions.

10. Correction, lifecycle, and transition receipts.

11. Projection fidelity contracts and audience contracts.

12. Graph, API, workflow, search, and AI projections.

13. Qualified rendering and explanation ladders.

14. Semantic CI with both valid and adversarial fixtures.
```

Do not start with graph visualization or LLM summarization. Those become much safer and easier after the canonical transition model exists.

***

## Common implementation questions

### Can a team build this incrementally?

Yes. Start with the smallest slice that protects your highest-consequence transition.

For the warranty walkthrough, that minimum slice is:

```text
Source artifacts and spans.

Canonical claims.

Evidence relations.

Authority grants.

Finding.

Decision.

Customer ProjectionContract.

Transition receipts.

No-silent-promotion and no-decision-without-authority guards.
```

Add ontology, full identity resolution, graph projection, and AI context once the core path is reliable.

### Do we need all thirty patterns on day one?

No.

The catalog is not a mandate to over-model. It is a menu of distinctions that become necessary when a system faces particular questions or consequences.

A low-consequence product catalog might need only:

```text
P-08 Canonical Identity and Alias
P-10 Dictionary Grounding
P-23 Convenience Relation Projection
```

A regulated claims or decision system will need most of the catalog.

### Is this just event sourcing?

No. Event sourcing can preserve operational changes. This architecture also preserves:

```text
Source stance.

Nested claims.

Identity candidates.

Term grounding.

Evidence and conflict.

Authority.

Findings.

Audience-specific projections.

Qualified language.

Semantic invariants.
```

Event sourcing can be part of the implementation, especially for receipts and lifecycle history.

### Can an LLM replace the compilers?

An LLM can assist with extraction, candidate grounding, summarization, and retrieval. It should not bypass canonical structures.

Treat model output as:

```text
Candidate extraction.

Candidate identity match.

Candidate grounding.

Candidate summary.

Candidate explanation draft.
```

Then apply profile rules, evidence requirements, authority boundaries, projection contracts, and semantic guards.

### What is the first production milestone?

A practical milestone is:

> **For one high-value decision type, every issued Decision can rehydrate to its policy, authority, Finding, evidence, source basis, relevant times, projection contract, and transition receipts—and semantic CI blocks the known ways that chain can be broken.**

That is the point where the system has moved from data integration to accountable semantic operation.
---

*Part of [Knowledge Graph Design Patterns](README.md).*
