# Volume II — Identity and Grounding

*Pattern Card Library — volume 2 of 6*


This volume supplies the next five implementation-grade cards in the thirty-pattern catalog. It governs the transition from **source forms**—names, identifiers, labels, terms, abbreviations, codes, and lexical expressions—to **controlled semantic references**.

A source may say:

```text
Jane R. Morgan
J. Morgan
C-4481
Account holder
the customer
```

These do not automatically identify one canonical person.

A source may say:

```text
flood
water event
inundation
surface-water intrusion
```

These do not automatically mean one governed concept.

A vector similarity score, lookup match, ontology class, or LLM extraction can suggest a candidate. It cannot by itself establish canonical identity or meaning.

> **Grounding is a governed transition from expression to reference. It is not a string-matching convenience.**

This volume covers:

```text
P-08 Canonical Identity and Alias
P-09 Candidate Entity Resolution
P-10 Dictionary Grounding
P-11 Semantic Profile
P-12 Ontology Adoption Gate
```

***

## In this volume

- [P-08 — Canonical Identity and Alias](#p-08--canonical-identity-and-alias)
- [P-09 — Candidate Entity Resolution](#p-09--candidate-entity-resolution)
- [P-10 — Dictionary Grounding](#p-10--dictionary-grounding)
- [P-11 — Semantic Profile](#p-11--semantic-profile)
- [P-12 — Ontology Adoption Gate](#p-12--ontology-adoption-gate)

## P-08 — Canonical Identity and Alias
### Separate the Referent from Its Names

#### Classification

```text
Family:
  Identity and Grounding

Pattern type:
  Canonical identity pattern

Primary transition protected:
  Source identifier or label → stable referent

Unauthorized transition refused:
  Same string → same entity
  Different string → different entity
```

### One-line purpose

Represent a durable referent separately from the source-specific names, labels, identifiers, aliases, and mentions through which it appears.

### Trigger

Use this pattern when one real or conceptual referent may have:

```text
Multiple names.

Source-system IDs.

Historical names.

Abbreviations.

Transliterations.

Legal and trading names.

Display labels.

Product SKUs.

Policy versions.

Human mentions.

Identifiers that can be reused or corrected.
```

### Problem

A user appears in three systems.

```text
CRM:
  Jane R. Morgan
  customer_id: C-4481

Billing:
  J. Morgan
  account: 77-102

Support:
  Jane Morgan
  case requestor: jane.m@example.org
```

A weak implementation makes one label the key.

```text
name = "Jane Morgan"
```

That fails as soon as:

```text
Names vary.

Names change.

Names collide.

Systems reuse IDs.

An entity has legal, preferred, translated, and historical names.

A record is de-duplicated, merged, split, or corrected.
```

### Why the simple model fails

A source identifier is evidence about identity. It is not necessarily identity itself.

```text
Customer ID C-4481
```

may be:

```text
Local to one CRM.

Reassigned.

Merged after deduplication.

Incorrectly entered.

Valid only over an interval.

A record rather than a person.
```

Likewise, a label is not a canonical key.

```text
Jane Morgan
```

may refer to more than one person. A single person may appear under many variations.

The system must preserve two different things:

```text
Canonical identity:
  The governed referent used by the semantic system.

Alias or source identifier:
  A source-local expression or identifier associated with that referent.
```

### Minimum semantic form

```text
CanonicalEntity
  canonical_id
  entity class
  lifecycle status

Alias
  alias_id
  alias value
  alias type
  source system or namespace
  validity interval where needed
  evidence or authority basis
  resolution status

AliasAssignment
  alias → canonical entity
  assignment basis
  status
```

The assignment may itself remain a candidate under P-09.

### Canonical example

```text
Canonical Entity:
  person:customer-847
  class: Person
  status: active

Aliases:
  alias-1:
    “Jane R. Morgan”
    type: legal-name
    source: CRM
    assigned to: person:customer-847

  alias-2:
    “J. Morgan”
    type: display-name
    source: Billing
    assigned to: person:customer-847

  alias-3:
    “C-4481”
    type: source-record-id
    namespace: crm.example/customer
    assigned to: person:customer-847

  alias-4:
    “77-102”
    type: account-number
    namespace: billing.example/account
    assigned to: account:billing-77-102
```

The account identifier is not necessarily a person identifier. The model preserves the distinction.

### What it preserves

```text
Stable canonical reference.

Many names for one referent.

One name used by multiple possible referents.

Source-local identifiers.

Identifier namespace.

Alias type.

Temporal validity.

Historical name changes.

Evidence and status of identity assignments.
```

### What it does not establish

Canonical Identity and Alias does not establish:

```text
That two similar aliases identify the same referent.

That an alias assignment is current.

That an entity is authorized to act.

That an entity’s claims are true.

That a source identifier is globally unique.

That a person and an account are the same resource type.
```

### Why it matters

Identity is the foundation under grounding, evidence, authority, time, Decision, and projection.

If a system merges identities incorrectly, later reasoning may become dangerous.

```text
Wrong customer receives another customer’s explanation.

A support claim is attached to the wrong account.

A sanction or fraud signal is attached to the wrong person.

An authority is mistaken for another official with the same name.

A medical observation is attached to the wrong patient.
```

A system that cannot distinguish canonical identity from aliases will eventually confuse referents.

### Cost

```text
Canonical ID governance.

Alias storage and indexing.

Namespace management.

Temporal validity management.

Merge and split procedures.

Candidate-resolution workflow.

Privacy and disclosure rules for aliases.
```

### When not to use

Do not create a canonical identity layer merely to rename a stable, self-contained, low-consequence local key.

```text
A temporary UI session identifier.

A one-time file-upload token.

An ephemeral cache key.
```

Use the pattern when identity must persist across sources, time, inference, decisions, or audience projections.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE canonical_entity (
  entity_id TEXT PRIMARY KEY,
  entity_type TEXT NOT NULL,
  lifecycle_status TEXT NOT NULL,
  created_at TEXT NOT NULL
);

CREATE TABLE alias (
  alias_id TEXT PRIMARY KEY,
  alias_value TEXT NOT NULL,
  alias_type TEXT NOT NULL,
  namespace TEXT,
  source_system TEXT,
  valid_from TEXT,
  valid_to TEXT
);

CREATE TABLE alias_assignment (
  assignment_id TEXT PRIMARY KEY,
  alias_id TEXT NOT NULL REFERENCES alias(alias_id),
  entity_id TEXT NOT NULL REFERENCES canonical_entity(entity_id),
  assignment_status TEXT NOT NULL,
  basis_resource_id TEXT,
  authority_id TEXT,
  effective_from TEXT,
  effective_to TEXT
);
```

#### Property graph

```cypher
(:CanonicalEntity {
  id: "person:customer-847",
  type: "Person",
  lifecycleStatus: "active"
})
  <-[:ALIASES {
    assignmentId: "assign-1",
    status: "accepted",
    sourceSystem: "CRM",
    aliasType: "legal-name"
  }]-
(:Alias {
  id: "alias-1",
  value: "Jane R. Morgan",
  namespace: "crm.example/customer"
})
```

#### RDF / semantic graph

```turtle
:customer847 a sgf:CanonicalEntity, foaf:Person ;
  sgf:lifecycleStatus sgf:Active .

:alias1 a sgf:Alias ;
  sgf:aliasValue "Jane R. Morgan" ;
  sgf:aliasType sgf:LegalName ;
  sgf:namespace "crm.example/customer" .

:assignment1 a sgf:AliasAssignment ;
  sgf:alias :alias1 ;
  sgf:assignedEntity :customer847 ;
  sgf:assignmentStatus sgf:Accepted ;
  prov:wasDerivedFrom :crmRecord4481 .
```

#### TypeDB

```typeql
define
canonical-entity sub entity,
  owns canonical-id,
  owns entity-type,
  owns lifecycle-status;

alias sub entity,
  owns alias-id,
  owns alias-value,
  owns alias-type,
  owns namespace;

alias-assignment sub relation,
  relates alias,
  relates entity,
  owns assignment-status,
  owns basis-resource-id;
```

### Good-case query

```sql
SELECT
  e.entity_id,
  e.entity_type,
  a.alias_value,
  a.alias_type,
  a.namespace,
  aa.assignment_status
FROM canonical_entity e
JOIN alias_assignment aa
  ON aa.entity_id = e.entity_id
JOIN alias a
  ON a.alias_id = aa.alias_id
WHERE e.entity_id = 'person:customer-847'
  AND aa.assignment_status = 'accepted';
```

Expected result:

```text
person:customer-847 | Person | Jane R. Morgan | legal-name      | crm.example/customer | accepted
person:customer-847 | Person | J. Morgan      | display-name    | billing.example      | accepted
person:customer-847 | Person | C-4481         | source-record-id| crm.example/customer | accepted
```

### Guard

```text
Guard:
  A source-local alias may not be treated as a canonical entity ID
  unless an accepted AliasAssignment identifies its canonical referent.
```

```sql
SELECT a.alias_id, a.alias_value
FROM alias a
LEFT JOIN alias_assignment aa
  ON aa.alias_id = a.alias_id
 AND aa.assignment_status = 'accepted'
WHERE a.alias_type = 'source-record-id'
  AND aa.assignment_id IS NULL;
```

Expected result:

```text
0 rows for aliases used in canonical joins or decisions
```

### Prove it can fire

```text
1. Insert a source-record ID alias, “C-9999,” with no accepted assignment.
2. Use that alias in a downstream canonical entity reference.
3. Run the guard.
4. Expect the alias to be returned.
5. Create an accepted AliasAssignment with source basis.
6. Run the guard.
7. Expect no row.
```

### Round-trip test

```text
Out:    the canonical id, its alias assignments, and the source basis
        for each accepted assignment.
Back:   rehydration resolves an alias back to its canonical id.
Result: same claim
Lost:   nothing for an accepted assignment. What must not round-trip
        is an unaccepted alias resolving to a canonical id — that
        would return a resolvable identifier for an identity nobody
        has decided, and the reader could not tell the two cases
        apart. "C-9999" resolving must mean it was accepted, and a
        candidate that was not must stay a candidate.
```

### Provenance requirement

```text
Minimum:   an AliasAssignment marked accepted, with a source basis
           naming where the alias was found
Source:    the source record the alias came from — a customer number,
           a registry key, a vendor code
Time:      recorded_at on the assignment, and the source record's own
           date where the alias is historical
Identity:  the alias resolves to exactly one canonical id once accepted
Absent ->  an alias with no accepted assignment is a mention, not an
           identity. It does not resolve to anything by default; it
           remains a string, and a downstream system that treats it as
           an identifier has performed the second of the six
           collapses without recording that it did so.
```

### Common failure modes

1. Unaccepted alias used in a canonical entity reference -> identity
   by convenience -> the guard in this card returns the alias
2. Alias assigned to two canonical ids -> the identifier stops being
   an identifier -> the guard returns the row
3. Assignment accepted with no source basis -> an identity nobody can
   trace to a record that asserted it -> the guard returns the row

### Canonical objects

```text
Creates:   alias and alias-assignment rows
Requires:  the canonical id the alias resolves to, and the source
           record the alias was observed in
Touches:   the canonical entity, by reference — an alias never renames
           the entity it points at
```

### Walkthrough

#### Input

```text
Support ticket:
  “Jane Morgan says order 77-102 arrived damaged.”
```

#### Incorrect implementation

```text
Create:
  Person(name = "Jane Morgan")

Attach:
  damaged-order claim to that Person.
```

This risks joining the ticket to the wrong Jane Morgan.

#### Pattern-based implementation

```text
1. Preserve the source mention:
   “Jane Morgan”

2. Preserve the account/order expression:
   “77-102”

3. Resolve the order identifier under the billing namespace:
   billing.example/account:77-102

4. Retrieve the customer relationship for that account through
   the source of record.

5. Create or confirm accepted AliasAssignments.

6. Attach the support claim to the canonical customer identity
   only if the assignment is accepted.

7. If identity remains uncertain, attach the claim to the
   source mention or candidate set rather than a canonical person.
```

### FAQ

#### Is a canonical ID a “real-world truth”?

No. It is a governed system reference to a referent. It must remain traceable to sources, assignments, authorities, and lifecycle history.

#### Can two canonical entities later merge?

Yes. The merge must be a governed lifecycle transition with retained prior identities, basis, authority, effective time, and projection impact.

#### Can one canonical entity later split?

Yes. A split is usually more dangerous than a merge because prior claims, Decisions, and projections may need re-evaluation. Preserve the historical identity state rather than silently moving all records.

#### Can an alias point to multiple entities?

Yes. That is exactly why alias value and canonical identity must remain separate. Use P-09 Candidate Entity Resolution until a governed basis resolves the assignment.

### Related patterns

```text
Required companion:
  P-09 Candidate Entity Resolution

Often paired with:
  P-03 Source-Span Anchor
  P-19 Multi-Clock Time Anchor
  P-20 Correction and Supersession Row

Supports:
  P-16 Authority Reference
  P-17 Finding Record
  P-18 Decision Record
  P-25 ProjectionContract
```

***

## P-09 — Candidate Entity Resolution
### Preserve a Possible Match Until It Is Actually Resolved

#### Classification

```text
Family:
  Identity and Grounding

Pattern type:
  Uncertainty and identity-resolution pattern

Primary transition protected:
  Mention or record → candidate canonical referent

Unauthorized transition refused:
  Similarity score → canonical identity
```

### One-line purpose

Represent competing entity-resolution hypotheses as candidates rather than silently merging records or attaching claims to a guessed referent.

### Trigger

Use this pattern when an incoming mention, record, or identifier might refer to more than one canonical entity.

Typical triggers include:

```text
Name matching.

Address matching.

Email reuse.

Phone-number changes.

Transliterated names.

OCR errors.

Abbreviations.

Partially redacted identifiers.

Conflicting source systems.

Duplicate records.

Probabilistic matching.

LLM or embedding suggestions.
```

### Problem

A source says:

> “J. Morgan approved the refund.”

The system contains:

```text
Jane R. Morgan
James Morgan
John Morgan
```

A similarity model produces:

```text
Jane R. Morgan: 0.72
James Morgan: 0.24
John Morgan: 0.04
```

A weak system chooses Jane and continues as if the identity is established.

That choice may contaminate:

```text
Authority assignments.

Findings.

Decisions.

Access controls.

Audit records.

Customer communications.
```

### Why the simple model fails

Similarity is evidence, not standing.

A high-confidence match may still be wrong because:

```text
The source is incomplete.

The source contains a typo.

Two people share a name.

The model’s training or feature assumptions are wrong.

The best match is not the correct match.

The correct entity is missing from the candidate pool.

The source identifier is stale or reused.
```

The system must preserve the difference between:

```text
Possible referent.

Most likely referent.

Accepted canonical identity.
```

### Minimum semantic form

```text
ResolutionCase
  source mention or source record
  resolution purpose
  candidate set
  method and feature basis
  status

CandidateAssignment
  candidate entity
  score or rank
  evidence basis
  candidate status

ResolutionOutcome
  accepted / rejected / unresolved
  authority and time where consequential
```

### Canonical example

```text
Resolution case:
  RC-77

Source mention:
  “J. Morgan”

Purpose:
  Identify alleged refund approver

Candidates:
  person:customer-847, Jane R. Morgan
    rank: 1
    score: 0.72
    basis: name similarity + department match

  person:employee-211, James Morgan
    rank: 2
    score: 0.24
    basis: name similarity

  person:employee-983, John Morgan
    rank: 3
    score: 0.04
    basis: name similarity

Status:
  unresolved
```

The claim remains attached to the source mention or resolution case. It does not attach to Jane as a canonical fact.

### What it preserves

```text
Competing identity hypotheses.

Candidate ranking.

Confidence or score.

Method version.

Evidence basis.

Human-review status.

Rejected candidates.

Unresolved state.

Authority and time of acceptance.
```

### What it does not establish

Candidate Entity Resolution does not establish:

```text
Identity.

Authority.

Truth of a claim associated with the mention.

Eligibility for a Decision.

Disclosure permission.

That the candidate pool was exhaustive.
```

### Why it matters

Identity errors are not ordinary data-quality defects. They can become:

```text
Privacy incidents.

Wrong-account actions.

Incorrect denials or approvals.

Misattributed authority.

Faulty risk decisions.

Incorrect medical or legal records.

Unreliable audit trails.
```

The candidate pattern contains uncertainty before uncertainty becomes a mistake.

> **A match score may help a reviewer decide. It must not pretend that the reviewer has already decided.**

### Cost

```text
Candidate-set storage.

Resolution workflow.

Review thresholds.

Model and feature provenance.

Additional query logic.

Potential temporary ambiguity in serving layers.
```

### When not to use

Do not create a candidate set where a durable, verified, governed identifier unambiguously resolves the entity.

```text
A cryptographically signed employee identity token.

A current authoritative patient identifier in a verified clinical source.

A validated internal canonical ID.
```

Even then, preserve source and validity context where consequences warrant it.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE resolution_case (
  resolution_case_id TEXT PRIMARY KEY,
  source_resource_id TEXT NOT NULL,
  resolution_purpose TEXT NOT NULL,
  resolution_status TEXT NOT NULL,
  method_version TEXT,
  created_at TEXT NOT NULL
);

CREATE TABLE resolution_candidate (
  candidate_id TEXT PRIMARY KEY,
  resolution_case_id TEXT NOT NULL REFERENCES resolution_case(resolution_case_id),
  entity_id TEXT NOT NULL REFERENCES canonical_entity(entity_id),
  rank_value INTEGER,
  score_value REAL,
  basis_resource_id TEXT,
  candidate_status TEXT NOT NULL
);

CREATE TABLE resolution_outcome (
  outcome_id TEXT PRIMARY KEY,
  resolution_case_id TEXT NOT NULL REFERENCES resolution_case(resolution_case_id),
  accepted_entity_id TEXT REFERENCES canonical_entity(entity_id),
  outcome_status TEXT NOT NULL,
  authority_id TEXT,
  effective_at TEXT
);
```

#### Property graph

```cypher
(:ResolutionCase {
  id: "RC-77",
  purpose: "identify-refund-approver",
  status: "unresolved",
  methodVersion: "resolver-3.1"
})
  -[:HAS_CANDIDATE {
    rank: 1,
    score: 0.72,
    status: "open"
  }]->
(:CanonicalEntity {
  id: "person:customer-847",
  label: "Jane R. Morgan"
})
```

#### RDF

```turtle
:resolution77 a sgf:ResolutionCase ;
  sgf:resolutionPurpose sgf:IdentifyRefundApprover ;
  sgf:resolutionStatus sgf:Unresolved ;
  sgf:methodVersion "resolver-3.1" ;
  sgf:hasCandidate :candidate77a .

:candidate77a a sgf:ResolutionCandidate ;
  sgf:candidateEntity :customer847 ;
  sgf:scoreValue 0.72 ;
  sgf:rankValue 1 ;
  sgf:candidateStatus sgf:Open .
```

#### TypeDB

```typeql
define
resolution-case sub entity,
  owns resolution-case-id,
  owns resolution-purpose,
  owns resolution-status;

resolution-candidate sub relation,
  relates resolution-case,
  relates candidate-entity,
  owns score-value,
  owns rank-value,
  owns candidate-status;
```

### Good-case query

```sql
SELECT
  rc.resolution_case_id,
  rc.resolution_status,
  ce.entity_id,
  a.alias_value AS candidate_name,
  cand.rank_value,
  cand.score_value,
  cand.candidate_status
FROM resolution_case rc
JOIN resolution_candidate cand
  ON cand.resolution_case_id = rc.resolution_case_id
JOIN canonical_entity ce
  ON ce.entity_id = cand.entity_id
LEFT JOIN alias_assignment aa
  ON aa.entity_id = ce.entity_id
 AND aa.assignment_status = 'accepted'
LEFT JOIN alias a
  ON a.alias_id = aa.alias_id
 AND a.alias_type = 'legal-name'
WHERE rc.resolution_case_id = 'RC-77'
ORDER BY cand.rank_value;
```

### Guard

```text
Guard:
  A claim, Finding, Decision, or authority reference may not use a
  candidate entity as a resolved canonical identity unless the
  ResolutionOutcome is accepted for that purpose and time.
```

```sql
SELECT
  rc.resolution_case_id,
  ro.outcome_status,
  c.entity_id
FROM resolution_case rc
JOIN resolution_candidate c
  ON c.resolution_case_id = rc.resolution_case_id
LEFT JOIN resolution_outcome ro
  ON ro.resolution_case_id = rc.resolution_case_id
WHERE c.candidate_status IN ('open', 'candidate')
  AND EXISTS (
    SELECT 1
    FROM downstream_canonical_use dcu
    WHERE dcu.entity_id = c.entity_id
      AND dcu.source_resource_id = rc.source_resource_id
  )
  AND COALESCE(ro.outcome_status, 'unresolved') <> 'accepted';
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Use Jane R. Morgan as the authority on a Decision based only on
   candidate RC-77.

2. Run the guard.

3. Expect one violation.

4. Either:
   - obtain an authoritative identity basis and record an accepted
     ResolutionOutcome, or
   - retain the Decision as pending identity confirmation.

5. Run the guard again.

6. Expect zero violations.
```

### Round-trip test

```text
Out:    the candidate set, its scores, and the ResolutionOutcome —
        either an accepted resolution or an explicit pending state.
Back:   rehydration reconstructs "these were candidates, this is what
        was decided about them, by whom."
Result: same claim
Lost:   the scores, unless the scoring trace is stored. The candidates
        and the outcome both survive a projection; the reason the top
        candidate lost does not. That matters because the next reviewer
        will ask why, and "the ranking said so" is not an answer to a
        question about a person.
```

### Provenance requirement

```text
Minimum:   candidate rows with their scores, and a ResolutionOutcome
           that is either accepted-with-authority or explicitly pending
Source:    the resolver that produced the candidates, and — for an
           accepted outcome — the human or authority that decided it
Time:      resolved_at, and the source record's date per candidate
Identity:  candidates are mentions; only an accepted outcome produces a
           canonical id
Absent ->  a candidate set with no outcome is not an unresolved
           identity — it is an absent one, and the difference is
           exactly this pattern's subject. Without the outcome row
           there is nothing to review and nothing to appeal, and a
           downstream consumer cannot tell a pending decision from a
           decision nobody made.
```

### Common failure modes

1. Highest-scoring candidate promoted to identity without an accepted
   outcome -> a likely match becomes a person -> the guard in this card
   returns the violation
2. Candidates stored without scores -> the resolution cannot be
   reviewed or appealed -> the guard returns the row
3. Pending outcome treated as accepted downstream -> an unresolved
   identity consumed as a decided one -> the guard returns the row

### Canonical objects

```text
Creates:   candidate rows and the ResolutionOutcome
Requires:  the mentions being resolved and, for acceptance, an
           authorised reviewer — this pattern may propose an outcome
           and may never self-accept one
Touches:   canonical identity, only through an accepted outcome
```

### Walkthrough

#### Input

```text
Email:
  “J. Morgan approved the refund. Please process it.”
```

#### Weak path

```text
1. Match “J. Morgan” to Jane R. Morgan with 0.72 confidence.
2. Create Decision:
   Approved by Jane R. Morgan.
3. Process refund.
```

The system has converted a match into authority.

#### Pattern-based path

```text
1. Create a source-anchored claim:
   The email states that J. Morgan approved the refund.

2. Create ResolutionCase RC-77 for “J. Morgan.”

3. Store all candidates, scores, matching basis, and method version.

4. Query accepted authority assignments:
   Which entities were authorized to approve this refund at that time?

5. Seek corroborating source material:
   email address, signature, workflow approval log, employee ID,
   authenticated action record.

6. If a governed basis resolves Jane:
   record accepted ResolutionOutcome.

7. Only then create or confirm the Decision authority relation.

8. If no basis resolves identity:
   preserve an unresolved approval claim and route to review.
```

### FAQ

#### Is a high threshold enough?

No. A threshold makes the system more selective, not semantically authorized. Thresholds are operational tools; acceptance still needs a defined basis appropriate to the consequence.

#### Can a model automatically resolve low-risk identities?

Possibly, if the semantic profile explicitly permits automatic acceptance for that class of decision, defines thresholds, records method provenance, and provides correction paths. The rule should be scoped by consequence, not treated as universal.

#### What if no candidate is correct?

Preserve an explicit “none of the above” or unresolved state. Candidate sets must not imply that the true referent is among the listed candidates.

#### Must every candidate be shown to every user?

No. Candidate visibility is governed by ProjectionContract and privacy rules. Preserve candidates canonically; disclose only what the audience may receive.

### Related patterns

```text
Requires:
  P-08 Canonical Identity and Alias

Often paired with:
  P-03 Source-Span Anchor
  P-13 Candidate, Ghost, and Gap
  P-16 Authority Reference
  P-19 Multi-Clock Time Anchor

Guarded by:
  P-30 Semantic CI and Guard Battery
```

***

## P-10 — Dictionary Grounding
### Connect a Source Term to a Governed Sense

#### Classification

```text
Family:
  Identity and Grounding

Pattern type:
  Semantic reference pattern

Primary transition protected:
  Surface term → canonical concept or controlled sense

Unauthorized transition refused:
  Lexical similarity → semantic identity
```

### One-line purpose

Connect a source term occurrence to a governed canonical sense under a declared vocabulary, version, context, and resolution status.

### Trigger

Use this pattern when a term:

```text
Has multiple possible meanings.

Controls policy, workflow, eligibility, or inference.

Must interoperate across systems.

Appears in different synonyms or variants.

Needs a standard code or taxonomy reference.

Comes from natural language, OCR, speech, or model extraction.

Needs to be distinguished from an identifier, label, or literal value.
```

### Problem

A report contains:

> “The loss was caused by flood.”

The term `flood` may mean different things in different settings.

```text
A natural disaster.

A policy-defined water-damage category.

A weather classification.

A drainage backup.

A user’s informal description.

A regulatory claim category.
```

A lexical match may find a concept called `Flood`. It does not establish that this is the intended sense under the active policy, domain profile, and source context.

### Why the simple model fails

A system often writes:

```text
term = "flood"
concept = "Flood"
```

This hides essential questions:

```text
Which vocabulary defines Flood?

Which version?

What was the term’s local context?

Was the grounding accepted, candidate, rejected, or unresolved?

Was the term used in a source claim, a policy definition,
a model suggestion, or a customer description?

Does the concept imply any formal classification or inference?
```

A text match or embedding score is useful retrieval evidence. It is not a semantic commitment.

### Minimum semantic form

```text
TermOccurrence
  source span or record field
  surface form
  language and context as needed

Grounding
  term occurrence
  reference concept
  vocabulary namespace
  vocabulary version
  grounding status
  method and basis
  authority where required
  effective time where relevant
```

### Canonical example

```text
Term occurrence:
  TO-88
  source text: “flood”
  source span: SP-42
  language: en

Grounding:
  G-88
  reference concept:
    policy.water_damage.flood.v3
  vocabulary:
    warranty-policy-taxonomy
  version:
    3.0
  status:
    candidate
  basis:
    context-sensitive terminology resolver v2.1
```

The system may later accept, reject, or leave the grounding unresolved.

### What it preserves

```text
Surface expression.

Source context.

Reference concept.

Vocabulary namespace.

Vocabulary version.

Grounding status.

Method and evidence.

Authority and time of accepted grounding.

Competing candidate senses.
```

### What it does not establish

Dictionary Grounding does not establish:

```text
That the grounded condition occurred.

That the source claim is true.

That a policy applies.

That a category is legally or institutionally accepted.

That ontology inference is permitted.

That a term’s source-level wording can be replaced everywhere
with the canonical concept label.
```

### Why it matters

Grounding is how a system makes meaning portable without pretending that language is unambiguous.

It enables:

```text
Cross-system semantic query.

Vocabulary governance.

Terminology versioning.

Controlled inference.

Policy mapping.

Consistent projection.

Explainable AI retrieval and answer construction.
```

It also preserves the crucial distinction:

```text
Source language:
  “water came through the lower wall”

Candidate policy grounding:
  policy.water_damage.flood.v3

Institutional Finding:
  The event meets the policy-defined flood category

Decision:
  Coverage approved or denied under clause 4.2
```

These are not the same transition.

### Cost

```text
Vocabulary stewardship.

Version management.

Term extraction and context capture.

Candidate-resolution workflow.

Potential concept drift.

Mapping and deprecation management.

Profile-specific grounding rules.
```

### When not to use

Do not ground:

```text
Opaque identifiers.

Free-text notes that will never be semantically queried.

Literal numeric values.

Stable enumerations already governed in the source schema.

Terms whose exact source string is the only relevant representation.
```

Do not use a dictionary match as a substitute for a claim model. Grounding says what a term refers to; it does not say what proposition the source made using that term.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE term_occurrence (
  term_occurrence_id TEXT PRIMARY KEY,
  source_span_id TEXT,
  source_field_id TEXT,
  surface_form TEXT NOT NULL,
  language_code TEXT,
  context_resource_id TEXT
);

CREATE TABLE concept_reference (
  concept_id TEXT PRIMARY KEY,
  namespace TEXT NOT NULL,
  vocabulary_version TEXT NOT NULL,
  preferred_label TEXT NOT NULL,
  concept_status TEXT NOT NULL
);

CREATE TABLE grounding (
  grounding_id TEXT PRIMARY KEY,
  term_occurrence_id TEXT NOT NULL REFERENCES term_occurrence(term_occurrence_id),
  concept_id TEXT NOT NULL REFERENCES concept_reference(concept_id),
  grounding_status TEXT NOT NULL,
  method_version TEXT,
  basis_resource_id TEXT,
  authority_id TEXT,
  effective_at TEXT
);
```

#### Property graph

```cypher
(:TermOccurrence {
  id: "TO-88",
  surfaceForm: "flood",
  language: "en"
})
  -[:GROUNDED_AS {
    status: "candidate",
    methodVersion: "terminology-resolver-2.1"
  }]->
(:Concept {
  id: "policy.water_damage.flood.v3",
  namespace: "warranty-policy-taxonomy",
  version: "3.0"
})
```

#### RDF / semantic graph

```turtle
:term88 a sgf:TermOccurrence ;
  sgf:surfaceForm "flood" ;
  sgf:inSourceSpan :span42 ;
  dct:language "en" .

:grounding88 a sgf:Grounding ;
  sgf:termOccurrence :term88 ;
  sgf:referenceConcept :policyFloodV3 ;
  sgf:groundingStatus sgf:Candidate ;
  sgf:methodVersion "terminology-resolver-2.1" .

:policyFloodV3 a skos:Concept ;
  skos:inScheme :warrantyPolicyTaxonomyV3 ;
  skos:prefLabel "Flood"@en .
```

#### TypeDB

```typeql
define
term-occurrence sub entity,
  owns term-occurrence-id,
  owns surface-form,
  owns language-code;

concept-reference sub entity,
  owns concept-id,
  owns namespace,
  owns vocabulary-version;

grounding sub relation,
  relates term,
  relates concept,
  owns grounding-status,
  owns method-version;
```

### Good-case query

```sql
SELECT
  t.surface_form,
  c.namespace,
  c.vocabulary_version,
  c.preferred_label,
  g.grounding_status,
  g.method_version
FROM grounding g
JOIN term_occurrence t
  ON t.term_occurrence_id = g.term_occurrence_id
JOIN concept_reference c
  ON c.concept_id = g.concept_id
WHERE t.term_occurrence_id = 'TO-88';
```

Expected result:

```text
flood | warranty-policy-taxonomy | 3.0 | Flood | candidate | terminology-resolver-2.1
```

### Guard

```text
Guard:
  A grounding marked accepted must point to an active concept in an
  approved vocabulary version for the active semantic profile.
```

```sql
SELECT
  g.grounding_id,
  g.grounding_status,
  c.concept_status,
  c.namespace,
  c.vocabulary_version
FROM grounding g
JOIN concept_reference c
  ON c.concept_id = g.concept_id
LEFT JOIN approved_vocabulary_version avv
  ON avv.namespace = c.namespace
 AND avv.vocabulary_version = c.vocabulary_version
WHERE g.grounding_status = 'accepted'
  AND (
    c.concept_status <> 'active'
    OR avv.namespace IS NULL
  );
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Mark a grounding as accepted.

2. Point it to a deprecated concept or an unapproved vocabulary version.

3. Run the guard.

4. Expect a violation.

5. Either:
   - change the grounding to a valid active concept,
   - record a governed historical exception, or
   - mark it candidate/unresolved pending review.

6. Run the guard again.

7. Expect zero violations.
```

### Round-trip test

```text
Out:    the term, its sense, the canonical id, the glossary source, and
        the vocabulary version the grounding was accepted against.
Back:   rehydration resolves the term to its sense and then to its
        canonical id.
Result: same claim
Lost:   the vocabulary version, if it is projected without it. A
        grounding accepted against version 2 and re-resolved against
        version 3 may land on a different sense, and the round trip
        returns a correct id for the wrong reason. Pinning the version
        is what makes this card's round trip trustworthy rather than
        merely well-formed.
```

### Provenance requirement

```text
Minimum:   term, sense, canonical id, glossary source, and the
           vocabulary version the grounding was accepted against
Source:    the dictionary release that defines the sense — not the
           occurrence, which is where the word appeared
Time:      the vocabulary version, and the date the grounding was
           accepted
Identity:  canonical_id in full, including namespace and microgloss
Absent ->  a grounding with no version is valid today and silently
           wrong after the next dictionary release. It does not fail;
           it drifts, which is harder to detect than a failure and is
           the reason the version field is required rather than
           optional.
```

### Common failure modes

1. Grounding accepted against a deprecated concept -> the guard in
   this card returns the violation
2. Version omitted -> the grounding drifts on the next dictionary
   release with no error -> the guard returns the row
3. Term grounded to a sense rather than a canonical id -> the id is
   regenerated downstream and two groundings collide -> the guard
   returns the row

### Canonical objects

```text
Creates:   grounding rows binding a term and sense to a canonical id
Requires:  the dictionary release, the sense it defines, and an
           approved vocabulary version — grounding may join to these
           and may never create a sense
Touches:   the canonical id, by reference; grounding does not redefine
           the entity it points at
```

### Walkthrough

#### Input

```text
Customer statement:
  “Water came through the lower wall after the storm.”
```

#### Weak path

```text
1. Extract keyword “water.”
2. Match it to Flood.
3. Set damage_cause = flood.
4. Deny or approve coverage.
```

This compresses several distinct transitions into one.

#### Pattern-based path

```text
1. Create a source-grounded claim:
   Customer reported water entering through the lower wall after a storm.

2. Preserve source spans for “water,” “lower wall,” and “after the storm.”

3. Create term occurrences.

4. Produce candidate groundings:
   - surface-water intrusion
   - flood
   - storm-driven water event
   - drainage failure

5. Apply the active semantic profile:
   Which vocabulary is approved for this use?
   Which senses may be automatically suggested but not accepted?

6. Preserve any accepted grounding separately from the source claim.

7. Gather evidence and policy interpretation.

8. Create a Finding only if authorized review accepts a policy-relevant
   classification.

9. Create a Decision only if policy, authority, evidence, and time permit it.
```

### FAQ

#### Is grounding the same as classification?

No.

```text
Grounding:
  What does this term refer to?

Classification:
  What category does an entity, event, or claim belong to?

Finding:
  What has an authority accepted about the record?

Decision:
  What action follows under policy?
```

Grounding may inform classification. It does not complete the chain.

#### Can an LLM perform grounding?

An LLM can propose candidate groundings. Treat the model, prompt, version, context, and output as method provenance. Do not treat generated output as accepted grounding unless the profile permits that transition and relevant checks pass.

#### Can one term have multiple accepted groundings?

Yes, if the term is intentionally polysemous in a context that requires several senses or if different profiles legitimately use different references. Each grounding must state its profile, scope, and basis.

#### What happens when a vocabulary changes?

Preserve the vocabulary version that governed the original grounding. A later vocabulary can map or supersede it, but must not silently rewrite historical meaning.

### Related patterns

```text
Requires:
  P-03 Source-Span Anchor where source wording matters
  P-11 Semantic Profile

Often paired with:
  P-13 Candidate, Ghost, and Gap
  P-14 Evidence and Proof Trace
  P-19 Multi-Clock Time Anchor

Feeds:
  P-12 Ontology Adoption Gate
  P-17 Finding Record
  P-23 Convenience Relation Projection
```

***

## P-11 — Semantic Profile
### Declare the Local Semantic Constitution

#### Classification

```text
Family:
  Identity and Grounding

Pattern type:
  Governance and constraint pattern

Primary transition protected:
  General semantic framework → bounded deployment semantics

Unauthorized transition refused:
  Implicit local assumption → universal system behavior
```

### One-line purpose

Declare the vocabulary, constraints, permitted transitions, inference boundaries, role rules, validation rules, and projection rules active for one domain, organization, or deployment.

### Trigger

Use this pattern when a system has any of the following:

```text
Multiple domains.

Multiple policy regimes.

Different consumer groups.

Controlled vocabularies.

Different risk thresholds.

Domain-specific role constraints.

Different automatic-action permissions.

Platform-specific graph mappings.

Versioned policies or ontologies.

Multiple teams building on a shared semantic core.
```

### Problem

A generic semantic system can represent many things.

```text
Claims.

Terms.

Evidence.

Authorities.

Findings.

Decisions.

Projections.
```

But a real deployment needs local rules.

```text
Which predicates are allowed?

Which roles are legal for each predicate?

Which vocabularies may be used?

Which source systems are trusted for which fields?

Which candidate matches may be automatically accepted?

Which claims require human review?

Which Findings can support which Decisions?

Which material may be shown to a customer?

Which ontology inferences are allowed?
```

If these rules live only in code, prompts, wiki pages, or developer memory, the system has hidden semantics.

### Why the simple model fails

Without a profile, every component improvises.

```text
The ingestion parser accepts one predicate vocabulary.

The workflow engine expects another.

The graph team adds direct edges.

The LLM prompt uses informal labels.

The customer API exposes internal statuses.

The ontology engine applies broader inference than policy allows.
```

All components may be individually reasonable. Together they create semantic drift.

### Minimum semantic form

```text
SemanticProfile
  profile_id
  profile_version
  scope
  effective interval
  allowed predicates
  allowed roles and predicate-role constraints
  approved vocabularies and versions
  allowed link types
  transition rules
  inference permissions
  required evidence and review conditions
  projection rules
  validation suite
  status and authority
```

### Canonical example

```text
Profile:
  WarrantyClaimsProfile v3.0

Scope:
  Consumer appliance warranty claims

Allowed predicates:
  REPORT
  OBSERVE
  MEASURE
  ASSESS
  FIND
  DECIDE

Allowed roles:
  REPORT:
    AGENT, CONTENT, TIME

  MEASURE:
    AGENT, THEME, ATTRIBUTE, VALUE, INSTRUMENT, TIME

Required basis:
  APPROVE_REFUND:
    accepted Finding
    active policy clause
    authorized approver
    effective time

Automatic grounding:
  permitted only for internal indexing;
  not sufficient for policy classification

Allowed projection audiences:
  reviewer
  customer
  workflow
  auditor
```

### What it preserves

```text
Local semantic scope.

Vocabulary boundaries.

Constraint versions.

Inference permissions.

Review thresholds.

Role compatibility.

Decision preconditions.

Projection boundaries.

Traceability from implementation to governed rules.
```

### What it does not establish

A Semantic Profile does not establish:

```text
Truth of any source claim.

Identity of a referent.

Evidence sufficiency in a particular case.

Authority for a specific Decision unless referenced with scope and time.

Universal semantics beyond its stated scope.
```

### Why it matters

A profile is the semantic equivalent of an application constitution.

It turns local assumptions into inspectable, versioned, testable rules.

Without it:

```text
The model may be generic,
but implementation behavior is local and hidden.
```

With it:

```text
The system can say:
  “Under WarrantyClaimsProfile v3.0, this claim was accepted,
   this inference was not permitted, this grounding remained
   candidate-only, and this customer output omitted internal notes.”
```

### Cost

```text
Profile design.

Versioning.

Stakeholder review.

Constraint implementation.

Migration planning.

Profile selection logic.

Training and documentation.
```

### When not to use

A tiny, single-purpose, low-consequence application may not need a formally named profile.

Even then, the constraints it relies on still exist. If the system grows, make them explicit before they become undocumented coupling.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE semantic_profile (
  profile_id TEXT PRIMARY KEY,
  profile_version TEXT NOT NULL,
  scope_description TEXT NOT NULL,
  effective_from TEXT NOT NULL,
  effective_to TEXT,
  profile_status TEXT NOT NULL,
  authority_id TEXT
);

CREATE TABLE profile_predicate (
  profile_id TEXT NOT NULL REFERENCES semantic_profile(profile_id),
  predicate_id TEXT NOT NULL,
  PRIMARY KEY (profile_id, predicate_id)
);

CREATE TABLE profile_role_constraint (
  profile_id TEXT NOT NULL REFERENCES semantic_profile(profile_id),
  predicate_id TEXT NOT NULL,
  role_code TEXT NOT NULL,
  cardinality_min INTEGER DEFAULT 0,
  cardinality_max INTEGER,
  PRIMARY KEY (profile_id, predicate_id, role_code)
);

CREATE TABLE profile_transition_rule (
  rule_id TEXT PRIMARY KEY,
  profile_id TEXT NOT NULL REFERENCES semantic_profile(profile_id),
  source_state TEXT NOT NULL,
  target_state TEXT NOT NULL,
  required_basis TEXT,
  required_authority_scope TEXT,
  rule_status TEXT NOT NULL
);
```

#### Property graph

```cypher
(:SemanticProfile {
  id: "WarrantyClaimsProfile",
  version: "3.0",
  status: "active"
})
  -[:PERMITS_PREDICATE]->
(:Predicate {id: "MEASURE"})

(:SemanticProfile {
  id: "WarrantyClaimsProfile",
  version: "3.0"
})
  -[:REQUIRES_ROLE {
    min: 1,
    max: 1
  }]->
(:RoleConstraint {
  predicate: "MEASURE",
  role: "VALUE"
})
```

#### RDF / semantic graph

```turtle
:warrantyClaimsProfileV3 a sgf:SemanticProfile ;
  sgf:profileVersion "3.0" ;
  sgf:effectiveFrom "2026-01-01"^^xsd:date ;
  sgf:permitsPredicate sgf:REPORT, sgf:OBSERVE,
                       sgf:MEASURE, sgf:ASSESS,
                       sgf:FIND, sgf:DECIDE ;
  sgf:usesVocabulary :warrantyPolicyTaxonomyV3 .
```

#### TypeDB

```typeql
define
semantic-profile sub entity,
  owns profile-id,
  owns profile-version,
  owns profile-status;

profile-permits-predicate sub relation,
  relates profile,
  relates predicate;

profile-role-constraint sub relation,
  relates profile,
  relates predicate,
  relates role,
  owns cardinality-min,
  owns cardinality-max;
```

### Good-case query

```sql
SELECT
  p.profile_id,
  p.profile_version,
  pc.predicate_id,
  pc.role_code,
  pc.cardinality_min,
  pc.cardinality_max
FROM semantic_profile p
JOIN profile_role_constraint pc
  ON pc.profile_id = p.profile_id
WHERE p.profile_id = 'WarrantyClaimsProfile-v3'
  AND pc.predicate_id = 'MEASURE'
ORDER BY pc.role_code;
```

Expected result:

```text
WarrantyClaimsProfile-v3 | 3.0 | MEASURE | AGENT      | 0 | 1
WarrantyClaimsProfile-v3 | 3.0 | MEASURE | ATTRIBUTE  | 1 | 1
WarrantyClaimsProfile-v3 | 3.0 | MEASURE | INSTRUMENT | 0 | 1
WarrantyClaimsProfile-v3 | 3.0 | MEASURE | THEME      | 1 | 1
WarrantyClaimsProfile-v3 | 3.0 | MEASURE | TIME       | 0 | 1
WarrantyClaimsProfile-v3 | 3.0 | MEASURE | VALUE      | 1 | 1
```

### Guard

```text
Guard:
  Every canonical claim must conform to the active profile’s permitted
  predicates and required role constraints at the claim’s effective time.
```

Illustrative checks:

```sql
-- Predicate must be permitted.
SELECT s.synapse_id, s.predicate_id
FROM synapse s
LEFT JOIN profile_predicate pp
  ON pp.profile_id = s.profile_id
 AND pp.predicate_id = s.predicate_id
WHERE pp.predicate_id IS NULL;

-- Required role must be present.
SELECT
  s.synapse_id,
  prc.role_code
FROM synapse s
JOIN profile_role_constraint prc
  ON prc.profile_id = s.profile_id
 AND prc.predicate_id = s.predicate_id
 AND prc.cardinality_min > 0
LEFT JOIN participant_binding pb
  ON pb.synapse_id = s.synapse_id
 AND pb.role_code = prc.role_code
WHERE pb.binding_id IS NULL;
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Create a MEASURE Synapse in WarrantyClaimsProfile v3
   without a VALUE role.

2. Run the role-constraint guard.

3. Expect one violation.

4. Add the required VALUE participant binding.

5. Run the guard again.

6. Expect zero violations.
```

### Round-trip test

```text
Out:    the card, its participant rows, and the profile version whose
        constraint it satisfied.
Back:   rehydration rebuilds the card and can re-check it against the
        same profile.
Result: same claim
Lost:   the profile version, if it is not carried. A MEASURE card
        validated against v3 and re-checked against v4 may no longer
        satisfy the constraint, and the round trip returns a card that
        looks valid and is not. The profile version is what makes a
        conformance claim checkable rather than remembered.
```

### Provenance requirement

```text
Minimum:   profile name and version on every card the profile governs,
           plus the role bindings the profile requires
Source:    the profile release that declares the constraint
Time:      profile version, and the card's own recorded_at
Identity:  permitted roles and predicates resolve against the profile's
           own controlled vocabulary
Absent ->  a card validated against an unnamed profile cannot be
           re-checked. It does not become valid-by-default; it becomes
           unverifiable, and "we ran the guard" is not an answer to
           "against what".
```

### Common failure modes

1. Required role omitted for the profile's predicate -> a MEASURE
   card with no VALUE -> the guard in this card returns the violation
2. Profile version omitted -> the card cannot be re-validated after a
   profile change -> the guard returns the row
3. Role used that the profile does not permit -> the profile is
   decorative and constrains nothing -> the guard returns the row

### Canonical objects

```text
Creates:   the profile rows declaring permitted predicates, roles, and
           required bindings
Requires:  a profile release and its controlled vocabulary
Touches:   synapse cards, by validating them — the profile never
           rewrites a card to make it conform
```

### Walkthrough

#### Input

```text
“The technician measured the resistance at 0.4 ohm.”
```

#### Unprofiled implementation

```text
Create:
  predicate = measured
  role = technician
  field = resistance
  field = 0.4 ohm
```

Another team may instead use:

```text
predicate = test
role = operator
property = electrical-resistance
value = 0.4
unit = ohm
```

Both may be sensible. They are not interoperable by accident.

#### Pattern-based implementation

```text
1. Select active profile:
   WarrantyClaimsProfile v3.0.

2. Validate permitted predicate:
   MEASURE is allowed.

3. Validate legal roles:
   AGENT, THEME, ATTRIBUTE, VALUE, INSTRUMENT, TIME.

4. Create a Synapse:
   MEASURE.

5. Bind:
   AGENT → technician
   THEME → appliance component
   ATTRIBUTE → electrical resistance
   VALUE → 0.4 ohm

6. Attach SourceSpan and measurement evidence.

7. Validate the claim against profile constraints.

8. Permit downstream Finding logic only if the profile’s
   evidence and review requirements are met.
```

### FAQ

#### Is a profile an ontology?

No. A profile may adopt part of an ontology, but it also governs operational constraints, transition rules, evidence requirements, and projections that an ontology alone does not express.

#### Can one claim belong to multiple profiles?

Possibly, but do not assume the profiles are compatible. Record profile membership explicitly. A claim may be valid in one profile and invalid or insufficient in another.

#### What happens when a profile changes?

Preserve the profile version used at creation, validation, Finding, Decision, and projection time. Later versions may supersede prior rules but must not silently rewrite historical conformance.

#### Is a profile just a schema?

No. A schema constrains storage. A profile constrains semantic use, standing, allowed transitions, inference, and output.

### Related patterns

```text
Requires:
  P-10 Dictionary Grounding

Often paired with:
  P-12 Ontology Adoption Gate
  P-16 Authority Reference
  P-24 Projection Fidelity Contract
  P-30 Semantic CI and Guard Battery

Constrains:
  P-01 through P-30
```

***

## P-12 — Ontology Adoption Gate
### Adopt Formal Commitments Without Replacing the Record

#### Classification

```text
Family:
  Identity and Grounding

Pattern type:
  Ontology governance and inference-boundary pattern

Primary transition protected:
  Source-grounded semantic record → formal domain commitment

Unauthorized transition refused:
  Ontology axiom or class membership → source fact,
  institutional Finding, or permitted action
```

### One-line purpose

Control how formal ontologies, taxonomies, axioms, and inference rules are adopted so that they enrich the system without overwriting source claims, uncertainty, evidence, or institutional standing.

### Trigger

Use this pattern when a system needs:

```text
Formal taxonomy.

Class hierarchy.

Domain/range constraints.

Property restrictions.

Equivalence mappings.

Inference.

Reasoning engine integration.

RDF/OWL interoperability.

Cross-domain concept alignment.

Regulatory or industry ontology adoption.
```

### Problem

A team adopts a domain ontology.

```text
Every manufacturing defect is a product defect.

Every product defect is a warranty-relevant condition.

Flood is a water-damage event.

A reviewer is an employee.

An approver is a reviewer.
```

The ontology may be useful. But a source saying:

> “The technician suspects a manufacturing defect”

does not become:

```text
A manufacturing defect occurred.

A product defect occurred.

A warranty-relevant condition exists.

A refund should be approved.
```

Formal inference can easily outrun the standing of the source record.

### Why the simple model fails

Ontology systems are designed to assert domain commitments and derive implications.

Source records are designed to preserve what a source said, what evidence supports it, what remains unresolved, and what an authority accepted.

These are different semantic layers.

A naive implementation treats ontology class membership as if it were a direct factual record:

```text
Source:
  suspected manufacturing defect

Ontology:
  manufacturing defect ⊆ product defect

Incorrect output:
  product defect exists
```

The error is not in the ontology. It is in allowing formal implications to erase stance and source mode.

### Minimum semantic form

```text
OntologyAdoption
  ontology identity
  ontology version
  adopted module or terms
  permitted inference profile
  scope
  status
  authority
  effective interval

Mapping or Commitment
  canonical concept or profile term
  ontology term
  mapping relation
  confidence/status
  basis

InferenceRecord
  input basis
  rule or axiom
  output claim or annotation
  inference mode
  profile authorization
  standing restriction
```

### Canonical example

```text
Ontology adoption:
  ManufacturingOntology v2.1

Scope:
  Internal quality analysis only

Adopted terms:
  ManufacturingDefect
  ProductDefect
  ElectricalResistanceMeasurement

Permitted inference:
  Taxonomic expansion for retrieval and internal reviewer views

Not permitted:
  Automatic policy eligibility Finding
  Automatic customer-facing assertion
  Automatic refund Decision

Source claim:
  Technician reports possible manufacturing defect.

Ontology annotation:
  Candidate concept:
    ManufacturingDefect

Inference:
  Candidate broader category:
    ProductDefect

Standing:
  candidate semantic enrichment only
```

### What it preserves

```text
Ontology identity and version.

Adopted scope.

Mapping status.

Inference rule basis.

Inference permissions.

Difference between ontology-derived material and source claims.

Difference between candidate semantic enrichment and accepted Finding.

Historical ontology version.
```

### What it does not establish

Ontology Adoption does not establish:

```text
Truth of a source claim.

Applicability of a policy.

Authority for a Finding.

Authority for a Decision.

Disclosure permission.

That an inferred statement should be rendered as a direct source assertion.

That a taxonomy’s broad category is the right audience-facing explanation.
```

### Why it matters

Ontologies are powerful because they make commitments explicit and reusable.

They are dangerous when their formal strength is mistaken for institutional standing.

The Ontology Adoption Gate permits this:

```text
Use ontology terms for retrieval.

Use class hierarchies for controlled navigation.

Use mappings for interoperability.

Use selected inferences for internal analysis.

Expose only approved and qualified derived material.

Preserve source claims, evidence, uncertainty, and authority separately.
```

It prevents this:

```text
Ontology says A implies B.
Therefore a source report of possible A means B is an accepted fact.
```

### Cost

```text
Ontology selection and stewardship.

Version control.

Mapping governance.

Reasoner configuration.

Inference provenance.

Conflict management.

Profile-specific permission rules.

Training for developers and reviewers.
```

### When not to use

Do not adopt an ontology because it is available or prestigious.

Use a controlled vocabulary or simple taxonomy when that is sufficient.

Avoid formal ontology adoption when:

```text
The domain has no need for inference.

The semantics are unstable.

The mappings cannot be governed.

The team cannot maintain versioning and provenance.

The ontology’s commitments exceed the application’s actual need.
```

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE ontology_adoption (
  adoption_id TEXT PRIMARY KEY,
  ontology_uri TEXT NOT NULL,
  ontology_version TEXT NOT NULL,
  adoption_scope TEXT NOT NULL,
  inference_profile TEXT NOT NULL,
  adoption_status TEXT NOT NULL,
  authority_id TEXT,
  effective_from TEXT,
  effective_to TEXT
);

CREATE TABLE ontology_term_mapping (
  mapping_id TEXT PRIMARY KEY,
  adoption_id TEXT NOT NULL REFERENCES ontology_adoption(adoption_id),
  local_concept_id TEXT NOT NULL REFERENCES concept_reference(concept_id),
  ontology_term_uri TEXT NOT NULL,
  mapping_type TEXT NOT NULL,
  mapping_status TEXT NOT NULL,
  basis_resource_id TEXT
);

CREATE TABLE inference_record (
  inference_id TEXT PRIMARY KEY,
  adoption_id TEXT NOT NULL REFERENCES ontology_adoption(adoption_id),
  input_resource_id TEXT NOT NULL,
  output_resource_id TEXT NOT NULL,
  rule_reference TEXT NOT NULL,
  inference_mode TEXT NOT NULL,
  standing_restriction TEXT NOT NULL,
  created_at TEXT NOT NULL
);
```

#### Property graph

```cypher
(:OntologyAdoption {
  id: "ManufacturingOntology-2.1",
  scope: "internal-quality-analysis",
  inferenceProfile: "taxonomy-expansion-only",
  status: "active"
})
  -[:ADOPTS_TERM {
    mappingType: "exact-match",
    status: "accepted"
  }]->
(:OntologyTerm {
  uri: "https://example.org/onto#ManufacturingDefect"
})

(:InferenceRecord {
  id: "IR-99",
  rule: "ManufacturingDefect subClassOf ProductDefect",
  mode: "candidate-enrichment",
  standingRestriction: "not-a-finding"
})
  -[:INPUT]->
(:Grounding {id: "G-88"})

(:InferenceRecord {id: "IR-99"})
  -[:OUTPUT]->
(:ConceptAnnotation {id: "CA-ProductDefect"})
```

#### RDF / semantic graph

```turtle
:manufacturingAdoptionV21 a sgf:OntologyAdoption ;
  sgf:ontologyURI <https://example.org/onto> ;
  sgf:ontologyVersion "2.1" ;
  sgf:adoptionScope sgf:InternalQualityAnalysis ;
  sgf:inferenceProfile sgf:TaxonomyExpansionOnly ;
  sgf:adoptionStatus sgf:Active .

:inference99 a sgf:InferenceRecord ;
  sgf:usedAdoption :manufacturingAdoptionV21 ;
  sgf:ruleReference "ManufacturingDefect subClassOf ProductDefect" ;
  sgf:inferenceMode sgf:CandidateEnrichment ;
  sgf:standingRestriction sgf:NotAFinding .
```

#### TypeDB

```typeql
define
ontology-adoption sub entity,
  owns ontology-uri,
  owns ontology-version,
  owns adoption-scope,
  owns inference-profile,
  owns adoption-status;

ontology-term-mapping sub relation,
  relates adoption,
  relates local-concept,
  relates ontology-term,
  owns mapping-type,
  owns mapping-status;

inference-record sub entity,
  owns inference-id,
  owns rule-reference,
  owns inference-mode,
  owns standing-restriction;
```

### Good-case query

```sql
SELECT
  oa.ontology_uri,
  oa.ontology_version,
  oa.adoption_scope,
  oa.inference_profile,
  ir.inference_id,
  ir.rule_reference,
  ir.inference_mode,
  ir.standing_restriction
FROM ontology_adoption oa
JOIN inference_record ir
  ON ir.adoption_id = oa.adoption_id
WHERE ir.output_resource_id = 'CA-ProductDefect';
```

Expected result:

```text
https://example.org/onto | 2.1 | internal-quality-analysis |
taxonomy-expansion-only | IR-99 |
ManufacturingDefect subClassOf ProductDefect |
candidate-enrichment | not-a-finding
```

### Guard

```text
Guard:
  An ontology-derived output may not become a Finding, Decision basis,
  or direct customer-facing assertion unless the active profile explicitly
  permits that inference mode and the required evidence, authority, and
  transition records exist.
```

Illustrative SQL:

```sql
SELECT
  ir.inference_id,
  ir.output_resource_id,
  ir.inference_mode,
  dcu.use_type
FROM inference_record ir
JOIN downstream_canonical_use dcu
  ON dcu.resource_id = ir.output_resource_id
LEFT JOIN profile_inference_permission pip
  ON pip.profile_id = dcu.profile_id
 AND pip.inference_mode = ir.inference_mode
 AND pip.permitted_use_type = dcu.use_type
WHERE dcu.use_type IN ('finding-basis', 'decision-basis', 'customer-assertion')
  AND (
    pip.profile_id IS NULL
    OR ir.standing_restriction = 'not-a-finding'
  );
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Create an ontology-derived ProductDefect annotation from a
   candidate ManufacturingDefect grounding.

2. Use that annotation directly as the sole basis of an
   APPROVE_REFUND Decision.

3. Run the guard.

4. Expect a violation.

5. Replace the direct use with:
   source claim → evidence → authorized Finding → Decision,
   or explicitly configure a profile rule that permits the
   limited inference with all required controls.

6. Run the guard again.

7. Expect zero violations.
```

### Round-trip test

```text
Out:    the annotation, the candidate grounding it derives from, and
        the candidate status of that grounding.
Back:   rehydration reconstructs an ontology-derived annotation
        resting on a candidate — which is still a candidate.
Result: same claim
Lost:   nothing, provided the candidate status travels. The failure
        this card prevents is a projection that carries the annotation
        and drops "candidate", and the round trip then returns a
        finding that no reviewer ever accepted. An ontology may
        enrich, propose a parent, or forbid an inference; it may not
        accept a finding, and that limit has to survive the trip.
```

### Provenance requirement

```text
Minimum:   the source claim, the ontology version, the mapping used,
           and the candidate status of the grounding relied upon
Source:    the ontology release, cited by version — never "the
           ontology", because an ontology release is what makes an
           annotation reproducible
Time:      the ontology version's date; an ontology that changes and
           leaves old annotations unmarked makes every derived claim
           silently version-dependent
Identity:  the mapped concept resolves to a published identifier
Absent ->  an ontology-derived annotation with no mapping record is an
           inference with no visible basis. It does not become a weak
           inference; it becomes an unexplainable one, which is worse,
           because a reader can see that something was asserted and
           cannot see what authorized it.
```

### Common failure modes

1. Candidate grounding used as the sole basis of a Decision -> an
   ontology proposal becomes an authorised finding -> the guard in
   this card returns the violation
2. Ontology version omitted -> the annotation cannot be reproduced or
   re-derived -> the guard returns the row
3. Mapping recorded but candidate status dropped in projection ->
   downstream readers treat a proposal as accepted -> the guard
   returns the row

### Canonical objects

```text
Creates:   ontology annotation rows and their mapping records
Requires:  an ontology release, a mapping manifest, and the underlying
           source claim — the adapter may enrich and propose, and may
           never mint an identifier or accept a finding
Touches:   candidate rows, by marking what an ontology may contribute
           to them; unplugging the module leaves the substrate valid
```

### Walkthrough

#### Input

```text
Technician note:
  “Possible manufacturing defect in the heating element.”
```

#### Weak ontology path

```text
1. Map “manufacturing defect” to ontology class ManufacturingDefect.
2. Infer ProductDefect.
3. Infer WarrantyRelevantCondition.
4. Approve refund.
```

This confuses:

```text
Candidate term grounding.

Technician possibility.

Ontology implication.

Policy applicability.

Institutional Finding.

Decision authority.
```

#### Pattern-based path

```text
1. Preserve the source-grounded claim:
   Technician reports possible manufacturing defect.

2. Ground the term “manufacturing defect” as candidate or accepted
   concept reference under the active profile.

3. Record ontology adoption:
   which ontology version, module, and inference profile are active.

4. Generate ontology-derived enrichment:
   ProductDefect as a candidate broader classification.

5. Preserve the inference record and standing restriction:
   internal analysis only; not a Finding.

6. Gather evidence:
   laboratory measurements, production records, engineering review.

7. Create a Finding only if authorized review accepts the relevant
   conclusion under policy and time.

8. Create a Decision only if the Finding, policy, authority,
   and eligibility conditions permit it.

9. Project customer language through a contract that avoids claiming
   more than the authorized Decision basis supports.
```

### FAQ

#### Does this mean ontologies are only for search?

No. They can support validation, interoperability, navigation, controlled inference, classification assistance, and analytics. The point is that their use must be governed by scope and standing.

#### Can ontology inference ever directly create a claim?

Yes, if the profile permits it. The inferred claim should remain marked as inferred, identify the ontology and rule, retain its input basis, and have a defined standing. An inferred claim is not automatically a Finding or Decision basis.

#### Can an ontology say two concepts are equivalent?

It can. The local adoption still needs to state whether and how that equivalence is accepted in the profile. External ontology equivalence is not a substitute for local governance.

#### What if ontology inference conflicts with source evidence?

Preserve both. Use conflict, evidence, and review patterns. Do not delete the source claim or silently favor the ontology.

### Related patterns

```text
Requires:
  P-10 Dictionary Grounding
  P-11 Semantic Profile

Often paired with:
  P-14 Evidence and Proof Trace
  P-15 Conflict and Supersession
  P-17 Finding Record
  P-24 Projection Fidelity Contract

Guarded by:
  P-30 Semantic CI and Guard Battery
```

***

## Volume II integration walkthrough
### From a Source Name and Term to a Governed Record

The five Identity and Grounding patterns work together. The following compact walkthrough shows their intended sequence.

#### Source packet

```text
Support email:
  “J. Morgan approved the refund because the blender failed
  after a flood in the lower storage room.”
```

#### Step 1 — Preserve source expressions

Create source spans for:

```text
“J. Morgan”

“approved the refund”

“failed”

“flood”

“lower storage room”
```

At this stage, the system has source expressions—not established identities or policy categories.

#### Step 2 — Preserve source claims

Create Synapses from the Claim Structure family:

```text
Email reports:
  J. Morgan approved the refund.

Email reports:
  Blender failed.

Email reports:
  Failure occurred after a flood in lower storage room.
```

The email’s report remains a report. It does not establish a Decision, product failure, or policy cause.

#### Step 3 — Resolve identity as a candidate

Create a resolution case for `J. Morgan`.

```text
Candidate 1:
  Jane R. Morgan, refund approver
  score: 0.72

Candidate 2:
  James Morgan, warehouse manager
  score: 0.24

Status:
  unresolved
```

No canonical approval authority is yet asserted.

#### Step 4 — Ground terms as candidates

Create term occurrences and candidate groundings.

```text
“flood”
  → policy.water_damage.flood.v3
  status: candidate

“failed”
  → product.failure.general.v2
  status: candidate

“lower storage room”
  → facility.location.storage-lower
  status: candidate
```

The system has not yet concluded that policy-defined flood occurred or that a covered product failure exists.

#### Step 5 — Apply the Semantic Profile

Select:

```text
WarrantyClaimsProfile v3.0
```

The profile determines:

```text
Which grounding vocabulary is permitted.

Whether automatic candidate acceptance is allowed.

Which evidence is required for a Finding.

Who can authorize a refund Decision.

What customer-facing output may include.
```

#### Step 6 — Apply Ontology only within its gate

The adopted ontology may add useful candidate enrichment:

```text
Policy Flood
  is a kind of Water Damage Event.

Product Failure
  may be a Warranty-Relevant Condition.
```

But the system records:

```text
standing:
  semantic enrichment only

not:
  policy Finding

not:
  refund Decision basis
```

#### Step 7 — Continue into the next family

Only then can Evidence, Uncertainty, and Authority patterns determine:

```text
What evidence supports the claim.

What conflicts with it.

Whether J. Morgan’s identity and authority are resolved.

Whether the institution accepts a Finding.

Whether an authorized Decision approves or denies a refund.
```

> **Identity and grounding make a claim referable. They do not make it accepted, actionable, or publishable.**
---

*Part of [Knowledge Graph Design Patterns](README.md).*
