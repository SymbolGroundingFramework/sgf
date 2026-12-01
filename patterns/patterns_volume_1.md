# Volume I — Claim Structure Patterns

*Pattern Card Library — volume 1 of 6*


```text
P-01 Canonical Synapse Card
P-02 Role-Bound Participant
P-03 Source-Span Anchor
P-04 Nested Content
P-05 Ordered Synapse Stream
P-06 Recursive Synapse Group
P-07 Typed Beside Link
```

***

## In this volume

- [P-01 — Canonical Synapse Card](#p-01--canonical-synapse-card)
- [P-02 — Role-Bound Participant](#p-02--role-bound-participant)
- [P-03 — Source-Span Anchor](#p-03--source-span-anchor)
- [P-04 — Nested Content](#p-04--nested-content)
- [P-05 — Ordered Synapse Stream](#p-05--ordered-synapse-stream)
- [P-06 — Recursive Synapse Group](#p-06--recursive-synapse-group)
- [P-07 — Typed Beside Link](#p-07--typed-beside-link)

## P-01 — Canonical Synapse Card
### Give a Claim an Identity of Its Own

#### Classification

```text
Family:
  Claim Structure

Pattern type:
  Canonical semantic pattern

Primary transition protected:
  Source expression → structured claim

Unauthorized transition refused:
  Source content → unqualified world assertion
```

### One-line purpose

Represent one source-grounded predication as an addressable semantic object whenever later questions must be about the claim itself.

### Trigger

Use this pattern when a statement needs its own identity because the system must ask any of the following:

```text
Who asserted this?

What source supports it?

Was it reported, denied, inferred, or directly asserted?

When was it valid, received, accepted, or revised?

What evidence supports or challenges it?

Was it accepted as a Finding?

Did a Decision rely on it?

What audience may receive a projection of it?
```

### Problem

A direct edge, triple, row, or field can state a relation:

```text
Damage ──CAUSED_BY──► Flood
```

But a bare relation has no dependable place for the full semantic and institutional life of the claim.

A later reviewer cannot reliably ask:

```text
Who made this causal assertion?

Did the source assert it directly?

Was it a report, belief, hypothesis, or accepted Finding?

What source language supports it?

What evidence challenges it?

What policy or authority allowed a Decision to rely on it?
```

### Why the simple model fails

The simple model makes the relation itself the assertion.

```text
(:Damage)-[:CAUSED_BY]->(:Flood)
```

The edge does not merely connect two nodes. It says that flood caused the damage.

If the source says:

> “The contractor believes flood caused the damage,”

the direct edge has removed the outer predicate—*believes*—and asserted a stronger proposition than the source did.

Adding edge metadata does not repair the defect.

```text
(:Damage)-[:CAUSED_BY {
  source: "contractor-report-42",
  reported_by: "contractor-7",
  confidence: 0.72
}]->(:Flood)
```

The source fields identify where the direct assertion came from. They do not restore the belief predicate the direct assertion erased.

### Minimum semantic form

```text
Synapse
  synapse_id
  predicate identity
  source mode
  assertion kind or stance
  participant bindings
  source basis
  status as needed
```

The exact physical schema varies. The semantic minimum does not.

```text
Synapse:
  What claim is this?

Predicate:
  What is being said?

Participant bindings:
  Who or what fills each role?

Source mode and stance:
  How did this claim enter the record?

Source basis:
  Where can a reader inspect the originating material?
```

### Canonical example

```text
Source:
  “The contractor believes flood caused the lower-level damage.”

Synapse S-100:
  Predicate: BELIEVE
  Source mode: directly expressed in contractor report
  Assertion kind: reported
  EXPERIENCER → Contractor
  CONTENT → Synapse S-101
  Source span → report-42:81–124

Synapse S-101:
  Predicate: CAUSE
  CAUSER → Flood
  EFFECT → Lower-level damage
```

The system preserves two claims:

```text
Contractor believes S-101.

Flood caused lower-level damage.
```

It stores the second because the source contains it. It does not directly assert the second as an established world fact.

### What it preserves

```text
Claim identity.

Predicate identity.

Participant roles.

Source stance.

Source basis.

Evidence attachment points.

Temporal qualification.

Conflict and revision hooks.

Finding and Decision linkage.

Projection and rehydration paths.
```

### What it does not establish

A Synapse does **not** establish:

```text
Truth.

Canonical identity of every participant.

Evidence sufficiency.

Institutional acceptance.

Decision authority.

Disclosure permission.

Universal relevance.
```

It preserves a claim. It does not ratify it.

### Why it matters

Without a Synapse, systems often promote content into standing.

```text
Report → fact

Belief → fact

Question → fact

Denial → negation

Policy condition → satisfied condition

Model extraction → accepted conclusion
```

The Synapse gives later governance layers something to govern.

> **A system cannot responsibly accept, act on, or project a claim until it can point to the claim it is accepting, acting on, or projecting.**

### Cost

```text
Additional object count.

Participant-binding joins.

More complex traversal for simple views.

Need for controlled predicate and role vocabularies.

Need for source, lifecycle, and validation discipline.
```

The cost is real.

The pattern should not be used simply because semantic objects are elegant.

### When not to use

Do not use a Synapse for every stable direct relation.

```text
Whale ──IS_A──► Mammal

Product.color = black

Region ──CONTAINS──► City
```

These may remain direct if no consequential question requires claim-level source, evidence, time, stance, dispute, or authority.

The test is:

> **Will a later reader need to ask a question about this assertion itself rather than only about its endpoints?**

If no, a direct property or edge may be sufficient.

### Platform encodings

#### UMS / SQL

```sql
CREATE TABLE synapse (
  synapse_id TEXT PRIMARY KEY,
  predicate_id TEXT NOT NULL,
  source_mode TEXT NOT NULL,
  assertion_kind TEXT,
  status TEXT,
  created_at TEXT NOT NULL
);

CREATE TABLE participant_binding (
  binding_id TEXT PRIMARY KEY,
  synapse_id TEXT NOT NULL REFERENCES synapse(synapse_id),
  role_code TEXT NOT NULL,
  target_resource_id TEXT NOT NULL,
  ordinal INTEGER
);
```

#### Neo4j / property graph

```cypher
(:Synapse {
  id: "S-100",
  predicate: "BELIEVE",
  sourceMode: "directly_expressed",
  assertionKind: "reported"
})
  -[:EXPERIENCER]->(:Entity {id: "contractor-7"})

(:Synapse {id: "S-100"})
  -[:CONTENT]->(:Synapse {
    id: "S-101",
    predicate: "CAUSE"
  })
```

#### RDF / Stardog

```turtle
:claim100 a sgf:Synapse ;
  sgf:predicate sgf:BELIEVE ;
  sgf:sourceMode sgf:DirectlyExpressed ;
  sgf:assertionKind sgf:Reported ;
  sgf:hasExperiencer :contractor7 ;
  sgf:hasContent :claim101 ;
  prov:wasDerivedFrom :span42 .

:claim101 a sgf:Synapse ;
  sgf:predicate sgf:CAUSE ;
  sgf:hasCauser :flood ;
  sgf:hasEffect :lowerLevelDamage .
```

#### TypeDB

```typeql
match
  $belief isa synapse,
    has synapse-id "S-100",
    has predicate "BELIEVE";

  $contractor isa entity,
    has canonical-id "contractor-7";

  $cause isa synapse,
    has synapse-id "S-101";

insert
  (synapse: $belief, experiencer: $contractor) isa has-experiencer;
  (synapse: $belief, content: $cause) isa has-content;
```

### Good-case query

```sql
SELECT
  outer_claim.synapse_id AS belief_claim,
  experiencer.canonical_label AS believer,
  inner_claim.synapse_id AS content_claim,
  inner_claim.predicate_id AS content_predicate
FROM synapse outer_claim
JOIN participant_binding experiencer_binding
  ON experiencer_binding.synapse_id = outer_claim.synapse_id
 AND experiencer_binding.role_code = 'EXPERIENCER'
JOIN entity experiencer
  ON experiencer.entity_id = experiencer_binding.target_resource_id
JOIN participant_binding content_binding
  ON content_binding.synapse_id = outer_claim.synapse_id
 AND content_binding.role_code = 'CONTENT'
JOIN synapse inner_claim
  ON inner_claim.synapse_id = content_binding.target_resource_id
WHERE outer_claim.predicate_id = 'BELIEVE';
```

Expected result:

```text
belief_claim: S-100
believer: Contractor
content_claim: S-101
content_predicate: CAUSE
```

### Guard

```text
Guard:
  A source-derived nested claim must not also appear as a direct
  world assertion unless a separate authorized transition establishes it.
```

Illustrative SQL:

```sql
SELECT inner_claim.synapse_id
FROM synapse outer_claim
JOIN participant_binding content_binding
  ON content_binding.synapse_id = outer_claim.synapse_id
 AND content_binding.role_code = 'CONTENT'
JOIN synapse inner_claim
  ON inner_claim.synapse_id = content_binding.target_resource_id
WHERE outer_claim.predicate_id IN ('BELIEVE', 'REPORT', 'DENY', 'QUESTION')
  AND inner_claim.assertion_kind = 'direct'
  AND NOT EXISTS (
    SELECT 1
    FROM finding_basis fb
    WHERE fb.claim_id = inner_claim.synapse_id
  );
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Insert a direct CAUSE claim derived only from the contractor belief.
2. Run the guard.
3. Expect one row.
4. Remove the direct assertion or add a separate authorized Finding.
5. Run the guard.
6. Expect zero rows.
```

### Round-trip test

```text
Out:    the card, its role-bound participant rows, its span anchor, and
        its assertion status — the belief stays a belief.
Back:   rehydration reconstructs "the contractor believes P" and does
        not reconstruct P.
Result: same claim
Lost:   nothing, and this is the card that makes the family's argument:
        a claim that round-trips as P rather than as *someone believes
        P* has lost the only thing that distinguished it. Row equality
        is not claim equality — the rows may match and the claim be
        wrong.
```

### Provenance requirement

```text
Minimum:   assertion status naming who asserted it, the source span
           the card came from, and at least one role-bound participant
Source:    the document or record the card was extracted from; the
           status names the asserting party separately from the
           document that carried the words
Time:      recorded_at on the card, and the source's own date where the
           card is being read as of a past date
Identity:  the hub resolves to a canonical_id; participants resolve to
           canonical_id or to an explicitly unresolved reference
Absent ->  a card with no assertion status is a world fact, and a card
           with no span anchor cannot be re-read against its source. A
           card missing the first is not a weaker claim — it is a
           different kind of claim, and the guard is what catches it.
```

### Common failure modes

1. Belief content projected as a direct assertion -> the guard in
   this card returns the row
2. Span anchor dropped in projection -> the claim cannot be checked
   against the words that produced it -> the guard returns the row
3. Assertion status stored on the participant rather than the hub ->
   the sentence's structure is lost and the claim reads as fact ->
   the guard returns the row

### Canonical objects

```text
Creates:   the synapse card, its participant rows, and its span anchor
Requires:  a canonical_id for the hub, and a source document or record
           to anchor against — neither is minted here
Touches:   the source span, which is referenced rather than rewritten
```

### Cross-domain transfer

```text
Cybersecurity:
  “The detection system suspects credential theft.”

Healthcare:
  “The clinician considers sepsis possible.”

Finance:
  “The model estimates elevated fraud risk.”

Manufacturing:
  “The inspector reported a possible material defect.”

Legal:
  “The witness alleges the contract was altered.”
```

Every case requires the same distinction:

```text
A source may contain P without asserting P directly.
```

### Related patterns

```text
Required next:
  P-02 Role-Bound Participant
  P-03 Source-Span Anchor

Often required:
  P-04 Nested Content
  P-14 Evidence and Proof Trace
  P-19 Multi-Clock Time Anchor

Downstream:
  P-17 Finding Record
  P-18 Decision Record
  P-24 Projection Fidelity Contract
  P-26 Qualified Rehydration
```

***

## P-02 — Role-Bound Participant
### Bind Participants Through Controlled Roles

#### Classification

```text
Family:
  Claim Structure

Primary transition protected:
  Source expression → role-structured claim

Unauthorized transition refused:
  Surface wording → arbitrary permanent relation type
```

### One-line purpose

Represent the semantic function of each participant in a claim through controlled role bindings rather than arbitrary graph labels.

### Trigger

Use this pattern when:

```text
A claim has more than one participant.

The meaning changes when a participant changes role.

A source can express the same relation through different syntax.

Systems must interoperate across different local vocabularies.

A relation may include time, instrument, location, cause,
purpose, content, or other controlled semantic roles.
```

### Problem

Natural language and local schemas vary.

```text
Jane ordered Blender X.

Blender X was ordered by Jane.

The order was placed for Blender X by Jane.

Customer Jane purchased product Blender X.

Jane is the buyer on order O-77.
```

The surface forms differ. The semantic roles remain stable.

```text
AGENT or BUYER:
  Jane

THEME or ITEM:
  Blender X
```

Without a controlled role pattern, systems create an expanding inventory of local relation types and field names.

```text
bought_by

purchased_by

buyer

customer

requester

orderer

placed_order_for
```

Every new vocabulary requires mapping to every other vocabulary.

### Why the simple model fails

A direct edge can express a simple binary relation:

```text
Jane ──ORDERED──► Blender X
```

It becomes insufficient when the relation has more than two roles or when the system must preserve role semantics independently of surface wording.

```text
Jane ordered Blender X for Acme on March 3
using a purchase order approved by A. Rao.
```

A simple edge must either:

```text
Lose information.

Add arbitrary edge properties.

Create a new custom relation type.

Create an event node with ungoverned spokes.
```

The Role-Bound Participant pattern provides a stable grammar instead.

### Minimum semantic form

```text
Synapse
  predicate

ParticipantBinding
  role code
  target resource
  ordinal where needed
```

Example:

```text
ORDER
  AGENT → Jane
  THEME → Blender X
  RECIPIENT → Acme
  TIME → 2026-03-03
  INSTRUMENT → Purchase Order PO-77
```

### What it preserves

```text
The semantic role of each participant.

Cross-sentence stability.

Cross-system interoperability.

N-ary relation structure.

Role validation.

Reordering of surface syntax without semantic loss.
```

### What it does not establish

Role bindings do not establish:

```text
That the claim is true.

That the participant identity is resolved.

That the role vocabulary is universally exhaustive.

That a role is valid for every predicate.

That an authority accepted the claim.
```

### Why it matters

A controlled role vocabulary prevents the **Babel Tax**.

If every system creates open-ended role names, every pair of systems needs mappings.

```text
System A:
  buyer, seller, shipper

System B:
  purchaser, vendor, carrier

System C:
  customer, merchant, logistics provider
```

With \(N\) uncontrolled vocabularies, interoperability work tends toward pairwise mapping growth.

A governed role vocabulary changes the problem:

```text
Each local expression maps once into shared roles.

Interoperation becomes lookup and validation rather than
an endless mapping project.
```

### Cost

```text
Additional participant-binding records.

Role vocabulary governance.

Predicate–role compatibility rules.

More joins than a direct edge.

Need to distinguish semantic roles from application fields.
```

### When not to use

Do not use role bindings merely to avoid a normal property.

```text
Product.color = black
```

does not require a role structure unless the color itself has claim-level semantic life.

Do not create a new role for every domain-specific relation.

```text
Wrong:
  HAS_INSURANCE_CLAIMANT
  HAS_WARRANTY_PURCHASER
  HAS_FRAUD_SUSPECT

Better:
  Use predicate-specific meaning plus stable roles such as
  AGENT, THEME, PATIENT, RECIPIENT, EXPERIENCER, CAUSE, PURPOSE,
  CONTENT, TIME, LOCATION, MANNER, INSTRUMENT, ATTRIBUTE, VALUE.
```

The predicate carries domain specificity. The role carries semantic function.

### Platform encodings

#### UMS / SQL

```sql
CREATE TABLE participant_binding (
  binding_id TEXT PRIMARY KEY,
  synapse_id TEXT NOT NULL,
  role_code TEXT NOT NULL,
  target_resource_id TEXT NOT NULL,
  ordinal INTEGER,
  FOREIGN KEY (synapse_id) REFERENCES synapse(synapse_id)
);
```

#### Neo4j

```cypher
(:Synapse {id: "order-77", predicate: "ORDER"})
  -[:AGENT]->(:Entity {id: "jane"})

(:Synapse {id: "order-77"})
  -[:THEME]->(:Product {id: "blender-x"})

(:Synapse {id: "order-77"})
  -[:RECIPIENT]->(:Organization {id: "acme"})
```

#### RDF

```turtle
:order77 a sgf:Synapse ;
  sgf:predicate sgf:ORDER ;
  sgf:hasAgent :jane ;
  sgf:hasTheme :blenderX ;
  sgf:hasRecipient :acme .
```

#### TypeDB

```typeql
match
  $order isa synapse, has predicate "ORDER";
  $jane isa entity, has canonical-id "jane";
  $blender isa product, has canonical-id "blender-x";
  $acme isa organization, has canonical-id "acme";

insert
  (synapse: $order, agent: $jane) isa has-agent;
  (synapse: $order, theme: $blender) isa has-theme;
  (synapse: $order, recipient: $acme) isa has-recipient;
```

### Good-case query

```sql
SELECT
  s.synapse_id,
  s.predicate_id,
  pb.role_code,
  r.canonical_label
FROM synapse s
JOIN participant_binding pb
  ON pb.synapse_id = s.synapse_id
JOIN resource r
  ON r.resource_id = pb.target_resource_id
WHERE s.synapse_id = 'order-77'
ORDER BY pb.role_code, pb.ordinal;
```

Expected result:

```text
order-77 | ORDER | AGENT     | Jane
order-77 | ORDER | RECIPIENT | Acme
order-77 | ORDER | THEME     | Blender X
```

### Guard

```text
Guard:
  Every role code must belong to the profile’s controlled role vocabulary.
```

```sql
SELECT pb.binding_id, pb.role_code
FROM participant_binding pb
LEFT JOIN role_catalog rc
  ON rc.role_code = pb.role_code
WHERE rc.role_code IS NULL
   OR rc.status <> 'active';
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Insert a participant binding with role code HAS_WARRANTY_BUYER.
2. Run the guard.
3. Expect one row.
4. Replace the role with AGENT and retain warranty meaning in
   the predicate, profile, or related policy context.
5. Run the guard.
6. Expect zero rows.
```

### Round-trip test

```text
Out:    the card and its participant rows, each carrying a role drawn
        from the closed fifteen.
Back:   rehydration reconstructs who did what to whom, with the role
        attached to the binding rather than to the entity.
Result: same claim
Lost:   nothing — provided the role stays on the binding. A role
        migrated onto the entity is the failure this card exists to
        catch, and it round-trips as a clean, well-formed claim about
        the wrong thing. The entity is now "the warranty buyer",
        which is a category claim about a person, not a role in a
        sentence.
```

### Provenance requirement

```text
Minimum:   one role code per participant binding, drawn from the closed
           fifteen, with no invented codes
Source:    the sentence or clause the binding came from
Time:      recorded_at on the binding
Identity:  the participant resolves to a canonical_id or an explicitly
           unresolved reference
Absent ->  a binding with no role is a bare mention. A binding with an
           invented role is worse: it is a vocabulary the schema cannot
           validate, so nothing downstream can refuse it.
```

### Common failure modes

1. Invented role code such as HAS_WARRANTY_BUYER -> the closed
   fifteen is bypassed and no constraint can catch it -> the guard in
   this card returns the row
2. Role written onto the entity instead of the binding -> the entity
   becomes a category rather than a participant -> the guard returns
   the row
3. Two roles invented to express one distinction that the fifteen
   already cover -> the vocabulary grows to fit the data -> the guard
   returns the row

### Canonical objects

```text
Creates:   synapse_participant rows, one per bound participant
Requires:  the canonical role vocabulary and the card the bindings
           attach to
Touches:   the referenced entity, which is not modified by holding a
           role in someone else's sentence
```

### Cross-domain transfer

```text
Healthcare:
  ADMINISTER
    AGENT → Nurse
    THEME → Medication
    PATIENT → Patient
    TIME → Administration time

Cybersecurity:
  ACCESS
    AGENT → User account
    THEME → System
    TIME → Login time
    LOCATION → Network segment

Finance:
  TRANSFER
    AGENT → Sending account
    RECIPIENT → Receiving account
    THEME → Funds
    TIME → Transfer time
```

### Related patterns

```text
Requires:
  P-01 Canonical Synapse Card

Often paired with:
  P-03 Source-Span Anchor
  P-04 Nested Content
  P-10 Dictionary Grounding

Enables:
  P-11 Semantic Profile
  P-17 Finding Record
  P-23 Convenience Relation Projection
```

***

## P-03 — Source-Span Anchor
### Keep the Words That Authorized the Claim

#### Classification

```text
Family:
  Claim Structure

Primary transition protected:
  Source expression → source-grounded claim

Unauthorized transition refused:
  Document-level citation → assumed claim-level support
```

### One-line purpose

Attach each source-derived semantic unit to exact, recoverable source material.

### Trigger

Use this pattern when any of the following may matter:

```text
Exact wording.

Source stance.

Policy clause.

Attribution.

Modality.

Evidence location.

Interpretive dispute.

Quote extraction.

Rehydration.

Audit or appeal.
```

### Problem

A system stores:

```text
Claim:
  “Flood caused the damage.”

Source:
  Contractor report, April 18.
```

A reviewer asks:

```text
Where, exactly?

Did the report say “flood caused,” “may have caused,”
or “the contractor believes flood caused”?

Was this sentence in the final report version?

What text surrounded it?

Can the evidence be retrieved after the PDF is replaced?
```

A document link cannot answer these questions reliably.

### Why the simple model fails

A document-level reference is too broad.

```text
Claim → Report.pdf
```

The claim may have come from:

```text
One sentence.

A table cell.

A footnote.

A heading.

A quotation.

A page image.

A transcript turn.

A record field.

A range of rows.
```

The system needs a source location that can be recovered even when the document is large, revised, re-ingested, or projected elsewhere.

### Minimum semantic form

```text
SourceDocument
  document identity
  version or content hash

SourceSpan
  span identity
  document identity
  selector type
  offsets, page/line, row/column, or media time
  quoted text or re-slice rule

Claim
  → SourceSpan
```

### Canonical example

```text
Source document:
  contractor-report-42.pdf

Version:
  SHA-256: 7ab3...

Source span:
  SP-42
  page: 3
  characters: 81–124
  text:
    “believes flood caused the lower-level damage”

Claim:
  S-100 BELIEVE(...)
  → SP-42
```

### What it preserves

```text
Exact support location.

Document version.

Recoverable wording.

Context for stance and modality.

Auditability.

Rehydration.

Challenge and review.
```

### What it does not establish

A source span does not establish:

```text
That the extraction is correct.

That a claim is true.

That a term is grounded.

That a source is authoritative.

That a claim has been accepted as a Finding.

That an output is permitted for a particular audience.
```

It preserves the source basis. Other patterns govern meaning and consequence.

### Why it matters

The Source-Span Anchor changes a system’s answer from:

```text
“The graph says this.”
```

to:

```text
“This claim was extracted from this version of this source,
at this recoverable location, under this parser or review path.”
```

That is the first step toward accountable explanation.

### Cost

```text
Source ingestion and versioning.

Storage for offsets, selectors, hashes, and optional quote text.

Need to retain or retrieve source artifacts.

Handling of OCR, scanned documents, and unstable source formats.

Potential redaction and retention controls.
```

### When not to use

Do not create fine-grained spans where a stable structured source is already the canonical unit of evidence.

```text
A signed transaction row with immutable primary key,
trusted source system, and sufficient field-level lineage
may not require character offsets.
```

The question is not whether every datum has a span. The question is whether a later reader must inspect the source expression that produced the claim.

### Platform encodings

#### UMS / SQL

```sql
CREATE TABLE source_document (
  document_id TEXT PRIMARY KEY,
  content_hash TEXT NOT NULL,
  source_uri TEXT,
  version_label TEXT
);

CREATE TABLE source_span (
  span_id TEXT PRIMARY KEY,
  document_id TEXT NOT NULL REFERENCES source_document(document_id),
  selector_kind TEXT NOT NULL,
  start_offset INTEGER,
  end_offset INTEGER,
  page_number INTEGER,
  line_start INTEGER,
  line_end INTEGER,
  quoted_text TEXT
);

CREATE TABLE claim_source_span (
  synapse_id TEXT NOT NULL REFERENCES synapse(synapse_id),
  span_id TEXT NOT NULL REFERENCES source_span(span_id),
  PRIMARY KEY (synapse_id, span_id)
);
```

#### Neo4j

```cypher
(:Synapse {id: "S-100"})
  -[:EXPRESSED_IN {
    extractionMethod: "parser-v2.4"
  }]->
(:SourceSpan {
  id: "SP-42",
  documentId: "contractor-report-42",
  contentHash: "7ab3",
  page: 3,
  startOffset: 81,
  endOffset: 124,
  quotedText: "believes flood caused the lower-level damage"
})
```

#### RDF

```turtle
:claim100 prov:wasDerivedFrom :span42 .

:span42 a sgf:SourceSpan ;
  sgf:inDocument :report42 ;
  sgf:contentHash "7ab3" ;
  sgf:pageNumber 3 ;
  sgf:startOffset 81 ;
  sgf:endOffset 124 ;
  sgf:quotedText "believes flood caused the lower-level damage" .
```

#### TypeDB

```typeql
match
  $claim isa synapse, has synapse-id "S-100";
  $span isa source-span,
    has span-id "SP-42",
    has start-offset 81,
    has end-offset 124;

insert
  (synapse: $claim, source-span: $span) isa expressed-in;
```

### Good-case query

```sql
SELECT
  s.synapse_id,
  d.document_id,
  d.content_hash,
  sp.page_number,
  sp.start_offset,
  sp.end_offset,
  sp.quoted_text
FROM synapse s
JOIN claim_source_span css
  ON css.synapse_id = s.synapse_id
JOIN source_span sp
  ON sp.span_id = css.span_id
JOIN source_document d
  ON d.document_id = sp.document_id
WHERE s.synapse_id = 'S-100';
```

Expected result:

```text
S-100 | contractor-report-42 | 7ab3 | 3 | 81 | 124 |
“believes flood caused the lower-level damage”
```

### Guard

```text
Guard:
  Every source-derived claim must have at least one recoverable
  source basis.
```

```sql
SELECT s.synapse_id
FROM synapse s
WHERE s.source_mode IN ('directly_expressed', 'attributed', 'extracted')
  AND NOT EXISTS (
    SELECT 1
    FROM claim_source_span css
    WHERE css.synapse_id = s.synapse_id
  );
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Create a source-derived Synapse without a SourceSpan.
2. Run the guard.
3. Expect one row.
4. Attach a valid span.
5. Run the guard.
6. Expect zero rows.
```

### Round-trip test

```text
Out:    the card and its span — document, start, end, and the source
        version the offsets refer to.
Back:   rehydration re-slices the original document at those offsets
        and recovers the exact words the card came from.
Result: same claim
Lost:   nothing, if and only if the offsets are pinned to a source
        version. An offset against "the current document" is not a
        span, it is a promise; re-slice against an edited source and
        the round trip returns different words and nobody can tell.
```

### Provenance requirement

```text
Minimum:   document identity, source version, start and end offsets,
           and the card's link to that span
Source:    the document itself; the span names which version of it
Time:      the source version, which is what makes the offsets
           meaningful rather than accidental
Identity:  the document resolves to a stable identifier, not a path
Absent ->  a source-derived card with no span is a claim nobody can
           check against the words that produced it. It does not
           become merely less trustworthy — it becomes unreviewable,
           and the guard is the only thing standing between it and a
           finding.
```

### Common failure modes

1. Span omitted on a source-derived card -> the claim is unreviewable
   against its source -> the guard in this card returns the row
2. Offsets stored without a source version -> re-slicing after an edit
   returns different words -> the guard returns the row
3. Span pointing at the document rather than the passage -> the
   reviewer must find the words themselves -> the guard returns the row

### Canonical objects

```text
Creates:   source_span rows
Requires:  a document identity and a versioned source — the span
           references them and never rewrites them
Touches:   the card, by reference only
```

### Cross-domain transfer

```text
Legal:
  A Finding links to a specific paragraph in a contract or filing.

Healthcare:
  A clinical interpretation links to a note, lab result, or report span.

Cybersecurity:
  An incident claim links to a log range, alert payload, or analyst note.

Finance:
  A fraud decision links to transaction records, review notes,
  and policy clauses.

AI:
  A generated answer links to the retrieved passages and
  canonical claims that authorized it.
```

### Related patterns

```text
Requires:
  P-01 Canonical Synapse Card

Often paired with:
  P-04 Nested Content
  P-14 Evidence and Proof Trace
  P-19 Multi-Clock Time Anchor
  P-26 Qualified Rehydration

Enables:
  P-24 Projection Fidelity Contract
  P-27 Progressive Explanation Ladder
  P-30 Semantic CI and Guard Battery
```

***

## P-04 — Nested Content
### Preserve “Said That,” “Believed That,” and “Denied That”

#### Classification

```text
Family:
  Claim Structure

Primary transition protected:
  Source expression → scoped structured claim

Unauthorized transition refused:
  X said / believed / denied / asked P → P
```

### One-line purpose

Represent a proposition inside another claim without promoting the embedded proposition into an unqualified assertion.

### Trigger

Use this pattern when the source contains:

```text
X said that P.

X believes that P.

X denied that P.

X asked whether P.

It may be that P.

If P, then Q.

The policy requires that P.

The reviewer concluded that P.
```

### Problem

Natural language frequently contains claims about claims.

```text
The contractor believes flood caused the damage.

The engineer denies that the drainage failed.

The policy states that coverage applies if the defect existed
before delivery.

The model estimates that fraud risk is elevated.

The board asked whether the report was complete.
```

A system that represents only the inner proposition loses the outer act.

### Why the simple model fails

```text
Source:
  Contractor believes flood caused damage.

Flat graph:
  Damage ──CAUSED_BY──► Flood
```

The graph has converted a belief into a direct causal assertion.

The same defect appears in many forms.

```text
“X denied P”
→ not-P

“X asked whether P”
→ P

“P may be true”
→ P

“If P then Q”
→ P and Q

“Policy requires P”
→ P is satisfied
```

The direct representation does not merely simplify. It changes what the system says.

### Minimum semantic form

```text
Outer Synapse
  predicate:
    BELIEVE / REPORT / DENY / QUESTION / REQUIRE / POSSIBLE / etc.

  participant:
    experiencer / agent / authority as appropriate

  CONTENT:
    Inner Synapse
```

### Canonical examples

#### Belief

```text
BELIEVE
  EXPERIENCER → Contractor
  CONTENT → CAUSE(Flood, Damage)
```

#### Report

```text
REPORT
  AGENT → Technician
  CONTENT → POSSIBLE(OVERHEATING(Blender X))
```

#### Policy condition

```text
REQUIRE
  AGENT → Warranty Policy
  CONTENT → CONDITION(Defect existed before delivery)
```

#### Denial

```text
DENY
  AGENT → Board
  CONTENT → MEET(Bob, Bill)
```

The denial is an act by the Board. It does not establish the negation of the inner proposition.

### What it preserves

```text
Scope.

Source stance.

Attribution.

Modality.

Question status.

Denial status.

Policy condition structure.

Nested semantic structure.

Correct rendering and explanation.
```

### What it does not establish

Nested Content does not establish:

```text
Truth of the inner proposition.

Falsity of the inner proposition when denied.

Acceptance of the outer claim.

Authority to act.

Policy satisfaction.

Disclosure permission.
```

### Why it matters

Nested Content is the pattern that prevents systems from laundering language into fact.

It is particularly important for:

```text
Reports.

Testimony.

Expert opinions.

Clinical assessments.

Model outputs.

Legal statements.

Policy conditions.

Customer disputes.

AI-generated hypotheses.
```

If the system cannot distinguish a statement from a report of a statement, it does not know what it knows.

### Cost

```text
Additional Synapse objects.

CONTENT bindings.

Deeper queries.

Need for scoped rendering.

Potentially recursive traversal.

More complex projection logic.
```

### When not to use

Do not create Nested Content for a simple direct assertion.

```text
“The lab measured 0.4 ohm.”
```

may be represented as a measurement claim with source and evidence. It does not require a content relation unless the source makes a claim about that measurement.

### Platform encodings

#### UMS / SQL

```sql
INSERT INTO synapse (
  synapse_id,
  predicate_id,
  source_mode,
  assertion_kind
)
VALUES
  ('S-100', 'BELIEVE', 'directly_expressed', 'reported'),
  ('S-101', 'CAUSE', 'embedded_content', NULL);

INSERT INTO participant_binding (
  binding_id,
  synapse_id,
  role_code,
  target_resource_id
)
VALUES
  ('B-100-1', 'S-100', 'EXPERIENCER', 'contractor-7'),
  ('B-100-2', 'S-100', 'CONTENT', 'S-101'),
  ('B-101-1', 'S-101', 'CAUSE', 'flood-2026'),
  ('B-101-2', 'S-101', 'EFFECT', 'damage-42');
```

#### Neo4j

```cypher
(:Synapse {id: "S-100", predicate: "BELIEVE"})
  -[:EXPERIENCER]->
(:Entity {id: "contractor-7"})

(:Synapse {id: "S-100"})
  -[:CONTENT]->
(:Synapse {id: "S-101", predicate: "CAUSE"})
```

#### RDF

```turtle
:belief100 a sgf:Synapse ;
  sgf:predicate sgf:BELIEVE ;
  sgf:hasExperiencer :contractor7 ;
  sgf:hasContent :cause101 .

:cause101 a sgf:Synapse ;
  sgf:predicate sgf:CAUSE ;
  sgf:hasCause :flood2026 ;
  sgf:hasEffect :damage42 .
```

#### TypeDB

```typeql
match
  $belief isa synapse, has predicate "BELIEVE";
  $cause isa synapse, has predicate "CAUSE";
  $contractor isa entity, has canonical-id "contractor-7";

insert
  (synapse: $belief, experiencer: $contractor) isa has-experiencer;
  (synapse: $belief, content: $cause) isa has-content;
```

### Good-case query

```sql
SELECT
  outer_claim.synapse_id AS outer_claim,
  outer_claim.predicate_id AS outer_predicate,
  inner_claim.synapse_id AS inner_claim,
  inner_claim.predicate_id AS inner_predicate
FROM synapse outer_claim
JOIN participant_binding pb
  ON pb.synapse_id = outer_claim.synapse_id
 AND pb.role_code = 'CONTENT'
JOIN synapse inner_claim
  ON inner_claim.synapse_id = pb.target_resource_id
WHERE outer_claim.predicate_id IN ('BELIEVE', 'REPORT', 'DENY', 'QUESTION');
```

Expected result:

```text
S-100 | BELIEVE | S-101 | CAUSE
```

### Guard

```text
Guard:
  An embedded content claim must not be projected as a direct
  assertion unless a separate authorized Finding or Decision
  establishes it.
```

```sql
SELECT c.synapse_id
FROM synapse c
WHERE c.source_mode = 'embedded_content'
  AND c.assertion_kind = 'direct'
  AND NOT EXISTS (
    SELECT 1
    FROM finding_basis fb
    WHERE fb.claim_id = c.synapse_id
  );
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Mark S-101 as a direct assertion.
2. Run the guard.
3. Expect one row.
4. Restore embedded status or create an explicit authorized
   Finding that establishes the causal claim.
5. Run the guard.
6. Expect zero rows.
```

### Round-trip test

```text
Out:    the outer claim, its assertion status, and the inner claim it
        contains — the containment survives.
Back:   rehydration reconstructs "the outer claim contains the inner
        claim", and the inner claim is reachable without being lifted.
Result: same claim
Lost:   nothing. What must not happen is the reverse: the inner claim
        promoted to a sibling. That round-trips as a well-formed pair
        of independent claims, with the same rows and a different
        structure, which is why this card's round trip is about
        structure surviving rather than fields surviving.
```

### Provenance requirement

```text
Minimum:   the containing relation between outer and inner, and the
           inner claim's own status marking it as contained rather than
           asserted
Source:    the sentence the nesting was extracted from — nesting is a
           fact about a sentence, not about the world
Time:      recorded_at on the containment relation
Identity:  both claims resolve to canonical ids
Absent ->  a contained claim with no containing relation has been
           flattened into the outer one. It does not become a
           co-equal assertion; it becomes invisible, and the outer
           claim now asserts more than anyone said.
```

### Common failure modes

1. Inner claim flattened into the outer -> the outer asserts content
   its speaker only contained -> the guard in this card returns the row
2. Inner claim promoted to a sibling -> a contained attribution becomes
   an independent assertion -> the guard returns the row
3. Containment recorded without the inner's status -> the two claims
   are indistinguishable from a pair of assertions -> the guard
   returns the row

### Canonical objects

```text
Creates:   the containment relation between two existing claims
Requires:  both cards, which must already exist — nesting is a relation
           between claims, not a way of creating one
Touches:   the inner claim's status, which must remain contained
```

### Cross-domain transfer

```text
Cybersecurity:
  “The detection system suspects credential theft.”

Healthcare:
  “The clinician considers sepsis possible.”

Finance:
  “The model estimates elevated fraud risk.”

Legal:
  “The witness denied that the agreement was amended.”

AI:
  “The model proposes that the policy clause may apply.”
```

### Related patterns

```text
Requires:
  P-01 Canonical Synapse Card
  P-02 Role-Bound Participant

Often paired with:
  P-03 Source-Span Anchor
  P-13 Candidate, Ghost, and Gap
  P-14 Evidence and Proof Trace
  P-26 Qualified Rehydration

Guarded by:
  No-Silent-Promotion Rule
  P-30 Semantic CI and Guard Battery
```

***

## P-05 — Ordered Synapse Stream
### Preserve the Order That Changes the Meaning

#### Classification

```text
Family:
  Claim Structure

Primary transition protected:
  Ordered source or process → ordered semantic record

Unauthorized transition refused:
  One kind of order → another kind of order by implication
```

### One-line purpose

Represent a specific meaningful order among claims, events, steps, or utterances.

### Trigger

Use this pattern when order affects:

```text
Procedure.

Workflow legality.

Narrative interpretation.

Event chronology.

Conversation turn-taking.

Causal review.

Evidence chain.

Decision sequence.

Version history.
```

### Problem

A system has several claims.

```text
Inspection occurred.

Measurement occurred.

Finding was accepted.

Decision was issued.
```

A simple collection preserves membership. It does not preserve the required order.

The system may know all four claims while being unable to say:

```text
Did the measurement precede the Finding?

Was the Decision issued before the evidence arrived?

Did the procedure follow the required sequence?

Did this statement occur before or after a denial?

Is this text order, event order, or review order?
```

### Why the simple model fails

A single timestamp is often used as a substitute for every order.

That fails because different orders answer different questions.

```text
Text order:
  How the document presents claims.

Narrative order:
  How a story presents events.

Event order:
  When events occurred in the world.

Procedure order:
  What must happen before another step is permitted.

Review order:
  When a claim was considered, accepted, or rejected.
```

These may differ.

A policy may state a procedure in one order, describe a prior event in another, and be revised at a later time.

### Minimum semantic form

```text
Ordered relation
  source item
  target item
  order kind
  ordinal or precedence condition
  source or procedure basis as needed
```

### Canonical example

```text
Inspection
  PROCEDURALLY_NEXT → Measurement

Measurement
  PROCEDURALLY_NEXT → Finding

Finding
  PROCEDURALLY_NEXT → Decision
```

The `PROCEDURALLY_NEXT` relation is not the same as event time.

```text
The measurement might be recorded after the Finding
if an ingestion delay occurred.

The procedure order remains distinct.
```

### What it preserves

```text
Explicit order kind.

Step sequence.

Narrative order.

Temporal reconstruction.

Procedure validation.

Precondition and dependency structure.
```

### What it does not establish

Ordered streams do not establish:

```text
Causation.

Truth.

Authority.

Policy validity.

That every adjacent pair has no intervening event.

That text order equals event order.
```

### Why it matters

The pattern prevents a subtle but common system error:

```text
Then
→ therefore

Earlier
→ caused

Later evidence
→ basis for earlier Decision

Text sequence
→ procedural sequence
```

Order is often evidence. It is not automatically cause, justification, or authority.

### Cost

```text
Additional ordering relations.

Need to name order kinds.

Potential recursive traversal.

Handling concurrent, partial, or uncertain order.

Need to avoid cycles where the order type must be acyclic.
```

### When not to use

Do not use ordered streams for a set whose members have no meaningful sequence.

```text
A collection of applicable taxonomies.

A set of aliases.

Independent product attributes.
```

Do not infer order where the source does not provide it.

### Platform encodings

#### UMS / SQL

```sql
CREATE TABLE ordered_relation (
  relation_id TEXT PRIMARY KEY,
  from_resource_id TEXT NOT NULL,
  to_resource_id TEXT NOT NULL,
  order_kind TEXT NOT NULL,
  ordinal INTEGER,
  source_basis_id TEXT
);
```

#### Neo4j

```cypher
(:Synapse {id: "inspection-1"})
  -[:NEXT {
    orderKind: "procedural",
    ordinal: 1
  }]->
(:Synapse {id: "measurement-1"})
```

#### RDF

```turtle
:inspection1 sgf:procedurallyNext :measurement1 .
:measurement1 sgf:procedurallyNext :finding1 .
:finding1 sgf:procedurallyNext :decision1 .
```

#### TypeDB

```typeql
match
  $inspection isa synapse, has synapse-id "inspection-1";
  $measurement isa synapse, has synapse-id "measurement-1";

insert
  (before: $inspection, after: $measurement)
    isa procedurally-next;
```

### Good-case query

```sql
WITH RECURSIVE stream AS (
  SELECT
    from_resource_id,
    to_resource_id,
    order_kind,
    1 AS depth
  FROM ordered_relation
  WHERE from_resource_id = 'inspection-1'
    AND order_kind = 'procedural'

  UNION ALL

  SELECT
    r.from_resource_id,
    r.to_resource_id,
    r.order_kind,
    s.depth + 1
  FROM ordered_relation r
  JOIN stream s
    ON r.from_resource_id = s.to_resource_id
  WHERE r.order_kind = 'procedural'
)
SELECT *
FROM stream
ORDER BY depth;
```

Expected result:

```text
inspection-1 → measurement-1 → finding-1 → decision-1
```

### Guard

```text
Guard:
  A procedural order graph must not contain a cycle.
```

```sql
WITH RECURSIVE path AS (
  SELECT
    from_resource_id AS start_id,
    to_resource_id AS current_id,
    from_resource_id || '>' || to_resource_id AS route
  FROM ordered_relation
  WHERE order_kind = 'procedural'

  UNION ALL

  SELECT
    p.start_id,
    r.to_resource_id,
    p.route || '>' || r.to_resource_id
  FROM path p
  JOIN ordered_relation r
    ON r.from_resource_id = p.current_id
   AND r.order_kind = 'procedural'
  WHERE instr(p.route, r.to_resource_id) = 0
)
SELECT start_id, current_id, route
FROM path
WHERE start_id = current_id;
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Add Decision → Inspection with order kind procedural.
2. Run the cycle guard.
3. Expect one or more rows.
4. Remove the invalid relation.
5. Run the guard.
6. Expect zero rows.
```

### Round-trip test

```text
Out:    the ordered stream, each element carrying its ordinal and its
        order kind.
Back:   rehydration reads the stream back in ordinal order and
        reconstructs the sequence.
Result: same claim
Lost:   the ordering survives; the *reason* for the ordering may not.
        A procedural order and a temporal order are different claims
        made by the same ordinals, and if order kind is projected as a
        bare number the round trip returns "these came in this order"
        and loses "these came in this order because a procedure said
        so."
```

### Provenance requirement

```text
Minimum:   ordinal on every element, order kind on the stream, and the
           relation type between consecutive elements
Source:    the document or process that establishes the sequence — for
           a procedural order, the procedure; for a temporal one, the
           timestamps
Time:      for temporal streams the element timestamps; for procedural
           streams the procedure's version, which is what makes the
           order reproducible
Identity:  each element resolves to a canonical id
Absent ->  an ordinal with no order kind is a sequence with no claim
           attached. It does not become merely an unordered set; it
           becomes a claim that an order existed for a reason nobody
           recorded, which is the same defect as a Finding with no
           authority.
```

### Common failure modes

1. Order kind omitted -> a procedural sequence reads as a temporal
   one -> the guard in this card returns the row
2. Ordinals renumbered on insertion -> every downstream position claim
   is wrong without any error being raised -> the guard returns the row
3. Element references a card that was superseded -> the stream reads
   as a sequence of current claims -> the guard returns the row

### Canonical objects

```text
Creates:   the ordered stream and its element rows
Requires:  the element cards and the relation type that orders them
Touches:   element ordinals, which this pattern owns and no other does
```

### Cross-domain transfer

```text
Healthcare:
  Triage → assessment → diagnosis → treatment order.

Cybersecurity:
  Detection → triage → containment → eradication → recovery.

Manufacturing:
  Inspection → deviation → review → batch release.

Finance:
  Alert → investigation → finding → account action → appeal.

Software:
  Incident detection → mitigation → root-cause finding → postmortem.
```

### Related patterns

```text
Often paired with:
  P-19 Multi-Clock Time Anchor
  P-20 Correction and Supersession Row
  P-22 Transition Receipt

May contain:
  P-06 Recursive Synapse Group

May govern:
  P-17 Finding Record
  P-18 Decision Record
```

***

## P-06 — Recursive Synapse Group
### Preserve Arguments, Procedures, and Evidence Packets

#### Classification

```text
Family:
  Claim Structure

Primary transition protected:
  Related claim collection → meaningful semantic unit

Unauthorized transition refused:
  Flat collection → assumed argument, procedure, or bundle
```

### One-line purpose

Represent claims and groups of claims that belong together for a named reason.

### Trigger

Use this pattern when a system must preserve:

```text
An argument.

A procedure.

An evidence packet.

A decision package.

A narrative segment.

A set of alternatives.

A policy test.

A review bundle.

A multi-step explanation.
```

### Problem

A system stores five claims.

```text
The technician observed scorch marks.

The lab measured 0.4 ohm.

The policy covers manufacturing defects.

A reviewer accepted a Finding.

A. Rao approved a refund.
```

A graph can link the claims in many ways. It may still be unable to say:

```text
Which claims were considered together?

Which evidence package supported the Finding?

Which procedure produced the Decision?

Which alternatives were evaluated but not chosen?

Which claims form one argument rather than merely being nearby?
```

### Why the simple model fails

A set of generic links does not preserve a higher-order unit.

```text
Claim A ──RELATED_TO──► Claim B
Claim B ──RELATED_TO──► Claim C
Claim C ──RELATED_TO──► Claim D
```

The graph may be connected. It does not tell a reader whether the connected claims form:

```text
An evidence packet.

A procedure.

A narrative.

An argument.

A set of alternatives.

A policy condition bundle.

A review dossier.
```

The missing structure is not another edge. It is a container with a declared kind.

### Minimum semantic form

```text
SynapseGroup
  group_id
  group_kind
  member bindings
  optional group-level source, time, authority, or status

Members:
  Synapse and/or SynapseGroup
```

The group is recursive because larger structures are built from smaller ones.

### Canonical example

```text
Group G-RefundReview
  kind: evidence-and-decision-bundle

Members:
  Purchase claim
  Technician report claim
  Laboratory measurement claim
  Policy clause claim
  Finding F-88
  Decision D-11
```

A later appeal can add another group.

```text
Group G-Appeal
  kind: appeal-package

Members:
  G-RefundReview
  Engineering report
  Appeal Finding
  Appeal Decision
```

### What it preserves

```text
Higher-order composition.

Declared group purpose.

Membership.

Recursive structure.

Group-level evidence or authority.

Procedure and argument boundaries.

Alternative sets.
```

### What it does not establish

A group does not establish:

```text
That every member supports every other member.

That membership implies sequence.

That the group’s conclusion is true.

That a group is authorized.

That all members are visible to all audiences.
```

Those require typed links, order relations, authority, and projection patterns.

### Why it matters

Groups prevent the system from treating every multi-claim structure as either:

```text
A flat list.

A generic graph component.

A sequence.

A document.
```

Arguments, procedures, alternatives, and evidence packets are different structures. A group gives each one an address and kind.

### Cost

```text
Additional group objects and membership records.

Need for controlled group kinds.

Potential recursive traversal.

Need to distinguish group membership from support,
sequence, and containment.
```

### When not to use

Do not create a group merely because two claims are related.

Use a Typed Beside Link when two independent claims have one named relation.

Use an Ordered Synapse Stream when sequence is the relevant structure.

Use Nested Content when one claim is inside the scope of another.

### Platform encodings

#### UMS / SQL

```sql
CREATE TABLE synapse_group (
  group_id TEXT PRIMARY KEY,
  group_kind TEXT NOT NULL,
  status TEXT,
  created_at TEXT NOT NULL
);

CREATE TABLE group_member (
  group_id TEXT NOT NULL REFERENCES synapse_group(group_id),
  member_resource_id TEXT NOT NULL,
  ordinal INTEGER,
  PRIMARY KEY (group_id, member_resource_id)
);
```

#### Neo4j

```cypher
(:SynapseGroup {
  id: "G-RefundReview",
  kind: "evidence-and-decision-bundle"
})
  -[:HAS_MEMBER]->
(:Synapse {id: "technician-report-1"})
```

#### RDF

```turtle
:refundReview a sgf:SynapseGroup ;
  sgf:groupKind sgf:EvidenceAndDecisionBundle ;
  sgf:hasMember :purchaseClaim, :reportClaim, :measurementClaim,
                :policyClaim, :finding88, :decision11 .
```

#### TypeDB

```typeql
match
  $group isa synapse-group,
    has group-id "G-RefundReview";
  $finding isa finding, has finding-id "F-88";

insert
  (group: $group, member: $finding) isa has-member;
```

### Good-case query

```sql
WITH RECURSIVE group_tree AS (
  SELECT
    gm.group_id,
    gm.member_resource_id,
    1 AS depth
  FROM group_member gm
  WHERE gm.group_id = 'G-Appeal'

  UNION ALL

  SELECT
    gm.group_id,
    gm.member_resource_id,
    gt.depth + 1
  FROM group_tree gt
  JOIN group_member gm
    ON gm.group_id = gt.member_resource_id
)
SELECT *
FROM group_tree
ORDER BY depth, group_id;
```

Expected result includes:

```text
G-Appeal
  → G-RefundReview
  → EngineeringReport
  → AppealFinding
  → AppealDecision

G-RefundReview
  → PurchaseClaim
  → TechnicianReport
  → Measurement
  → PolicyClause
  → Finding
  → Decision
```

### Guard

```text
Guard:
  A recursive group must not contain itself, directly or indirectly.
```

The same recursive-cycle strategy used for ordered streams applies here.

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Add G-RefundReview as a member of itself.
2. Run the group-cycle guard.
3. Expect one or more rows.
4. Remove the self-membership.
5. Run the guard.
6. Expect zero rows.
```

### Round-trip test

```text
Out:    the group, its membership rows, and the nesting depth of each
        member.
Back:   rehydration rebuilds the group and can walk its members.
Result: same claim
Lost:   nothing — and this card is where rehydration earns its name.
        "If the thought cannot be put back together, you stored the
        bag." A group whose members cannot be reassembled from their
        membership rows has round-tripped into a pile, and the
        round trip is the test that tells the two apart.
```

### Provenance requirement

```text
Minimum:   membership rows with an ordinal or an explicit ordering
           basis, a group kind, and a depth value that is derivable
           rather than asserted
Source:    whatever established the grouping — a document section, a
           review packet, a process step. A group with no such source
           is an author's grouping and must say so.
Time:      recorded_at on the group; membership rows may carry their own
Identity:  group and member both resolve to canonical ids
Absent ->  a group with no members is an empty container and round-trips
           to nothing; a group whose members are only nominally
           present has lost the grouping itself, which is the thing
           the pattern exists to keep.
```

### Common failure modes

1. Self-membership introduced -> the group contains itself and has no
   reconstructible depth -> the guard in this card returns the row
2. Membership stored without an ordering basis -> the group reassembles
   in an arbitrary order -> the guard returns the row
3. Nested group flattened into its parent -> the inner grouping is
   lost and the outer appears to hold items it never grouped -> the
   guard returns the row

### Canonical objects

```text
Creates:   synapse_group and group membership rows
Requires:  the member cards, which must exist first — a group is a
           relation over claims, not a way of making them
Touches:   nesting depth, which must be derived and never stored as an
           independent truth
```

Healthcare:
  Care episode:
    observations, test results, diagnosis, treatment plan,
    consent, discharge summary.

Legal:
  Motion package:
    claims, exhibits, authorities, argument sections, requested relief.

Manufacturing:
  Batch-release package:
    measurements, deviations, review, quality finding,
    release decision.
```

### Related patterns

```text
Requires:
  P-01 Canonical Synapse Card

Often paired with:
  P-05 Ordered Synapse Stream
  P-07 Typed Beside Link
  P-14 Evidence and Proof Trace
  P-17 Finding Record
  P-18 Decision Record

Projected through:
  P-24 Projection Fidelity Contract
  P-25 ProjectionContract
```

***

## P-07 — Typed Beside Link
### Relate Independent Claims Without Hiding the Relation

#### Classification

```text
Family:
  Claim Structure

Primary transition protected:
  Independent claims → explicit governed relation

Unauthorized transition refused:
  Generic relatedness → assumed support, conflict, explanation,
  causation, or supersession
```

### One-line purpose

Connect independently meaningful claims or groups through a controlled typed relation.

### Trigger

Use this pattern when one claim or group:

```text
Supports another.

Challenges another.

Contradicts another.

Explains another.

Qualifies another.

Supersedes another.

Offers an alternative to another.

Depends on another.

Is caused by another.

Is relevant to another in a defined way.
```

### Problem

A graph contains two claims.

```text
Technician observed scorch marks.

Laboratory measured 0.4 ohm resistance.
```

The system links them:

```text
Claim A ──RELATED_TO──► Claim B
```

The link is technically valid. It is semantically empty.

A reader cannot tell whether the measurement:

```text
Supports the observation.

Contradicts the observation.

Explains the observation.

Occurred after the observation.

Supersedes the observation.

Merely belongs to the same case.
```

### Why the simple model fails

Generic links turn distinct logical and institutional relationships into the same graph shape.

```text
RELATED_TO

ASSOCIATED_WITH

CONNECTED_TO

RELEVANT_TO
```

These labels may be acceptable for exploratory navigation. They are insufficient for consequential reasoning, explanation, revision, or audit.

The relation between claims can itself change what downstream systems may infer or display.

```text
SUPPORTS:
  May contribute to a Finding.

CONTRADICTS:
  Must prevent false certainty.

SUPERSEDES:
  Changes current standing while preserving prior history.

EXPLAINS:
  Supports a reader-facing explanation.

ALTERNATIVE_TO:
  Preserves competing interpretations.
```

### Minimum semantic form

```text
TypedLink
  link_id
  link_type
  source claim or group
  target claim or group
  source basis and status as needed
```

The link can be represented physically as a relationship or an object depending on whether it needs its own source, time, evidence, authority, or lifecycle.

### Canonical example

```text
Measurement M-1:
  Lab measured winding resistance at 0.4 ohm.

Finding F-88:
  Manufacturing defect likely.

Typed link:
  M-1 ──SUPPORTS──► F-88
```

A second claim may qualify the same Finding.

```text
EngineeringReport E-4
  ──QUALIFIES──►
Finding F-88
```

The Finding can therefore remain nuanced:

```text
Supported by laboratory measurement.

Qualified by engineering context.

Accepted under stated authority.

Not simplified to an unqualified world fact.
```

### What it preserves

```text
The kind of relation among claims.

Directionality.

Argument structure.

Conflict.

Revision.

Support.

Explanation.

Alternative readings.

Dependency.
```

### What it does not establish

A typed link does not establish:

```text
Truth of either endpoint.

Authority for action.

That the link is symmetric.

That support is sufficient.

That sequence or causation follows from support.

That a projected output may expose the relation.
```

### Why it matters

Typed Beside Links allow a system to keep claims independent while recording how they bear on one another.

This is essential for:

```text
Evidence graphs.

Conflict handling.

Appeals.

Revision chains.

Explanation graphs.

Policy reasoning.

Scientific or technical argument.

AI answer provenance.
```

### Cost

```text
Controlled link vocabulary.

Potential relation object if link needs evidence or time.

More graph traversal and validation.

Need to distinguish link semantics carefully.
```

### When not to use

Do not use a Typed Beside Link when:

```text
The proposition is embedded in the outer claim.
  Use P-04 Nested Content.

The claims form one group.
  Use P-06 Recursive Synapse Group.

The main distinction is sequence.
  Use P-05 Ordered Synapse Stream.

The relation is a simple settled entity relation.
  Use a direct edge or property.
```

### Platform encodings

#### UMS / SQL

```sql
CREATE TABLE typed_link (
  link_id TEXT PRIMARY KEY,
  link_type TEXT NOT NULL,
  source_resource_id TEXT NOT NULL,
  target_resource_id TEXT NOT NULL,
  source_basis_id TEXT,
  status TEXT
);
```

#### Neo4j

```cypher
(:Synapse {id: "measurement-1"})
  -[:SUPPORTS {
    linkId: "link-71",
    status: "active"
  }]->
(:Finding {id: "F-88"})
```

If the relation itself needs full evidence or lifecycle, represent it as a node:

```cypher
(:Synapse {id: "measurement-1"})
  -[:SOURCE]->
(:TypedLink {id: "link-71", type: "SUPPORTS"})
  -[:TARGET]->
(:Finding {id: "F-88"})
```

#### RDF

```turtle
:measurement1 sgf:supports :finding88 .

:link71 a sgf:TypedLink ;
  sgf:linkType sgf:SUPPORTS ;
  sgf:source :measurement1 ;
  sgf:target :finding88 .
```

#### TypeDB

```typeql
match
  $measurement isa synapse, has synapse-id "measurement-1";
  $finding isa finding, has finding-id "F-88";

insert
  (support: $measurement, supported: $finding) isa supports;
```

### Good-case query

```sql
SELECT
  source.synapse_id AS source_claim,
  link.link_type,
  target.resource_id AS target_record
FROM typed_link link
JOIN synapse source
  ON source.synapse_id = link.source_resource_id
JOIN resource target
  ON target.resource_id = link.target_resource_id
WHERE link.target_resource_id = 'F-88'
ORDER BY link.link_type, source_claim;
```

Expected result:

```text
measurement-1 | SUPPORTS  | F-88
engineering-4 | QUALIFIES | F-88
```

### Guard

```text
Guard:
  A link type must belong to the active controlled link vocabulary,
  and no link marked SUPERSEDES may omit basis, authority, or time.
```

Illustrative SQL:

```sql
SELECT l.link_id, l.link_type
FROM typed_link l
LEFT JOIN link_catalog c
  ON c.link_type = l.link_type
WHERE c.link_type IS NULL
   OR c.status <> 'active'
UNION ALL
SELECT l.link_id, l.link_type
FROM typed_link l
WHERE l.link_type = 'SUPERSEDES'
  AND (
    l.source_basis_id IS NULL
    OR l.status IS NULL
  );
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Insert a typed link with type RELATED_TO_NOT_SURE.
2. Run the vocabulary guard.
3. Expect one row.
4. Replace it with a controlled type or identify a real vocabulary gap.
5. Run the guard.
6. Expect zero rows.
```

### Round-trip test

```text
Out:    the link, its controlled type, and the basis on which the two
        claims were linked.
Back:   rehydration reconstructs not merely that A and B are related
        but *how* — supports, qualifies, contradicts, and so on.
Result: same claim
Lost:   the link's basis, if the type is projected without it. Two
        claims joined by an edge and two claims joined by a typed
        edge with a basis are different claims, and the bare edge
        round-trips as the weaker one. An untyped relation between two
        predicates is the thing this family refuses.
```

### Provenance requirement

```text
Minimum:   a controlled link type, and the basis for making the link
Source:    whoever established the relation between the two claims —
           not the extractor, which found the claims and did not
           establish that they are related
Time:      recorded_at, plus the time of the underlying claim if the
           relation is time-sensitive
Identity:  both endpoints resolve to canonical ids
Absent ->  a link with no basis is an assertion that the two claims
           are related, made by nobody. It does not become a weak
           link; it becomes an unattributed relationship, which is
           the one object the vocabulary guard exists to prevent.
```

### Common failure modes

1. Invented link type such as RELATED_TO_NOT_SURE -> the controlled
   vocabulary is bypassed and uncertainty is encoded in a type name
   -> the guard in this card returns the row
2. Link created with no basis -> an unattributed relationship between
   two claims -> the guard returns the row
3. Type projected without the basis -> downstream readers see
   adjacency and infer relation -> the guard returns the row

### Canonical objects

```text
Creates:   semantic_link rows
Requires:  both endpoint claims and the controlled link vocabulary
Touches:   neither endpoint — a beside-link relates claims and does not
           alter either one
```

### Cross-domain transfer

```text
Healthcare:
  Test result SUPPORTS diagnosis.
  Later test QUALIFIES diagnosis.

Cybersecurity:
  Log event SUPPORTS incident Finding.
  Analyst note CONTRADICTS attribution hypothesis.

Finance:
  Transaction pattern SUPPORTS fraud suspicion.
  Verified customer statement QUALIFIES account-hold Decision.

Legal:
  Exhibit SUPPORTS claim.
  Filing SUPERSEDES prior filing.
  Alternative interpretation CONTRADICTS asserted reading.
```

### Related patterns

```text
Requires:
  P-01 Canonical Synapse Card or another addressable claim object

Often paired with:
  P-06 Recursive Synapse Group
  P-14 Evidence and Proof Trace
  P-15 Conflict and Supersession
  P-20 Correction and Supersession Row

Enables:
  P-17 Finding Record
  P-27 Progressive Explanation Ladder
```
---

*Part of [Knowledge Graph Design Patterns](README.md).*
