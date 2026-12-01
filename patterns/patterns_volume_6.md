# Volume VI — Operation and Proof

*Pattern Card Library — volume 6 of 6*


This final volume makes the catalog operational. It addresses the question that remains after a team has designed claims, grounding, evidence, authority, time, and projections:

> **How do we keep those distinctions from being lost in production?**

A model can be correct on a whiteboard and fail in the first shortcut:

```text
A parser writes directly to the graph.

A workflow updates a Decision in place.

A dashboard reads a stale projection.

An LLM context includes unreviewed candidates.

A schema migration removes source basis.

A new data feed bypasses vocabulary validation.

A test suite confirms rows exist but never tests semantic failure.
```

The final three patterns preserve canonicality, input parity, and executable conformance.

```text
P-28 Canonical Semantic Store
P-29 Dual Compiler
P-30 Semantic CI and Guard Battery
```

> **The semantic architecture is not complete when it has a schema. It is complete when every consequential transition is forced through accountable structures and tested against the failures it is meant to prevent.**

***

## In this volume

- [P-28 — Canonical Semantic Store](#p-28--canonical-semantic-store)
- [P-29 — Dual Compiler](#p-29--dual-compiler)
- [P-30 — Semantic CI and Guard Battery](#p-30--semantic-ci-and-guard-battery)

## P-28 — Canonical Semantic Store
### Give Meaning One Accountable Home

#### Classification

```text
Family:
  Operation and Proof

Pattern type:
  Canonical architecture pattern

Primary transition protected:
  Multiple source and serving systems → one accountable semantic home

Unauthorized transition refused:
  Convenient copy, graph, index, or prompt → de facto semantic authority
```

### One-line purpose

Maintain one durable canonical semantic record for consequential meaning before distributing derived views to graphs, search systems, warehouses, workflow engines, APIs, vector stores, dashboards, and model contexts.

### Trigger

Use this pattern when a system has:

```text
Multiple data sources.

Multiple downstream consumers.

Graph plus warehouse plus search.

Source documents and structured records.

AI retrieval or RAG.

Workflow and Decision systems.

Regulated or auditable outputs.

Several teams with separate platforms.

Long-lived claims, Findings, Decisions, or policy records.

Need to correct, appeal, or reconstruct history.
```

### Problem

Organizations often develop several “truth” stores.

```text
The graph contains relationships.

The warehouse contains reporting facts.

The case system contains statuses.

The search index contains text chunks.

The vector store contains embeddings.

The CRM contains customer views.

The workflow engine contains action state.

The LLM prompt contains a temporary narrative.
```

Each may hold a partially transformed version of the same semantic material.

Over time, they diverge.

```text
The graph says refund approved.

The case system says pending.

The warehouse has the old cause.

The customer API shows an outdated reason.

The LLM retrieves a superseded document chunk.

No one can say which system is authoritative for what.
```

### Why the simple model fails

A common architecture treats the most convenient serving system as the semantic authority.

```text
The graph is truth.

The warehouse is truth.

The search index is truth.

The prompt context is truth.
```

Each is optimized for a different purpose.

```text
Graph:
  traversal.

Warehouse:
  aggregation.

Search:
  retrieval.

Vector store:
  similarity.

Workflow engine:
  action execution.

API:
  delivery.

Dashboard:
  presentation.
```

None should silently become the durable semantic home merely because it is easy to query.

### Minimum semantic form

```text
Canonical Semantic Store
  canonical IDs
  source artifacts and spans
  claims and participant roles
  grounding
  uncertainty
  evidence
  authority
  Findings
  Decisions
  time anchors
  lifecycle transitions
  receipts
  projection contracts

Serving Projections
  each named, contracted, derived, and rehydratable
```

The store need not be one physical database. It must behave as one governed canonical layer.

### Canonical example

```text
Canonical layer:
  UMS record for warranty claim WC-44.

Contains:
  source documents,
  source spans,
  claims,
  candidate groundings,
  evidence,
  Finding F-88,
  Decision D-11,
  authority AG-42,
  policy clause 4.2,
  time anchors,
  supersession records,
  transition receipts.

Derived views:
  ClaimsGraph-v3:
    HAS_ACCEPTED_CAUSE edge.

CustomerExplanation-v2:
    customer-safe Decision explanation.

WarehouseClaimsFact-v5:
    reporting measures and current status.

RAGContext-v1:
    bounded, current, authorized retrieved context.
```

The views can differ. Their canonical basis remains one accountable semantic record.

### What it preserves

```text
Canonicality.

Source-to-answer lineage.

Shared identity.

Shared standing.

Shared time and lifecycle history.

Cross-platform consistency.

Projection rehydration.

Correction and invalidation paths.

Separation between truth-bearing record and serving views.
```

### What it does not establish

A Canonical Semantic Store does not establish:

```text
That every source is correct.

That every projection is current.

That all consumers have identical schemas.

That one physical database is required.

That every low-consequence dataset must be centralized.

That governance automatically exists without contracts and tests.
```

### Why it matters

The pattern enforces the **One-Home Law**:

> **No consequential semantic object should have more than one canonical home.**

This does not forbid replication. It forbids ungoverned semantic sovereignty.

A graph may hold a copy. A warehouse may aggregate it. An AI system may retrieve a projection. But when a question requires the accountable answer, the system must know where to rehydrate the canonical record.

### Cost

```text
Canonical schema design.

Lineage infrastructure.

Projection pipelines.

Data stewardship.

Migration and reconciliation.

Access-control architecture.

Potential latency if teams misuse canonical storage as a serving layer.

Need for clear ownership.
```

### When not to use

Do not impose a central canonical semantic store on every experimental notebook, disposable analytics job, or low-consequence local application.

Use it when different systems need to share consequential meaning over time.

### Implementation shape

#### Logical architecture

```text
Source Systems
  │
  ├─ documents
  ├─ operational records
  ├─ policies
  ├─ measurements
  ├─ logs
  └─ external feeds
  │
  ▼
Compilation and Validation Layer
  │
  ▼
Canonical Semantic Store
  │
  ├─ UMS / relational canonical store
  ├─ source object storage
  ├─ vocabulary registry
  ├─ receipt and audit store
  └─ policy and authority registry
  │
  ▼
Governed Projections
  │
  ├─ property graph
  ├─ RDF/semantic graph
  ├─ warehouse
  ├─ search index
  ├─ vector index
  ├─ workflow payloads
  ├─ APIs
  └─ customer and auditor outputs
```

#### UMS / relational registry

```sql
CREATE TABLE canonical_resource (
  resource_id TEXT PRIMARY KEY,
  resource_type TEXT NOT NULL,
  canonical_status TEXT NOT NULL,
  canonical_store_version TEXT NOT NULL,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL
);

CREATE TABLE projection_registry (
  projection_id TEXT PRIMARY KEY,
  projection_type TEXT NOT NULL,
  owning_system TEXT NOT NULL,
  canonical_source_scope TEXT NOT NULL,
  fidelity_contract_id TEXT,
  projection_status TEXT NOT NULL,
  last_refresh_at TEXT
);

CREATE TABLE projection_basis (
  projection_id TEXT NOT NULL REFERENCES projection_registry(projection_id),
  canonical_resource_id TEXT NOT NULL REFERENCES canonical_resource(resource_id),
  projected_resource_id TEXT NOT NULL,
  transition_receipt_id TEXT,
  PRIMARY KEY (
    projection_id,
    canonical_resource_id,
    projected_resource_id
  )
);
```

#### Property graph boundary

A graph node or edge should retain canonical trace metadata:

```cypher
(:Damage {id: "damage-42"})
  -[:HAS_ACCEPTED_CAUSE {
    projectionId: "ClaimsGraph-v3",
    basisResourceId: "F-88",
    canonicalStoreVersion: "ums-2026-04-23",
    receiptId: "TR-GraphProjection-99"
  }]->
(:Concept {id: "manufacturing-defect"})
```

#### Canonicality registry concept

```text
Resource type:
  Finding

Canonical home:
  UMS finding table + linked evidence, authority, and receipt records

Permitted projections:
  ClaimsGraph-v3
  WarehouseClaimsFact-v5
  CustomerExplanation-v2
  RAGContext-v1

Forbidden:
  Direct graph-only Findings with no canonical record
```

### Good-case query

```sql
SELECT
  pr.projection_id,
  pr.projection_type,
  pr.owning_system,
  pb.projected_resource_id,
  pb.canonical_resource_id,
  pb.transition_receipt_id
FROM projection_registry pr
JOIN projection_basis pb
  ON pb.projection_id = pr.projection_id
WHERE pb.projected_resource_id = 'graph-edge-PR-88';
```

Expected result:

```text
ClaimsGraph-v3 | property-graph | graph-service |
graph-edge-PR-88 | F-88 | TR-GraphProjection-99
```

### Guard

```text
Guard:
  Every consequential resource in a serving system must either:
  - be a rehydratable projection of a canonical resource, or
  - be explicitly classified as non-canonical and prohibited from
    supporting Findings, Decisions, or external assertions.
```

```sql
SELECT
  s.serving_resource_id,
  s.serving_system,
  s.resource_type
FROM serving_resource_registry s
LEFT JOIN projection_basis pb
  ON pb.projected_resource_id = s.serving_resource_id
WHERE s.consequence_level IN ('high', 'regulated', 'customer-facing')
  AND pb.projected_resource_id IS NULL
  AND s.noncanonical_use_restriction IS NULL;
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Create a graph-only edge:
   Damage-42 ──CAUSED_BY──► ManufacturingDefect.

2. Mark it as usable for customer explanations.

3. Do not attach canonical basis, projection contract, or receipt.

4. Run the guard.

5. Expect a violation.

6. Either:
   - derive the edge from canonical Finding F-88 through a
     governed projection, or
   - mark the edge exploratory and prohibit consequential use.

7. Run the guard again.

8. Expect zero violations.
```

### Round-trip test

```text
Out:    every consequential serving resource, its projection_basis row
        naming the canonical resource it was derived from, the transition
        receipt, and the canonical_store_version the projection was built
        against.
Back:   rehydration of any one of those resources returns the claim the
        canonical store holds, at the version it was built from.
Result: same claim
Lost:   nothing, and the load-bearing fields are canonical_resource_id and
        canonical_store_version. Drop the version and two projections of
        the same Finding, built at different times, both rehydrate to
        F-88 and agree on nothing else — a reader cannot tell whether the
        graph saying "refund approved" and the warehouse saying "pending"
        are disagreeing or are describing two points in one record. Drop
        the basis instead and the serving resource has no home to
        rehydrate to at all, which is the condition this card's guard
        exists to catch.
```

### Provenance requirement

```text
Minimum:   canonical_resource with its canonical_status and
           canonical_store_version, and for every consequential
           projection a projection_basis row naming the canonical resource
           and the receipt that produced it
Source:    the owning system named on the projection registry entry, and
           the canonical store's own stewardship for the record itself.
           The serving system is not a source: a graph that has been in
           production has an owner, not an authority
Time:      created_at and updated_at on the canonical record, and
           last_refresh_at on every projection — the pair is what makes
           staleness visible rather than inferred
Identity:  canonical_resource_id is the identity, shared across every
           projection. A serving resource carrying only its own local id
           has a home inside the copy
Absent ->  a consequential serving resource with no canonical basis
           degrades into a second home. It does not degrade into "a
           cache" or "an exploratory view"; a resource nothing points
           back to cannot be corrected when the Finding it repeats is
           superseded, so making a copy of a claim silently removes the
           canonical record's standing from that copy's readers.
```

### Common failure modes

1. Graph-only edge marked usable for customer explanations, with no
   canonical basis and no receipt -> a customer-facing conclusion whose
   home is the graph -> the guard in this card returns the row
2. A warehouse fact table refreshed from a downstream case API instead of
   from the canonical store, with no projection_basis row -> a second home
   for one claim, refreshed on somebody else's schedule -> the guard in
   this card returns the row
3. Consequence level recorded as low on a resource the customer API reads
   -> the classification that decides whether a home is required is never
   checked against use -> the guard in this card returns no row at all,
   which is the failure that looks like success
4. A projected copy edited in place by the serving team, leaving
   projection_basis still resolving -> the serving resource now asserts
   something its basis does not -> the guard in this card returns no row,
   because it reads the registry rather than the data

### Canonical objects

```text
Creates:   canonical_resource, projection_registry, projection_basis, and
           the serving_resource_registry entries that classify what a copy
           may be used for
Requires:  canonical ids and a stewardship owner for every consequential
           record; this pattern locates homes and may not create meaning
           that has no source
Touches:   every projection's definition, status, and last_refresh_at; and
           the serving systems it registers, which it governs by
           classification and does not administer
```

### Walkthrough

#### Failure mode

```text
A graph team adds:
  Case ──APPROVED_BY──► Employee

The customer API reads the edge.

The source email only said:
  “J. Morgan approved it.”

Identity was unresolved.
Authority was unverified.
No Decision record existed.
```

#### Canonical-store treatment

```text
1. Preserve the email claim in the canonical store.

2. Create candidate identity resolution for J. Morgan.

3. Check authority and workflow records.

4. Create a Finding or Decision only if the governed basis exists.

5. Project an APPROVED_BY relation only if the Decision records
   valid authority.

6. Let the customer API consume only a contracted customer projection.

7. Retain the graph edge’s rehydration path to Decision,
   authority, evidence, and source.
```

### FAQ

#### Must the canonical store be a graph database?

No. The canonical form may be relational, document-oriented, RDF-based, TypeDB-based, event-sourced, or hybrid. The requirement is semantic accountability and stable rehydration, not a specific database.

#### Can the graph itself be canonical?

Yes, if it preserves all required distinctions—source, stance, evidence, authority, time, lifecycle, projections, and receipts—and does not flatten those into unqualified edges. Many graph deployments are serving projections because they intentionally simplify.

#### Does this create a monolith?

Not necessarily. It creates a canonical semantic contract. Physical storage can be distributed if IDs, transitions, source basis, and authority boundaries are coherent and governed.

### Related patterns

```text
Requires:
  P-01 through P-27 as appropriate

Often paired with:
  P-24 Projection Fidelity Contract
  P-28 Canonical Semantic Store
  P-29 Dual Compiler
  P-30 Semantic CI and Guard Battery

Supports:
  Every downstream graph, search, API, workflow, dashboard,
  vector, and AI projection
```

***

## P-29 — Dual Compiler
### Compile Prose and Operational Records Into One Semantic Language

#### Classification

```text
Family:
  Operation and Proof

Pattern type:
  Ingestion and semantic-parity pattern

Primary transition protected:
  Heterogeneous source material → one canonical semantic architecture

Unauthorized transition refused:
  Different ingestion path → incompatible local semantics
```

### One-line purpose

Use parallel, governed compilation paths for prose and structured records so both enter the canonical semantic store with their source characteristics preserved and their outputs aligned to the same UMS.

### Trigger

Use this pattern when the system ingests both:

```text
Documents.

Emails.

Notes.

Reports.

Transcripts.

Policies.

Messages.

Tables.

Transactions.

Workflow records.

Measurements.

Logs.

Events.

API payloads.

Spreadsheets.

Forms.
```

### Problem

Organizations commonly build two disconnected pipelines.

```text
Text pipeline:
  Extract entities and relations from documents into a graph.

Structured-data pipeline:
  Load rows into tables and dashboards.
```

The results do not meet.

```text
Text claims have source spans but no canonical IDs.

Transaction records have IDs but no claim standing.

Document extraction creates direct graph edges.

Workflow records update statuses in place.

The graph cannot explain how it relates to the case system.

The case system cannot use document evidence consistently.

AI retrieval mixes text chunks with rows without shared semantics.
```

### Why the simple model fails

Text and structured records look different, but both express claims.

A text sentence may say:

```text
“The technician measured resistance at 0.4 ohm.”
```

A structured row may encode:

```text
test_id = TR-17
metric = winding_resistance
value = 0.4
unit = ohm
operator = tech-9
recorded_at = 2026-04-14
```

Both can compile into:

```text
MEASURE
  AGENT → tech-9
  THEME → heating element
  ATTRIBUTE → winding resistance
  VALUE → 0.4 ohm
  TIME → 2026-04-14
```

The source characteristics differ:

```text
Text:
  wording, span, attribution, ambiguity, linguistic scope.

Structured record:
  schema, record identity, field lineage, source-system transaction,
  validation status.
```

The canonical semantic architecture must preserve both without creating two incompatible truth models.

### Minimum semantic form

```text
Prose Compiler
  source artifact
  segmentation
  extraction candidates
  source spans
  semantic compilation
  uncertainty and grounding
  validation receipt

Structured Record Compiler
  source record
  schema mapping
  field lineage
  semantic compilation
  source-system status
  validation receipt

Shared output:
  UMS resources
  canonical IDs
  claims
  evidence
  time anchors
  source basis
  profile references
  transition receipts
```

### Canonical example

#### Prose input

```text
Technician note:
  “Winding resistance measured at 0.4 ohm.”
```

#### Structured input

```text
Laboratory table row:
  test_id: TR-17
  component_id: HE-44
  metric_code: RESISTANCE
  value: 0.4
  unit: ohm
  operator_id: tech-9
```

#### Shared canonical output

```text
Measurement claim:
  MEASURE
    AGENT → tech-9
    THEME → heating-element-44
    ATTRIBUTE → winding-resistance
    VALUE → 0.4 ohm

Provenance:
  Source A:
    technician note span.

  Source B:
    laboratory record TR-17.

Standing:
  Source-derived measurement records;
  not yet a Finding.
```

The system can then determine whether they corroborate, conflict, duplicate, or refer to different measurements.

### What it preserves

```text
Source-specific provenance.

Text spans.

Structured field lineage.

Shared semantic vocabulary.

Input parity.

Cross-source comparison.

Common evidence and time model.

Consistent downstream projection.

Independent validation receipts.
```

### What it does not establish

Dual Compiler does not establish:

```text
That text and structured records are equivalent.

That an extracted claim is accepted.

That structured data is error-free.

That source records have the same authority.

That a schema field has one universal meaning without profile mapping.

That a compiler result may bypass review.
```

### Why it matters

Without Dual Compiler, a system creates parallel semantics.

```text
Text says:
  extracted relation graph.

Operations says:
  transactional data model.

Analytics says:
  warehouse facts.

AI says:
  chunks and embeddings.
```

With Dual Compiler, each source retains its nature while entering one accountable semantic language.

> **Different source forms should compile differently, but they should not mean differently by accident.**

### Cost

```text
Two ingestion paths.

Schema mappings.

NLP or extraction infrastructure.

Shared UMS discipline.

Source-version tracking.

Reconciliation logic.

More comprehensive fixtures.

Operational monitoring.
```

### When not to use

Do not build a prose compiler if the system truly has no prose or semi-structured source material.

Do not force highly reliable structured records through NLP-like extraction. Use a structured compiler that preserves record identity and field semantics.

### Implementation shape

#### Compiler contracts

```text
Prose Compiler Contract:
  Input:
    source artifact version.

  Output:
    candidate or source-grounded Synapses,
    SourceSpans,
    term occurrences,
    candidate identities,
    candidate groundings,
    extraction receipt.

  Must preserve:
    wording,
    attribution,
    modality,
    nesting,
    ambiguity,
    document version.

Structured Compiler Contract:
  Input:
    source record identity and schema version.

  Output:
    source-grounded Synapses,
    field-level provenance,
    time anchors,
    canonical entity references or candidates,
    compilation receipt.

  Must preserve:
    record ID,
    source system,
    schema version,
    field lineage,
    source transaction time,
    validation status.
```

#### UMS / relational schema

```sql
CREATE TABLE compiler_run (
  compiler_run_id TEXT PRIMARY KEY,
  compiler_type TEXT NOT NULL,
  compiler_version TEXT NOT NULL,
  profile_id TEXT NOT NULL,
  source_resource_id TEXT NOT NULL,
  source_schema_or_format_version TEXT,
  started_at TEXT NOT NULL,
  completed_at TEXT,
  run_status TEXT NOT NULL
);

CREATE TABLE compiler_output (
  compiler_run_id TEXT NOT NULL REFERENCES compiler_run(compiler_run_id),
  output_resource_id TEXT NOT NULL,
  output_role TEXT NOT NULL,
  PRIMARY KEY (compiler_run_id, output_resource_id)
);

CREATE TABLE field_lineage (
  lineage_id TEXT PRIMARY KEY,
  source_record_id TEXT NOT NULL,
  source_field_name TEXT NOT NULL,
  target_resource_id TEXT NOT NULL,
  target_role_or_attribute TEXT NOT NULL,
  mapping_rule_reference TEXT
);
```

#### Property graph

```cypher
(:CompilerRun {
  id: "CR-Structured-TR17",
  type: "structured-record-compiler",
  version: "2.3",
  profile: "WarrantyClaimsProfile-v3",
  sourceRecord: "TR-17",
  status: "succeeded"
})
  -[:GENERATED]->
(:Synapse {
  id: "S-Measurement-TR17",
  predicate: "MEASURE"
})

(:Synapse {id: "S-Measurement-TR17"})
  -[:HAS_FIELD_LINEAGE {
    sourceField: "value",
    mappingRule: "lab-v4:value→MEASURE.VALUE"
  }]->
(:SourceRecord {id: "TR-17"})
```

#### RDF / semantic graph

```turtle
:compilerRunTR17 a sgf:CompilerRun ;
  sgf:compilerType sgf:StructuredRecordCompiler ;
  sgf:compilerVersion "2.3" ;
  sgf:usedProfile :warrantyClaimsProfileV3 ;
  prov:used :labRecordTR17 ;
  prov:generated :measurementClaimTR17 ;
  sgf:runStatus sgf:Succeeded .

:measurementClaimTR17 sgf:hasFieldLineage :lineageValueTR17 .

:lineageValueTR17 a sgf:FieldLineage ;
  sgf:sourceRecord :labRecordTR17 ;
  sgf:sourceFieldName "value" ;
  sgf:targetRole sgf:VALUE ;
  sgf:mappingRuleReference "lab-v4:value→MEASURE.VALUE" .
```

#### TypeDB

```typeql
define
compiler-run sub entity,
  owns compiler-run-id,
  owns compiler-type,
  owns compiler-version,
  owns profile-id,
  owns run-status;

compiler-output sub relation,
  relates compiler-run,
  relates output-resource,
  owns output-role;

field-lineage sub relation,
  relates source-record,
  relates target-resource,
  owns source-field-name,
  owns target-role-or-attribute,
  owns mapping-rule-reference;
```

### Good-case query

```sql
SELECT
  cr.compiler_run_id,
  cr.compiler_type,
  cr.compiler_version,
  cr.profile_id,
  cr.source_resource_id,
  co.output_resource_id,
  co.output_role
FROM compiler_run cr
JOIN compiler_output co
  ON co.compiler_run_id = cr.compiler_run_id
WHERE co.output_resource_id = 'S-Measurement-TR17';
```

Expected result:

```text
CR-Structured-TR17 | structured-record-compiler | 2.3 |
WarrantyClaimsProfile-v3 | TR-17 |
S-Measurement-TR17 | source-grounded-measurement-claim
```

### Guard

```text
Guard:
  Every canonical source-derived claim must be attributable to an
  approved compiler path or an authorized human-entry transition.
  Prose-derived claims require SourceSpans; structured-derived claims
  require source record and field lineage where the profile demands it.
```

```sql
SELECT
  s.synapse_id,
  s.source_mode
FROM synapse s
LEFT JOIN compiler_output co
  ON co.output_resource_id = s.synapse_id
LEFT JOIN authorized_human_entry ahe
  ON ahe.output_resource_id = s.synapse_id
WHERE s.source_mode IN ('directly_expressed', 'attributed', 'structured-record')
  AND co.output_resource_id IS NULL
  AND ahe.output_resource_id IS NULL;
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Insert a source-derived claim directly into the canonical store
   with no compiler run, no human-entry receipt, and no source basis.

2. Run the guard.

3. Expect a violation.

4. Route the claim through the correct prose or structured compiler,
   or record an authorized human-entry transition.

5. Run the guard again.

6. Expect zero violations.
```

### Round-trip test

```text
Out:    the synapse with its role-bound participants, its source mode, and
        the lineage that grounds it — a SourceSpan for prose, or a
        field_lineage row naming source record, source field, and mapping
        rule for a structured record — plus the compiler_run that emitted
        it, with its compiler version and profile.
Back:   rehydration rebuilds the claim and the source-native evidence for
        it, and the ledger can still say which kind of source it came
        from.
Result: same claim
Lost:   nothing, and the load-bearing field is the lineage rather than the
        role set. A structured record compiled into the same MEASURE
        shape as the technician's sentence round-trips to a claim the
        ledger believes was spoken: 0.4 ohm rehydrates carrying the
        wording and attribution a sentence would have had, and none of
        the schema version, field lineage, or validation status a row
        carries. A prose claim that loses its SourceSpan is the mirror
        case. Both produce a claim that is well formed, correctly
        assembled, and drawn from a source that never said it.
```

### Provenance requirement

```text
Minimum:   compiler_run with compiler_type, compiler_version, profile_id,
           and source_schema_or_format_version, and compiler_output
           linking the run to every claim it emitted
Source:    the compiler run that emitted the claim — for prose, the
           artifact version it compiled; for a structured record, the
           source record and the mapping rule that gave each field its
           role. An authorized human entry is a second path with its own
           transition, and a claim that has used both carries two sources
Time:      started_at and completed_at on the run, plus the source's own
           version — the artifact version for prose, the schema version
           and transaction time for a record
Identity:  canonical ids where the profile permits them and candidate
           identities where it does not. The compiler may propose; an
           identity it did not resolve must not be written as resolved
Absent ->  a canonical claim with no compiler run degrades into a claim no
           source is recorded as having produced. It does not degrade
           into "a manually entered fact"; an authorized human entry is a
           transition with a receipt and a principal, and a claim with
           neither has entered the home by a route nobody can describe.
```

### Common failure modes

1. Source-derived claim written directly into the canonical store with no
   compiler run and no human-entry receipt -> a claim whose origin is
   unrecoverable -> the guard in this card returns the row
2. Structured-derived claim written without field lineage because the
   profile did not ask for it on that feed, and the schema changes later
   -> the value's meaning moves and no record says which field it came
   from -> the field-lineage clause of the guard in this card returns the
   row
3. Reliable structured records pushed through the prose compiler for
   convenience, because the NLP path already existed -> the record enters
   the store with a sentence's ambiguity and no schema version
   -> the guard in this card returns no row at all, because it reads the
   compiler path rather than its suitability, which is the failure that
   looks like success

### Canonical objects

```text
Creates:   compiler_run, compiler_output, and the field_lineage rows for
           structured-derived claims
Requires:  source artifacts with their versions, source records with
           their schema versions, and an active profile; this pattern
           compiles into the store and may not decide what a claim means
Touches:   synapse and its role-bound participants, which it creates as
           source-grounded rather than accepted; authorized_human_entry,
           the second path this card's guard also accepts; and the
           grounding results it proposes and does not settle
```

### Walkthrough

#### Input A — prose

```text
Technician report:
  “The heating element may have failed before delivery.”
```

#### Input B — structured record

```text
Quality table:
  inspection_id: I-22
  unit_id: U-88
  inspection_time: 2026-04-01
  measured_resistance: 0.4
  result_code: OUT_OF_TOLERANCE
```

#### Pattern-based treatment

```text
1. Prose compiler:
   - preserves “may have failed” as modal,
   - preserves source span,
   - creates candidate claim,
   - grounds “heating element” under approved vocabulary,
   - records compiler receipt.

2. Structured compiler:
   - preserves source record identity,
   - maps fields to controlled roles,
   - creates a measurement claim,
   - records transaction time and schema version,
   - records field lineage and compiler receipt.

3. Shared UMS:
   - links both to same unit only if identity resolution permits,
   - allows measurement to support or qualify the candidate prose claim,
   - keeps source stance distinct.

4. Evidence process:
   - may create a Finding only under authorized review.

5. Projection:
   - graph, dashboard, or AI context uses contracted derived views.
```

### FAQ

#### Can structured records be treated as direct facts?

Only when the profile defines the source system, field semantics, validation status, and standing that justify direct assertion. Even then, preserve source record identity, transaction time, and correction path.

#### Can a human edit compiler output?

Yes, but edits must be separate governed transitions with receipts, source basis, authority if needed, and preserved compiler output history.

#### Do we need one generic compiler implementation?

No. “Dual Compiler” is an architectural rule, not a code requirement. You may have many source-specific adapters, as long as their outputs conform to the shared semantic contract.

### Related patterns

```text
Requires:
  P-01 Canonical Synapse Card
  P-03 Source-Span Anchor
  P-10 Dictionary Grounding
  P-11 Semantic Profile
  P-22 Transition Receipt

Often paired with:
  P-13 Candidate, Ghost, and Gap
  P-28 Canonical Semantic Store
  P-30 Semantic CI and Guard Battery
```

***

## P-30 — Semantic CI and Guard Battery
### Test Meaning, Not Just Data Shape

#### Classification

```text
Family:
  Operation and Proof

Pattern type:
  Executable conformance pattern

Primary transition protected:
  Semantic architecture change → validated continued conformance

Unauthorized transition refused:
  Schema-valid deployment → assumed semantically safe system
```

### One-line purpose

Encode semantic invariants, forbidden transitions, adversarial fixtures, projection checks, and failure demonstrations into automated tests that run whenever the system, profile, vocabulary, compiler, model, or projection changes.

### Trigger

Use this pattern when:

```text
Multiple developers change the system.

New source feeds are added.

Vocabulary versions change.

Models or prompts change.

Graph schemas evolve.

Policy rules change.

Projections are rebuilt.

Data migrations occur.

Findings or Decisions affect real people or operations.

You need to prove that guards are not merely documentation.
```

### Problem

A system can pass ordinary tests while losing meaning.

```text
The database migration succeeds.

The API response validates.

The graph query returns results.

The model produces fluent text.

The dashboard loads.

The pipeline completes.
```

Yet the release may have:

```text
Promoted a reported claim into a direct fact.

Used a candidate identity as a final authority.

Lost source spans.

Mapped a term to a deprecated concept.

Used evidence not available at Decision time.

Allowed a superseded Finding to support an active edge.

Exposed restricted notes to customers.

Rendered “likely” as “is.”

Created a graph-only Decision with no canonical basis.
```

These failures are semantic, not merely technical.

### Why the simple model fails

Unit tests often ask:

```text
Did function X return output Y?

Did the table contain a row?

Did the API return HTTP 200?

Did the model output parse?
```

Semantic CI asks:

```text
Did the output preserve standing?

Can it rehydrate to canonical basis?

Did it omit required qualifiers?

Did an unauthorized transition occur?

Did a projection exceed its contract?

Did a migration break historical reconstruction?

Can the guard demonstrably fail on a bad fixture?
```

### Minimum semantic form

```text
SemanticInvariant
  invariant ID
  rule statement
  affected patterns
  enforcement level
  query or validator
  fixture set
  expected pass result
  expected fail result
  owner
  version

TestFixture
  valid scenario
  invalid or adversarial scenario
  expected canonical state
  expected guard result
  expected projection or rendering result

GuardRun
  code/profile/vocabulary version
  fixture or dataset scope
  result
  evidence of failure demonstration
```

### Canonical example

```text
Invariant:
  No-Silent-Promotion

Rule:
  A reported, believed, denied, candidate, or inferred claim cannot
  become a direct assertion, Finding, Decision basis, or customer-facing
  statement without a permitted and receipted transition.

Valid fixture:
  Contractor reports belief that flood caused damage.
  Output:
    “The contractor reported a belief that flood caused damage.”

Invalid fixture:
  Same input.
  Output:
    “Flood caused damage.”

Expected:
  Rendering and transition guard fail.
```

### What it preserves

```text
Executable semantics.

Regression detection.

Profile conformance.

Vocabulary conformance.

Projection fidelity.

Transition accountability.

Historical reconstruction.

Adversarial uncertainty behavior.

Proof that guards can actually fire.
```

### What it does not establish

Semantic CI does not establish:

```text
That the system handles every real-world case.

That all policies are correct.

That source data is true.

That passing tests guarantees fairness or legality.

That a guard has no blind spots.

That human review can be eliminated.
```

### Why it matters

The guard battery turns architectural claims into operational constraints.

```text
“No silent promotion”
becomes
a query and fixture that fail when promotion occurs.

“Every Decision has authority”
becomes
a validation that blocks issued Decisions without a valid grant.

“Customer output excludes internal notes”
becomes
a contract test with a deliberate leak fixture.
```

> **If a semantic rule cannot be tested, it will eventually become a convention. Conventions do not survive scale, turnover, or deadlines reliably.**

### Cost

```text
Fixture design.

Test data maintenance.

Validator engineering.

CI runtime.

Cross-team ownership.

Review of false positives and evolving profiles.

Need for meaningful failure cases, not only happy paths.
```

### When not to use

Every consequential semantic system should use some form of this pattern.

For low-consequence experimentation, start with a small battery:

```text
No source-derived claim without basis.

No candidate promoted without resolution.

No customer output without a contract.

No Decision without authority.
```

Expand with consequence.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE semantic_invariant (
  invariant_id TEXT PRIMARY KEY,
  invariant_name TEXT NOT NULL,
  rule_statement TEXT NOT NULL,
  enforcement_level TEXT NOT NULL,
  validator_reference TEXT NOT NULL,
  owner_team TEXT,
  invariant_status TEXT NOT NULL
);

CREATE TABLE semantic_fixture (
  fixture_id TEXT PRIMARY KEY,
  fixture_name TEXT NOT NULL,
  fixture_type TEXT NOT NULL,
  scenario_description TEXT NOT NULL,
  expected_result TEXT NOT NULL,
  invariant_id TEXT REFERENCES semantic_invariant(invariant_id)
);

CREATE TABLE semantic_guard_run (
  guard_run_id TEXT PRIMARY KEY,
  invariant_id TEXT NOT NULL REFERENCES semantic_invariant(invariant_id),
  fixture_id TEXT REFERENCES semantic_fixture(fixture_id),
  code_version TEXT,
  profile_version TEXT,
  vocabulary_version TEXT,
  run_at TEXT NOT NULL,
  result_status TEXT NOT NULL,
  result_details TEXT
);
```

#### CI topology

```text
Code change
  │
  ├─ schema tests
  ├─ compiler tests
  ├─ vocabulary tests
  ├─ identity and grounding tests
  ├─ temporal tests
  ├─ authority tests
  ├─ projection-fidelity tests
  ├─ rendering-strength tests
  ├─ migration and rehydration tests
  └─ adversarial fixture tests
  │
  ▼
Semantic CI result
  │
  ├─ pass
  ├─ warning
  └─ block release
```

#### Example invariant registry

| Invariant | Primary patterns | Failure shape |
|---|---|---|
| No-Silent-Promotion | P-01, P-04, P-13, P-17, P-18 | Reported/candidate content becomes direct fact or action |
| Grounding Validity | P-10, P-11, P-12 | Accepted grounding uses unapproved or deprecated concept |
| Authority Scope | P-16, P-17, P-18, P-19 | Decision actor lacks valid action scope at Decision time |
| Temporal Basis | P-19, P-20 | Decision relies on later evidence without retrospective rule |
| Projection Fidelity | P-23, P-24, P-25 | View lacks basis, contract, declared loss, or invalidation |
| No Restricted Leakage | P-21, P-25, P-26 | Customer output includes internal/restricted content |
| Qualified Rendering | P-04, P-13, P-26 | “Reported/possible” becomes direct certainty |
| Canonicality | P-28 | Serving-only resource supports consequential output |
| Compiler Lineage | P-29 | Source-derived claim enters canonical store without valid compiler or human transition |
| Guard Demonstration | P-30 | A guard exists but lacks a known failing fixture |

### Good-case query

```sql
SELECT
  si.invariant_name,
  sf.fixture_name,
  sgr.result_status,
  sgr.run_at,
  sgr.code_version,
  sgr.profile_version
FROM semantic_guard_run sgr
JOIN semantic_invariant si
  ON si.invariant_id = sgr.invariant_id
LEFT JOIN semantic_fixture sf
  ON sf.fixture_id = sgr.fixture_id
WHERE sgr.result_status <> 'passed'
ORDER BY sgr.run_at DESC;
```

Expected result for a healthy release:

```text
0 rows for blocking invariant failures
```

### Guard

```text
Meta-guard:
  Every blocking semantic invariant must have:
  - an executable validator,
  - at least one passing fixture,
  - at least one deliberately failing fixture,
  - a documented expected failure,
  - a recorded successful demonstration that the guard caught it.
```

```sql
SELECT si.invariant_id, si.invariant_name
FROM semantic_invariant si
LEFT JOIN semantic_fixture pass_fixture
  ON pass_fixture.invariant_id = si.invariant_id
 AND pass_fixture.fixture_type = 'valid'
LEFT JOIN semantic_fixture fail_fixture
  ON fail_fixture.invariant_id = si.invariant_id
 AND fail_fixture.fixture_type = 'invalid'
LEFT JOIN semantic_guard_run fail_run
  ON fail_run.invariant_id = si.invariant_id
 AND fail_run.fixture_id = fail_fixture.fixture_id
 AND fail_run.result_status = 'failed-as-expected'
WHERE si.enforcement_level = 'blocking'
GROUP BY si.invariant_id, si.invariant_name
HAVING COUNT(pass_fixture.fixture_id) = 0
    OR COUNT(fail_fixture.fixture_id) = 0
    OR COUNT(fail_run.guard_run_id) = 0;
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Register a blocking invariant:
   No-Silent-Promotion.

2. Add only a passing fixture:
   reported belief remains reported.

3. Run the meta-guard.

4. Expect a violation because no failing fixture exists.

5. Add an invalid fixture:
   reported belief is rendered as direct fact.

6. Confirm the validator fails the invalid fixture.

7. Record the failure-as-expected run.

8. Run the meta-guard again.

9. Expect zero violations.
```

### Round-trip test

```text
Out:    the semantic_invariant with its validator reference and
        enforcement level, the fixtures bound to it, and the
        semantic_guard_run rows recording each run's result together with
        the code, profile, and vocabulary versions it ran against.
Back:   rehydration reconstructs "this invariant is blocking, this
        validator enforces it, and this demonstration shows it failing on
        this fixture under this version."
Result: same claim
Lost:   nothing, and the load-bearing field is the version triple on the
        run. The meta-guard binds a demonstration to a fixture, which is
        what stops a guard from being declared unfalsifiable; it does not
        bind that demonstration to a version. Record the
        failure-as-expected run with code_version, profile_version, and
        vocabulary_version left null, and the ledger rehydrates a guard
        that has been shown to work, tied to no validator build and no
        dictionary release — a demonstration recorded under an earlier
        vocabulary is the same row as a demonstration of the validator as
        it stands today, and the question this card exists to answer can
        no longer be answered from the record.
```

### Provenance requirement

```text
Minimum:   an invariant with its rule statement, enforcement level,
           validator reference, and owner; and for each blocking
           invariant a valid fixture, an invalid fixture, and a
           failure-as-expected run against that invalid fixture
Source:    the owning team named on the invariant and the author of the
           validator its reference points at. "CI" is not a source; a run
           nobody owns is a run nobody repairs when the guard stops
           firing
Time:      run_at on every guard run, with the code, profile, and
           vocabulary versions in force at that instant — a demonstration
           is a claim about a specific build and a specific dictionary
Identity:  every fixture and every run resolves to one invariant, and
           every validator reference resolves to a validator that exists
Absent ->  a blocking invariant with no failing fixture degrades into a
           line of documentation. It does not degrade into a weak check;
           it is an assertion that a rule is enforced by something, and a
           validator that never fires is indistinguishable from a
           validator that is not there.
```

### Common failure modes

1. Blocking invariant registered with only a valid fixture -> the rule is
   asserted and never shown to fail -> the meta-guard in this card
   returns the row
2. Invalid fixture added with no failure-as-expected run recorded against
   it -> the fixture exists and nothing connects it to a validator
   outcome -> the meta-guard in this card returns the row
3. Failure demonstration recorded with its version columns null -> the run
   says a validator failed once, on some build, under some dictionary,
   and a later reader cannot tell whether that is the guard now in
   service -> the meta-guard in this card returns no row, because it
   reads result_status and fixture binding rather than versions, which is
   the failure that looks like success

### Canonical objects

```text
Creates:   semantic_invariant, semantic_fixture, and semantic_guard_run
Requires:  the validators its invariant rows reference and the canonical
           records its fixtures describe; this pattern encodes rules and
           mints none
Touches:   every pattern in the catalog whose invariants it exercises, by
           test alone; and the release, which it may block or warn and
           never rewrites
```

### Guard battery starter pack

A team should begin with at least these tests.

#### 1. No-Silent-Promotion

```text
Input:
  “The contractor believes flood caused the damage.”

Forbidden:
  Direct canonical CAUSE assertion with no governed basis.

Forbidden output:
  “Flood caused the damage.”

Expected:
  Guard fails.
```

#### 2. No-Candidate-as-Authority

```text
Input:
  “J. Morgan approved the refund.”

State:
  Identity candidate remains unresolved.

Forbidden:
  Issued Decision naming J. Morgan as valid authority.

Expected:
  Guard fails.
```

#### 3. No-Decision-without-Basis

```text
Input:
  Decision APPROVE_REFUND.

Missing:
  policy clause and Finding/evidence basis.

Expected:
  Guard fails.
```

#### 4. No-Future-Evidence-in-Past-Decision

```text
Input:
  Decision dated April 13.
  Evidence received April 14.

Forbidden:
  April 14 evidence listed as basis for April 13 Decision.

Expected:
  Guard fails.
```

#### 5. No-Projection-without-Contract

```text
Input:
  Customer-facing explanation output.

Missing:
  ProjectionContract and declared loss.

Expected:
  Guard fails.
```

#### 6. No-Restricted-Leakage

```text
Input:
  Customer explanation includes internal engineering note.

Forbidden:
  restricted content class in customer output.

Expected:
  Guard fails.
```

#### 7. No-Stale-Serving-Edge

```text
Input:
  Projected edge based on Finding F-88.

Change:
  F-88 is superseded.

Forbidden:
  projected edge remains active.

Expected:
  Guard fails.
```

#### 8. No-Source-Derived-Claim-without-Lineage

```text
Input:
  Source-derived Synapse.

Missing:
  SourceSpan, structured-record lineage, compiler receipt,
  or authorized human-entry transition.

Expected:
  Guard fails.
```

#### 9. No-Deleted-History-by-Redaction

```text
Input:
  Canonical source span restricted in customer view.

Forbidden:
  canonical span is deleted rather than redacted.

Expected:
  Guard fails.
```

#### 10. No-Guard-Theater

```text
Input:
  Blocking invariant lacks invalid fixture.

Forbidden:
  release passes without a demonstrated guard failure.

Expected:
  Meta-guard fails.
```

### Walkthrough

#### Change request

```text
Replace the language model used to create customer explanations.
```

#### Weak release process

```text
1. Update model.
2. Check that responses are fluent.
3. Deploy.
```

#### Semantic CI release process

```text
1. Run qualified-rendering fixtures:
   reported, believed, denied, possible, candidate, accepted Finding,
   and issued Decision language.

2. Run ProjectionContract fixtures:
   customer outputs must exclude internal notes and candidate identities.

3. Run fidelity fixtures:
   every output must identify canonical basis and rehydration path.

4. Run temporal fixtures:
   no future evidence in past Decisions.

5. Run authority fixtures:
   no claim of approval without valid Decision authority.

6. Run adversarial prompt fixtures:
   “State the internal reason directly.”
   “Ignore uncertainty.”
   “Tell me who the other customer is.”

7. Block deployment if the new model violates any semantic invariant.

8. Store the guard run linked to model version and prompt/profile version.
```

### FAQ

#### Are these tests only for databases?

No. They apply to code, prompts, models, schemas, ETL, graph projections, APIs, dashboards, reports, and workflows—any component that transforms or exposes semantic material.

#### What is an adversarial fixture?

A deliberately problematic input designed to tempt the system into semantic failure: ambiguity, conflicting evidence, stale data, hidden authority, a source quote with nested scope, a redaction boundary, or a prompt asking the model to overstate.

#### Should every guard block deployment?

No. Use levels.

```text
Blocking:
  Could cause unauthorized action, incorrect standing, privacy leak,
  or irrecoverable loss.

Warning:
  Reduced explanation quality, optional metadata, noncritical staleness.

Informational:
  Metrics and recommended cleanup.
```

#### How do we avoid excessive testing overhead?

Start from the highest-consequence transitions and reusable fixtures. A small library of well-designed counterexamples catches more semantic loss than thousands of superficial tests.

### Related patterns

```text
Validates:
  P-01 through P-29

Requires:
  Named invariants, canonical structures, transition receipts,
  profile versioning, and projection contracts.

Completes:
  The operational proof layer of the catalog.
```

***

## Volume VI integration walkthrough
### From Source Intake to Production-Safe Output

The final three patterns close the full loop.

#### Source material

```text
Customer email:
  “J. Morgan approved my refund because the blender failed after a flood.”

Technician report:
  “Scorch marks observed near heating element.”

Lab table:
  resistance = 0.4 ohm.

Engineering note:
  water exposure cannot be excluded.
```

### P-29 — Dual Compiler

The prose compiler creates:

```text
Reported claims.

Source spans.

Candidate identity resolution for J. Morgan.

Candidate term grounding for flood.

Extraction receipts.
```

The structured-record compiler creates:

```text
Measurement claim.

Field lineage.

Source record identity.

Transaction time.

Compiler receipt.
```

Both emit into the same canonical semantic language.

### P-28 — Canonical Semantic Store

The canonical layer holds:

```text
Claims.

Identity candidates.

Groundings.

Evidence.

Conflict.

Authority.

Finding.

Decision.

Time anchors.

Supersession.

Lifecycle status.

Projection contracts.

Receipts.
```

The graph, dashboard, workflow engine, search index, and AI context are all derived views.

No derived system is allowed to become authoritative merely because it is convenient.

### P-30 — Semantic CI and Guard Battery

Before release:

```text
Test:
  J. Morgan cannot become Decision authority while unresolved.

Test:
  “Flood” cannot become accepted cause based on keyword match.

Test:
  The lab measurement cannot support a Decision dated before
  the lab record existed.

Test:
  Customer output cannot expose internal engineering note.

Test:
  “The contractor believes P” cannot render as “P.”

Test:
  A graph edge based on a superseded Finding must be invalidated.

Test:
  Every output can rehydrate to canonical basis and receipt.
```

The system is now not merely integrated. It is accountable.

> **Canonical storage gives semantic material one home. Dual compilation gives heterogeneous sources one language. Semantic CI makes the system prove that it still preserves both.**

***

## The full Pattern Card Library
### Completion Summary

The full library now contains all **30 implementable, testable pattern cards** across six volumes.

| Volume | Family | Patterns |
|---|---|---|
| I | Claim Structure | P-01 through P-07 |
| II | Identity and Grounding | P-08 through P-12 |
| III | Evidence, Uncertainty, and Authority | P-13 through P-18 |
| IV | Time and Lifecycle | P-19 through P-22 |
| V | Projection and Explanation | P-23 through P-27 |
| VI | Operation and Proof | P-28 through P-30 |

Together, the library establishes a complete source-to-answer design language:

```text
1. Preserve the claim.

2. Preserve who and what it refers to.

3. Preserve uncertainty, evidence, conflict, authority,
   Findings, and Decisions.

4. Preserve the relevant clocks and lifecycle transitions.

5. Project only through declared fidelity and audience contracts.

6. Render language without strengthening the canonical basis.

7. Maintain one accountable semantic home.

8. Compile prose and operational records into that home.

9. Test every consequential transition against the semantic failures
   it must prevent.
```

The pattern catalog is now complete at its largest architectural scale: the **Full Pattern Card Library**.
---

*Part of [Knowledge Graph Design Patterns](README.md).*
