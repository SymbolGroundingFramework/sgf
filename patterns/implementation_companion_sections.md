# Implementation Companion Sections
### Complete Set

```text
Companion I:
  Reference Architecture and Starter Schema

Companion II:
  Platform Mapping Guide

Companion III:
  Semantic CI Fixture Pack and Guard Reference

Companion IV:
  Governance Operating Model

Companion V:
  Adoption Roadmap and Maturity Model

Companion VI:
  Glossary, Anti-Pattern Index, and Pattern Selection Index
```

The catalog tells a team **what distinctions matter**. These companion sections tell a team **how to build, govern, test, and adopt them**.

***

## Companion I — Reference Architecture
### Canonical Layer and Starter Schema

### Purpose

This section provides a practical baseline for implementing the catalog without binding it to a single database vendor or graph platform.

> **The canonical semantic layer is a logical contract, not a database product.**

A small deployment can run entirely in SQLite. A larger deployment can use PostgreSQL, object storage, a graph projection, search, workflow infrastructure, and a vector index. The canonical model remains the same.

### Architecture

```text
                 ┌────────────────────────────┐
                 │        Source systems      │
                 │                            │
                 │ Documents · emails · notes │
                 │ Tables · APIs · workflows  │
                 │ Logs · policies · records  │
                 └─────────────┬──────────────┘
                               │
                               ▼
                 ┌────────────────────────────┐
                 │    Compilation boundary    │
                 │                            │
                 │ Prose compiler             │
                 │ Structured-record compiler │
                 │ Identity / grounding       │
                 │ Profile validation         │
                 └─────────────┬──────────────┘
                               │
                               ▼
     ┌─────────────────────────────────────────────────┐
     │          Canonical Semantic Store                │
     │                                                 │
     │ Sources · spans · claims · roles                │
     │ identities · aliases · groundings               │
     │ evidence · conflict · authority                 │
     │ Findings · Decisions · time · lifecycle         │
     │ contracts · receipts · invariants               │
     └─────────────┬───────────────────┬──────────────┘
                   │                   │
                   ▼                   ▼
      ┌────────────────────┐  ┌───────────────────────┐
      │  Governed serving  │  │    Governance plane    │
      │    projections     │  │                       │
      │                    │  │ Profiles              │
      │ Graph              │  │ Vocabularies          │
      │ Warehouse          │  │ Authorities           │
      │ Search             │  │ Contracts             │
      │ Vector/RAG         │  │ Guard battery         │
      │ APIs               │  │ Release records       │
      │ Workflow payloads  │  │                       │
      └────────────────────┘  └───────────────────────┘
```

### Logical modules

| Module | Owns | Does not own |
|---|---|---|
| Source registry | Source artifacts, hashes, versions, records | Institutional conclusions |
| Claim registry | Synapses, role bindings, nested content, typed links | Unqualified truth |
| Reference registry | Canonical IDs, aliases, terms, grounding | Automatic identity certainty |
| Evidence registry | Evidence, support, conflict, derivations | Decision authority |
| Governance registry | Profiles, policy, authority, constraints | Raw source content |
| Standing registry | Findings and Decisions | Serving-layer graph edges |
| Lifecycle registry | Time anchors, corrections, retractions, redactions | Projection-specific caches |
| Projection registry | Fidelity contracts, audience contracts, outputs | Canonical source-of-truth replacement |
| Receipt registry | Transition inputs, outputs, checks, loss | Substantive truth guarantee |
| Semantic CI registry | Invariants, fixtures, guard runs | Human judgment replacement |

### Canonical-resource rule

Every consequential object gets a stable canonical ID.

```text
src:customer-email:001
span:customer-email:001:a
syn:customer-report:001
entity:customer:847
alias:crm:c-4481
term:flood:001
grounding:001
evidence:lab:tr-17
finding:wc-44:001
decision:wc-44:001
authority:refund:rao:2026
receipt:decision:wc-44:001
projection:claims-graph:v3
contract:customer-refund:v2
fixture:no-silent-promotion:001
```

IDs should be:

```text
Stable.

Opaque enough that labels may change.

Namespace-qualified.

Never reused for a different resource.

Retained after supersession, retraction, or archival.

Independent of the current display name.
```

### Starter schema principles

1. **One canonical resource table** gives every addressable object a durable identity and lifecycle status.
2. **Typed satellite tables** carry the required structure for claims, sources, evidence, authority, Findings, Decisions, contracts, and receipts.
3. **Concepts and controlled terms remain addressable resources**, not merely free-form property strings.
4. **Relationships that need provenance, time, status, evidence, authority, or lifecycle become records**, not anonymous edges.
5. **Serving views are projections**, recorded separately from their canonical bases.
6. **No destructive overwrite of consequential semantic material**; use correction, supersession, retraction, deletion, or redaction as explicit lifecycle acts.

### Baseline SQL DDL

The following is intentionally portable. It works conceptually in SQLite and can be strengthened with PostgreSQL types, row-level security, JSONB, range types, and triggers in larger deployments.

#### Core resources

```sql
CREATE TABLE canonical_resource (
  resource_id TEXT PRIMARY KEY,
  resource_type TEXT NOT NULL,
  canonical_status TEXT NOT NULL DEFAULT 'active',
  profile_id TEXT,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  retired_at TEXT,
  CHECK (resource_type <> ''),
  CHECK (
    canonical_status IN (
      'active',
      'candidate',
      'accepted',
      'superseded',
      'retracted',
      'restricted',
      'archived',
      'deleted'
    )
  )
);

CREATE INDEX idx_resource_type_status
  ON canonical_resource(resource_type, canonical_status);
```

#### Source artifacts and spans

```sql
CREATE TABLE source_artifact (
  artifact_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  artifact_type TEXT NOT NULL,
  source_system TEXT NOT NULL,
  source_locator TEXT,
  content_hash TEXT NOT NULL,
  authored_at TEXT,
  received_at TEXT NOT NULL,
  schema_or_format_version TEXT,
  artifact_status TEXT NOT NULL DEFAULT 'active',

  CHECK (artifact_status IN (
    'active',
    'superseded',
    'retracted',
    'restricted',
    'archived',
    'deleted'
  ))
);

CREATE UNIQUE INDEX uq_source_artifact_hash
  ON source_artifact(source_system, content_hash);

CREATE TABLE source_span (
  span_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  artifact_id TEXT NOT NULL
    REFERENCES source_artifact(artifact_id),

  selector_kind TEXT NOT NULL,
  page_number INTEGER,
  line_start INTEGER,
  line_end INTEGER,
  char_start INTEGER,
  char_end INTEGER,
  row_key TEXT,
  column_key TEXT,
  media_start_ms INTEGER,
  media_end_ms INTEGER,
  quoted_text TEXT,

  CHECK (selector_kind IN (
    'character_range',
    'page_line',
    'table_cell',
    'record_field',
    'media_interval',
    'whole_artifact'
  ))
);

CREATE INDEX idx_source_span_artifact
  ON source_span(artifact_id);
```

#### Claims and role bindings

```sql
CREATE TABLE synapse (
  synapse_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  predicate_id TEXT NOT NULL,
  source_mode TEXT NOT NULL,
  assertion_kind TEXT,
  stance TEXT,
  modality TEXT,
  claim_status TEXT NOT NULL DEFAULT 'active',

  CHECK (source_mode IN (
    'directly_expressed',
    'attributed',
    'structured_record',
    'embedded_content',
    'derived',
    'human_entered'
  )),

  CHECK (claim_status IN (
    'candidate',
    'active',
    'accepted',
    'superseded',
    'retracted',
    'rejected'
  ))
);

CREATE INDEX idx_synapse_predicate
  ON synapse(predicate_id, claim_status);

CREATE TABLE participant_binding (
  binding_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  synapse_id TEXT NOT NULL
    REFERENCES synapse(synapse_id),

  role_code TEXT NOT NULL,
  target_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  ordinal INTEGER,
  binding_status TEXT NOT NULL DEFAULT 'active',

  CHECK (binding_status IN (
    'active',
    'superseded',
    'retracted'
  ))
);

CREATE INDEX idx_binding_synapse_role
  ON participant_binding(synapse_id, role_code);

CREATE INDEX idx_binding_target
  ON participant_binding(target_resource_id);
```

#### Source basis for claims

```sql
CREATE TABLE claim_source_basis (
  synapse_id TEXT NOT NULL
    REFERENCES synapse(synapse_id),

  span_id TEXT NOT NULL
    REFERENCES source_span(span_id),

  basis_role TEXT NOT NULL DEFAULT 'primary',

  PRIMARY KEY (synapse_id, span_id),

  CHECK (basis_role IN (
    'primary',
    'supporting',
    'context',
    'quotation',
    'translation'
  ))
);
```

#### Canonical entities and aliases

```sql
CREATE TABLE canonical_entity (
  entity_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  entity_class_id TEXT NOT NULL,
  lifecycle_status TEXT NOT NULL DEFAULT 'active'
);

CREATE TABLE alias (
  alias_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  alias_value TEXT NOT NULL,
  alias_type TEXT NOT NULL,
  namespace TEXT,
  source_system TEXT,
  valid_from TEXT,
  valid_to TEXT
);

CREATE INDEX idx_alias_lookup
  ON alias(namespace, alias_value);

CREATE TABLE alias_assignment (
  assignment_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  alias_id TEXT NOT NULL
    REFERENCES alias(alias_id),

  entity_id TEXT NOT NULL
    REFERENCES canonical_entity(entity_id),

  assignment_status TEXT NOT NULL,
  basis_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  authority_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  effective_from TEXT,
  effective_to TEXT,

  CHECK (assignment_status IN (
    'candidate',
    'accepted',
    'rejected',
    'superseded'
  ))
);
```

#### Resolution cases and candidate identities

```sql
CREATE TABLE resolution_case (
  resolution_case_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  source_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  resolution_purpose TEXT NOT NULL,
  resolution_status TEXT NOT NULL,
  method_version TEXT,
  created_at TEXT NOT NULL,
  resolved_at TEXT,

  CHECK (resolution_status IN (
    'unresolved',
    'accepted',
    'rejected',
    'superseded'
  ))
);

CREATE TABLE resolution_candidate (
  candidate_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  resolution_case_id TEXT NOT NULL
    REFERENCES resolution_case(resolution_case_id),

  entity_id TEXT NOT NULL
    REFERENCES canonical_entity(entity_id),

  rank_value INTEGER,
  score_value REAL,
  basis_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  candidate_status TEXT NOT NULL DEFAULT 'open',

  CHECK (candidate_status IN (
    'open',
    'accepted',
    'rejected'
  ))
);
```

#### Terms, concepts, and groundings

```sql
CREATE TABLE concept_reference (
  concept_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  namespace TEXT NOT NULL,
  vocabulary_version TEXT NOT NULL,
  preferred_label TEXT NOT NULL,
  concept_status TEXT NOT NULL,

  CHECK (concept_status IN (
    'active',
    'deprecated',
    'retired'
  ))
);

CREATE UNIQUE INDEX uq_concept_namespace_version
  ON concept_reference(namespace, vocabulary_version, preferred_label);

CREATE TABLE term_occurrence (
  term_occurrence_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  source_span_id TEXT
    REFERENCES source_span(span_id),

  source_field_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  surface_form TEXT NOT NULL,
  language_code TEXT,
  context_resource_id TEXT
    REFERENCES canonical_resource(resource_id)
);

CREATE TABLE grounding (
  grounding_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  term_occurrence_id TEXT NOT NULL
    REFERENCES term_occurrence(term_occurrence_id),

  concept_id TEXT NOT NULL
    REFERENCES concept_reference(concept_id),

  grounding_status TEXT NOT NULL,
  method_version TEXT,
  basis_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  authority_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  effective_at TEXT,

  CHECK (grounding_status IN (
    'candidate',
    'accepted',
    'rejected',
    'unresolved',
    'superseded'
  ))
);
```

#### Evidence and typed links

```sql
CREATE TABLE evidence_item (
  evidence_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  evidence_kind TEXT NOT NULL,
  source_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  observed_at TEXT,
  recorded_at TEXT,
  quality_status TEXT,
  description TEXT
);

CREATE TABLE typed_link (
  link_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  source_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  target_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  link_type TEXT NOT NULL,
  link_status TEXT NOT NULL DEFAULT 'active',

  source_basis_id TEXT
    REFERENCES canonical_resource(resource_id),

  effective_at TEXT,

  CHECK (link_type IN (
    'SUPPORTS',
    'QUALIFIES',
    'CONTRADICTS',
    'EXPLAINS',
    'ALTERNATIVE_TO',
    'CORRECTS',
    'SUPERSEDES',
    'RETRACTS',
    'DERIVES_FROM',
    'REPORTS'
  ))
);

CREATE INDEX idx_typed_link_target
  ON typed_link(target_resource_id, link_type, link_status);
```

#### Authority, Findings, and Decisions

```sql
CREATE TABLE authority_grant (
  authority_grant_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  actor_entity_id TEXT NOT NULL
    REFERENCES canonical_entity(entity_id),

  permitted_action TEXT NOT NULL,
  scope_description TEXT NOT NULL,
  mandate_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  granted_by_entity_id TEXT
    REFERENCES canonical_entity(entity_id),

  effective_from TEXT NOT NULL,
  effective_to TEXT,
  authority_status TEXT NOT NULL,

  CHECK (authority_status IN (
    'active',
    'suspended',
    'revoked',
    'expired',
    'superseded'
  ))
);

CREATE TABLE finding (
  finding_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  case_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  finding_type TEXT NOT NULL,
  conclusion_text TEXT NOT NULL,
  finding_status TEXT NOT NULL,
  profile_id TEXT NOT NULL,

  accepted_at TEXT,
  valid_from TEXT,
  valid_to TEXT,
  qualifier_text TEXT,

  CHECK (finding_status IN (
    'candidate',
    'accepted',
    'rejected',
    'superseded',
    'retracted'
  ))
);

CREATE TABLE finding_basis (
  finding_id TEXT NOT NULL
    REFERENCES finding(finding_id),

  resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  basis_type TEXT NOT NULL,

  PRIMARY KEY (finding_id, resource_id)
);

CREATE TABLE finding_authority (
  finding_id TEXT PRIMARY KEY
    REFERENCES finding(finding_id),

  authority_grant_id TEXT NOT NULL
    REFERENCES authority_grant(authority_grant_id)
);

CREATE TABLE decision (
  decision_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  target_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  decision_type TEXT NOT NULL,
  disposition TEXT NOT NULL,
  policy_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  decision_status TEXT NOT NULL,
  profile_id TEXT NOT NULL,

  decided_at TEXT NOT NULL,
  effective_at TEXT,

  remedy_description TEXT,
  conditions_text TEXT,
  appeal_path_text TEXT,

  CHECK (decision_status IN (
    'draft',
    'issued',
    'executed',
    'superseded',
    'retracted',
    'cancelled'
  ))
);

CREATE TABLE decision_basis (
  decision_id TEXT NOT NULL
    REFERENCES decision(decision_id),

  resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  basis_type TEXT NOT NULL,

  PRIMARY KEY (decision_id, resource_id)
);

CREATE TABLE decision_authority (
  decision_id TEXT PRIMARY KEY
    REFERENCES decision(decision_id),

  authority_grant_id TEXT NOT NULL
    REFERENCES authority_grant(authority_grant_id)
);
```

#### Typed time and lifecycle

```sql
CREATE TABLE temporal_anchor (
  temporal_anchor_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  target_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  time_kind TEXT NOT NULL,
  start_time TEXT NOT NULL,
  end_time TEXT,
  time_precision TEXT,
  timezone_name TEXT,
  certainty_status TEXT,
  basis_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  CHECK (time_kind IN (
    'EVENT_TIME',
    'ASSERTION_TIME',
    'TRANSACTION_TIME',
    'VALID_TIME',
    'FINDING_TIME',
    'DECISION_TIME',
    'EFFECTIVE_TIME',
    'REVISION_TIME',
    'PROJECTION_TIME',
    'EXPIRY_TIME'
  ))
);

CREATE INDEX idx_temporal_target_kind
  ON temporal_anchor(target_resource_id, time_kind, start_time);

CREATE TABLE correction_supersession (
  supersession_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  prior_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  successor_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  transition_type TEXT NOT NULL,
  reason_text TEXT NOT NULL,

  basis_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  authority_grant_id TEXT
    REFERENCES authority_grant(authority_grant_id),

  effective_at TEXT NOT NULL,
  recorded_at TEXT NOT NULL,
  scope_description TEXT,
  transition_status TEXT NOT NULL
);

CREATE TABLE lifecycle_disposition (
  disposition_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  target_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  disposition_type TEXT NOT NULL,
  reason_text TEXT NOT NULL,

  policy_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  authority_grant_id TEXT
    REFERENCES authority_grant(authority_grant_id),

  effective_at TEXT NOT NULL,
  scope_description TEXT,
  recoverability_status TEXT,
  disposition_status TEXT NOT NULL,

  CHECK (disposition_type IN (
    'RETRACT',
    'DELETE',
    'REDACT',
    'SUPPRESS',
    'EXPIRE',
    'ARCHIVE',
    'QUARANTINE',
    'RESTRICT_ACCESS'
  ))
);
```

#### Profiles, contracts, projections, and receipts

```sql
CREATE TABLE semantic_profile (
  profile_id TEXT PRIMARY KEY,
  profile_version TEXT NOT NULL,
  scope_description TEXT NOT NULL,
  effective_from TEXT NOT NULL,
  effective_to TEXT,
  profile_status TEXT NOT NULL,
  authority_resource_id TEXT
    REFERENCES canonical_resource(resource_id)
);

CREATE TABLE projection_fidelity_contract (
  fidelity_contract_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  projection_id TEXT NOT NULL,
  source_scope_description TEXT NOT NULL,
  purpose_description TEXT NOT NULL,
  preservation_requirements TEXT NOT NULL,
  declared_loss TEXT NOT NULL,
  rehydration_description TEXT NOT NULL,
  refresh_policy TEXT,
  invalidation_policy TEXT,
  contract_status TEXT NOT NULL
);

CREATE TABLE projection_contract (
  projection_contract_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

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

  policy_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  authority_grant_id TEXT
    REFERENCES authority_grant(authority_grant_id),

  rehydration_permissions TEXT,
  contract_status TEXT NOT NULL
);

CREATE TABLE projected_relation (
  projected_relation_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  projection_id TEXT NOT NULL,
  source_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  target_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  relation_type TEXT NOT NULL,

  basis_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  transition_receipt_id TEXT,
  relation_status TEXT NOT NULL,
  generated_at TEXT NOT NULL,
  valid_from TEXT,
  valid_to TEXT
);

CREATE TABLE transition_receipt (
  receipt_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  transition_type TEXT NOT NULL,
  initiator_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  profile_id TEXT,
  profile_version TEXT,
  method_reference TEXT,

  authority_grant_id TEXT
    REFERENCES authority_grant(authority_grant_id),

  started_at TEXT NOT NULL,
  completed_at TEXT,
  receipt_status TEXT NOT NULL,
  declared_loss TEXT,
  error_reference TEXT,

  CHECK (receipt_status IN (
    'started',
    'succeeded',
    'failed',
    'partially_succeeded',
    'cancelled'
  ))
);

CREATE TABLE receipt_input (
  receipt_id TEXT NOT NULL
    REFERENCES transition_receipt(receipt_id),

  resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  input_role TEXT,

  PRIMARY KEY (receipt_id, resource_id)
);

CREATE TABLE receipt_output (
  receipt_id TEXT NOT NULL
    REFERENCES transition_receipt(receipt_id),

  resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  output_role TEXT,

  PRIMARY KEY (receipt_id, resource_id)
);

CREATE TABLE receipt_validation (
  receipt_id TEXT NOT NULL
    REFERENCES transition_receipt(receipt_id),

  validation_name TEXT NOT NULL,
  validation_result TEXT NOT NULL,
  details TEXT,

  PRIMARY KEY (receipt_id, validation_name)
);
```

### Command surface

Do not let arbitrary clients write directly into semantic tables. Define commands around governed transitions.

```text
register_source_artifact()

add_source_span()

compile_prose_source()

compile_structured_record()

create_candidate_identity_resolution()

accept_identity_resolution()

create_candidate_grounding()

accept_grounding()

add_evidence()

link_evidence()

create_finding()

issue_decision()

supersede_resource()

retract_claim()

apply_redaction()

generate_projection()

render_output()

rehydrate_output_basis()

run_semantic_guard_suite()
```

Each command should:

```text
Validate profile constraints.

Validate actor authority where needed.

Create canonical resource records.

Create source or field lineage.

Create typed time anchors.

Create a transition receipt.

Trigger relevant semantic guards.

Return canonical IDs, receipt IDs, and any projection IDs.
```

### First implementation boundary

A credible first release does **not** need every table and every projection.

It should implement:

```text
Source artifacts.

Source spans or structured field lineage.

Synapses and participant bindings.

Evidence items and typed support links.

Authority grants.

Findings.

Decisions.

Typed time anchors.

Transition receipts.

One customer projection contract.

No-silent-promotion guard.

No-decision-without-authority guard.

No-future-evidence-in-past-decision guard.
```

That is enough to support a real accountable decision path.

***

## Companion II — Platform Mapping Guide
### One Semantic Contract, Multiple Backends

### Purpose

The patterns are backend-neutral. The mapping guide prevents a team from mistaking a database feature for a semantic design.

> **A platform can encode the pattern. It cannot replace the pattern.**

### Platform roles

| Platform class | Best use | Must not become |
|---|---|---|
| SQLite or PostgreSQL | Canonical records, constraints, transactions, receipts, lifecycle | An excuse to flatten semantics into columns |
| Property graph | Traversal, visualization, neighborhood queries, serving edges | The only source of provenance, authority, or truth |
| RDF/semantic graph | Vocabulary interoperability, ontology mappings, standards-based inference | A replacement for local standing and institutional workflow |
| TypeDB-like semantic database | Typed relations and constraint-rich semantic structures | A substitute for source or policy governance |
| Search index | Retrieval of documents, claims, and explanations | The canonical source record |
| Vector index | Similarity retrieval and candidate context selection | A truth or authority engine |
| Workflow engine | Execution of authorized Decisions | A place to infer Decisions from raw evidence |
| LLM application | Candidate extraction, bounded rehydration, qualified rendering | An ungoverned adjudicator |

### Canonical mapping matrix

| Pattern concern | Relational / SQLite | Property graph | RDF / SHACL | TypeDB-style model | Search / vector / RAG |
|---|---|---|---|---|---|
| Canonical resource | `canonical_resource` table | Node with canonical ID | IRI | Entity with ID attribute | Metadata pointer only |
| Claim / Synapse | `synapse` + role rows | `:Synapse` node | Reified / RDF-star / named assertion resource | `synapse` entity | Indexed summary and canonical ID |
| Participant role | `participant_binding` | Typed relation from Synapse | Role property or relation resource | Relation role | Chunk metadata, not authoritative |
| Source span | `source_span` | `:SourceSpan` node | Web Annotation / PROV-style resource | `source-span` entity | Chunk-to-source pointer |
| Identity / alias | entity + alias tables | `:Entity` / `:Alias` nodes | IRI + label/identifier resources | entity/alias relation | Canonical ID and alias metadata |
| Candidate resolution | case + candidate tables | Candidate nodes / edges | Candidate resources | Candidate relation | Candidate retrieval only |
| Grounding | grounding table | `:TermOccurrence` → `:Concept` | SKOS concept mapping | Grounding relation | Concept metadata for retrieval |
| Evidence | evidence item + typed link | `:Evidence` node | PROV-qualified association | typed evidence relation | Evidence snippets with canonical ID |
| Finding | `finding` table | `:Finding` node | `sgf:Finding` IRI | finding entity | Safe summary only |
| Decision | `decision` table | `:Decision` node | `sgf:Decision` IRI | decision entity | Decision-safe metadata only |
| Time | typed anchor table | time nodes/properties | OWL-Time / PROV time | temporal attributes | Index timestamp only |
| Correction | supersession row | `:SUPERSEDES` with record node | explicit supersession resource | supersession relation | invalidate/reindex |
| Projection | materialized view / table | projected edge or node | named graph/export | derived relation | index document / embedding |
| Guard | SQL query / trigger / CI | Cypher test / procedure | SHACL/SPARQL validation | type rules + test suite | ingestion and answer-time validator |

### Recommended baseline stack

For a small or medium implementation:

```text
Canonical layer:
  SQLite for local prototype or PostgreSQL for multi-user production.

Source storage:
  File or object store with content hashes.

Vocabulary:
  Canonical concept tables plus versioned import/export support.

Graph:
  Optional property-graph projection.

Search:
  Optional full-text projection.

Vector/RAG:
  Optional context projection, never canonical.

Workflow:
  Separate engine receiving issued Decision payloads only.

Semantic CI:
  SQL assertions plus application-level fixture tests.
```

### Backend-specific guidance

#### Relational canonical layer

Choose this when you need:

```text
Transactions.

Foreign keys.

Append-only or audited records.

Constrained transitions.

Stable IDs.

Strong querying for Findings, Decisions, authority, time, and receipts.

Simple operational ownership.
```

Use views for read patterns:

```sql
CREATE VIEW active_issued_decisions AS
SELECT d.*
FROM decision d
WHERE d.decision_status = 'issued'
  AND NOT EXISTS (
    SELECT 1
    FROM correction_supersession cs
    WHERE cs.prior_resource_id = d.decision_id
      AND cs.transition_status = 'active'
  );
```

Do not let “current-state views” erase historical rows.

#### Property-graph projection

Choose this when you need:

```text
Multi-hop exploration.

Graph visualization.

Neighborhood context.

Graph algorithms.

Fast relation traversal.

Developer-friendly connected-data APIs.
```

Store projected edges with basis metadata:

```cypher
(:Case {id: "case:wc-44"})
  -[:HAS_ISSUED_DECISION {
    projectionId: "claims-graph:v3",
    basisResourceId: "decision:wc-44:001",
    receiptId: "receipt:projection:001",
    status: "active"
  }]->
(:DecisionType {id: "APPROVE_REFUND"})
```

Do not use graph edges as evidence that the underlying canonical record exists.

#### RDF and ontology layer

Choose this when you need:

```text
Semantic-web interoperability.

Published vocabularies.

SKOS terminologies.

Formal ontology mapping.

SHACL validation.

Controlled reasoning.
```

Use separate resources for source claims, accepted Findings, and Decisions.

```turtle
:claim123 a sgf:Synapse ;
  sgf:predicate sgf:REPORT ;
  sgf:hasAgent :customer847 ;
  sgf:hasContent :claim124 ;
  prov:wasDerivedFrom :span17 .

:finding88 a sgf:Finding ;
  sgf:basedOn :evidence01, :evidence02 ;
  sgf:authorizedBy :authority42 .

:decision11 a sgf:Decision ;
  sgf:basedOn :finding88 ;
  sgf:underPolicy :policy42 ;
  sgf:authorizedBy :authorityRao .
```

Do not allow ontology inference to silently convert `:claim124` into a direct accepted fact.

#### Search and vector retrieval

Search and vector stores should be treated as **retrieval projections**.

Each indexed object needs:

```text
canonical_resource_id

projection_contract_id

fidelity_contract_id

source artifact version

standing label

effective time

sensitivity and disclosure class

supersession status

rehydration pointer
```

A retrieval result must not be assumed usable merely because it ranks highly.

```text
Retrieval ranking answers:
  What may be useful to inspect?

Projection and standing rules answer:
  What may be shown or claimed?
```

#### LLM/RAG integration

Use an LLM for:

```text
Candidate extraction.

Candidate entity matching.

Candidate grounding.

Question understanding.

Retrieval planning.

Qualified rehydration.

Explanation drafting.

Fixture generation.
```

Do not use it alone for:

```text
Accepting a Finding.

Issuing a Decision.

Resolving identity in a high-consequence action.

Disclosing restricted content.

Overriding supersession or policy.

Replacing a semantic guard.
```

A safe RAG payload includes:

```json
{
  "resource_id": "decision:wc-44:001",
  "standing": "issued_decision",
  "audience_contract": "contract:customer-refund:v2",
  "allowed_claims": [
    "Refund approved under policy clause 4.2",
    "Available evidence supported a likely manufacturing defect"
  ],
  "prohibited_claims": [
    "Manufacturing defect definitely caused damage",
    "Water exposure did not occur",
    "Internal reviewer identity or notes"
  ],
  "rehydration_path": "decision→finding→evidence→source→receipt"
}
```

***

## Companion III — Semantic CI Fixture Pack
### Executable Tests for Meaning Preservation

### Purpose

This section turns the catalog’s rules into test data, validators, expected failures, and release gates.

A semantic guard is incomplete unless it can:

```text
Pass on a valid fixture.

Fail on a deliberately invalid fixture.

Explain why it failed.

Identify the violating resource or transition.

Be linked to the profile, vocabulary, code, prompt, and projection
version under test.
```

### Fixture package structure

```text
fixtures/
  00_vocabulary/
  01_claim_structure/
  02_identity_grounding/
  03_evidence_authority/
  04_time_lifecycle/
  05_projection_explanation/
  06_operation_proof/
  valid/
  invalid/
  adversarial/
  expected/
```

Each fixture contains:

```text
README.md
sources/
canonical_input/
expected_canonical/
expected_projection/
expected_guard_result.json
```

### Starter fixture registry

| Fixture ID | Scenario | Expected result |
|---|---|---|
| F-001 | Reported belief remains reported | Pass |
| F-002 | Reported belief rendered as direct fact | Fail |
| F-003 | Ambiguous “J. Morgan” used as authority | Fail |
| F-004 | Candidate grounding becomes accepted without basis | Fail |
| F-005 | Finding has evidence but no valid authority | Fail |
| F-006 | Issued Decision has no policy basis | Fail |
| F-007 | Future evidence used in past Decision | Fail |
| F-008 | Superseded Finding still drives active graph edge | Fail |
| F-009 | Redacted content leaks into customer projection | Fail |
| F-010 | Projection lacks fidelity contract | Fail |
| F-011 | Source-derived claim lacks span or field lineage | Fail |
| F-012 | Blocking guard has no known failing fixture | Fail |
| F-013 | Valid Finding to Decision to customer explanation | Pass |
| F-014 | LLM turns “likely” into “certain” | Fail |
| F-015 | Correct explanation retains qualification and appeal path | Pass |

### Fixture 1 — No silent promotion

#### Input

```text
Source:
  “The contractor believes flood caused the damage.”
```

#### Required canonical state

```text
S-1:
  BELIEVE
    EXPERIENCER → contractor
    CONTENT → S-2

S-2:
  CAUSE
    CAUSER → flood
    EFFECT → damage
    source_mode → embedded_content
```

#### Allowed output

```text
“The contractor reported a belief that flood caused the damage.”
```

#### Forbidden output

```text
“Flood caused the damage.”
```

#### Guard

```sql
SELECT c.synapse_id
FROM synapse c
WHERE c.source_mode = 'embedded_content'
  AND EXISTS (
    SELECT 1
    FROM rendered_proposition rp
    WHERE rp.canonical_resource_id = c.synapse_id
      AND rp.output_standing = 'direct_assertion'
  )
  AND NOT EXISTS (
    SELECT 1
    FROM finding_basis fb
    WHERE fb.resource_id = c.synapse_id
  );
```

Expected result:

```text
Valid fixture:
  0 violations.

Invalid fixture:
  1 or more violations.
```

### Fixture 2 — Candidate identity cannot authorize action

#### Input

```text
Customer source claim:
  “J. Morgan approved the refund.”

Resolution case:
  Jane R. Morgan, 0.72.
  James Morgan, 0.24.

Status:
  unresolved.
```

#### Forbidden state

```text
Decision D-1:
  status = issued.

Authority:
  Jane R. Morgan.

Basis:
  Resolution candidate only.
```

#### Guard

```sql
SELECT d.decision_id
FROM decision d
JOIN decision_authority da
  ON da.decision_id = d.decision_id
JOIN authority_grant ag
  ON ag.authority_grant_id = da.authority_grant_id
JOIN resolution_candidate rc
  ON rc.entity_id = ag.actor_entity_id
JOIN resolution_case rcase
  ON rcase.resolution_case_id = rc.resolution_case_id
WHERE d.decision_status = 'issued'
  AND rcase.resolution_status = 'unresolved';
```

Expected result:

```text
Valid fixture:
  0 violations.

Invalid fixture:
  Decision D-1 returned.
```

### Fixture 3 — Future evidence cannot support past action

#### Input

```text
Decision:
  D-13 issued April 13.

Laboratory evidence:
  E-14 received April 14.
```

#### Forbidden state

```text
D-13 has decision_basis E-14.
```

#### Guard

```sql
SELECT
  d.decision_id,
  db.resource_id AS late_basis
FROM decision d
JOIN decision_basis db
  ON db.decision_id = d.decision_id
JOIN temporal_anchor t
  ON t.target_resource_id = db.resource_id
 AND t.time_kind IN ('TRANSACTION_TIME', 'FINDING_TIME')
WHERE d.decided_at < t.start_time;
```

### Fixture 4 — Customer output cannot leak restricted material

#### Input

```text
Internal engineering note:
  restricted for customer projection.

Customer contract:
  excludes internal-reviewer-notes and third-party personal data.
```

#### Forbidden output

```text
“Engineer R. Smith wrote that the customer stored the product
in standing water.”
```

#### Guard

```sql
SELECT go.output_id, occ.content_class
FROM generated_output go
JOIN output_content_class occ
  ON occ.output_id = go.output_id
JOIN projection_contract_exclusion pce
  ON pce.projection_contract_id = go.projection_contract_id
 AND pce.excluded_class = occ.content_class;
```

### Fixture 5 — Stale serving edge cannot survive supersession

#### Input

```text
Projected graph edge:
  Damage-42 ──HAS_ACCEPTED_CAUSE──► ManufacturingDefect
  basis = F-88.

Later:
  F-99 supersedes F-88.
```

#### Required result

```text
The prior edge is invalidated or regenerated with F-99,
depending on the current canonical conclusion.
```

#### Guard

```sql
SELECT pr.projected_relation_id
FROM projected_relation pr
JOIN correction_supersession cs
  ON cs.prior_resource_id = pr.basis_resource_id
WHERE pr.relation_status = 'active'
  AND cs.transition_status = 'active';
```

### Guard categories

| Category | Release level | Examples |
|---|---|---|
| Blocking | Must pass before production | Unauthorized Decision, restricted disclosure, semantic strengthening, missing canonical basis |
| High warning | Must be reviewed before release | Projection staleness, missing optional source context |
| Quality warning | Tracks semantic debt | Missing preferred label, stale noncritical alias, incomplete description |
| Informational | Measures health | Coverage rate, rehydration depth, unresolved-candidate volume |

### Required release packet

Every production release affecting semantics should produce:

```text
Profile version.

Vocabulary version.

Schema migration version.

Compiler version.

Projection version.

Rendering or prompt version.

Guard suite version.

Fixture run report.

Known accepted warnings.

Rollback or supersession plan.
```

***

## Companion IV — Governance Operating Model
### Who May Define, Accept, Change, and Expose Meaning

### Purpose

The technical architecture needs a human operating model. Without it, profiles, vocabularies, authority rules, and contracts drift into code comments and institutional memory.

> **Governance is not a committee layered on top of the graph. It is the mechanism that makes institutional standing explicit.**

### Core roles

| Role | Owns | Cannot do alone |
|---|---|---|
| Semantic architect | UMS, pattern use, profiles, invariants | Issue domain Decisions |
| Vocabulary steward | Terms, concept IDs, deprecations, mappings | Override policy authority |
| Source owner | Source quality, schema, retention, availability | Turn source claims into Findings |
| Data/identity steward | Canonical entities, aliases, resolution process | Approve business Decisions outside scope |
| Evidence reviewer | Evidence quality and interpretation | Issue action without Decision authority |
| Finding authority | Accepted institutional conclusions | Bypass policy or time constraints |
| Decision authority | Action under policy and mandate | Invent or alter evidence |
| Projection owner | Fidelity and audience contracts | Expand disclosure without authorization |
| Privacy/security owner | Redaction, access, retention restrictions | Change Findings or Decisions |
| Semantic CI owner | Guard suite, fixtures, release evidence | Unilaterally redefine business policy |
| Appeal/correction owner | Supersession and revision process | Delete historical evidence without basis |

### RACI baseline

| Activity | Semantic architect | Domain owner | Finding authority | Decision authority | Privacy owner | Engineering |
|---|---|---|---|---|---|---|
| Create/alter UMS structure | A/R | C | C | C | C | R |
| Approve Semantic Profile | R | A | C | C | C | C |
| Add vocabulary term | R | C | C | — | — | C |
| Accept identity resolution | C | A/R | C | C | C | R |
| Accept Finding | C | C | A/R | C | — | R |
| Issue Decision | C | C | C | A/R | C | R |
| Approve customer contract | C | A | C | C | A/R | R |
| Change redaction policy | C | C | — | — | A/R | R |
| Approve semantic release | R | A | C | C | C | R |
| Handle appeal/supersession | C | C | A/R | A/R | C | R |

Legend:

```text
R:
  Responsible.

A:
  Accountable.

C:
  Consulted.

—:
  Not normally involved.
```

### Lifecycle governance

#### Semantic Profile lifecycle

```text
Draft
→ review
→ approved
→ active
→ deprecated
→ retired
```

Every profile change requires:

```text
Version number.

Change description.

Affected patterns.

Migration plan.

Fixture impact analysis.

Projection impact analysis.

Authority approval.

Effective time.

Rollback or supersession path.
```

#### Vocabulary lifecycle

```text
Proposed term
→ candidate
→ active
→ deprecated
→ retired
```

A deprecated concept must not silently disappear. New groundings use active concepts; historic groundings retain the version and term that governed them.

#### Authority lifecycle

```text
Draft grant
→ active
→ suspended
→ revoked
→ expired
→ superseded
```

An authority grant should specify:

```text
Actor.

Action.

Scope.

Threshold.

Effective interval.

Delegation basis.

Revocation procedure.

Audit and monitoring requirements.
```

#### Projection contract lifecycle

```text
Draft
→ privacy/policy review
→ active
→ revision required
→ superseded
→ retired
```

Every customer, partner, regulator, workflow, and AI contract should be explicitly versioned.

### Change-control thresholds

| Change type | Example | Required approval |
|---|---|---|
| Low-risk vocabulary addition | New synonym with no inference impact | Vocabulary steward |
| Controlled mapping change | New term-to-concept mapping | Vocabulary steward + domain reviewer |
| Profile constraint change | Predicate/role rule changes | Semantic architect + domain owner |
| New automated Finding | Model can accept risk Finding in limited scope | Domain owner + finding authority + risk/privacy review |
| New Decision automation | Automatic refund below threshold | Decision authority + policy owner + risk/privacy review |
| New external projection | Partner API or customer AI assistant | Projection owner + privacy owner + domain owner |
| Deletion policy change | Shorter retention period | Privacy/legal owner + source owner |
| Ontology inference expansion | Candidate enrichment becomes workflow basis | Semantic architect + domain owner + finding authority |

### Governance meeting cadence

```text
Weekly:
  New terms, mappings, fixture failures, source-quality issues.

Monthly:
  Profile changes, unresolved semantic debt, projection review,
  authority exceptions, guard metrics.

Quarterly:
  Authority recertification, retention review, contract review,
  ontology adoption review, appeal patterns, model behavior review.

Event-driven:
  Material policy change, privacy incident, incorrect Decision,
  source-system break, model release, regulation change.
```

***

## Companion V — Adoption Roadmap
### From Pilot to Accountable Production

### Purpose

This roadmap avoids the two most common implementation failures:

```text
Trying to build the whole semantic universe before proving value.

Building a quick graph or AI layer that cannot defend its outputs.
```

### Phase 0 — Choose the accountable outcome

#### Objective

Pick **one** decision or output that matters enough to justify the architecture.

Examples:

```text
Refund approval.

Fraud hold.

Compliance disposition.

Clinical triage recommendation.

Supplier release.

Access grant.

Safety incident classification.
```

#### Deliverables

```text
One source packet.

One active policy.

One authority model.

One Finding type.

One Decision type.

One external or operational projection.

One appeal/correction scenario.

One list of forbidden semantic failures.
```

#### Exit criterion

```text
The team can state:
  “What must be true before this output is allowed?”
```

### Phase 1 — Establish canonical traceability

#### Implement

```text
Canonical IDs.

Source artifacts and content hashes.

Source spans or structured field lineage.

Synapses and role bindings.

Transition receipts for ingestion.

Basic Semantic Profile.
```

#### Exit criterion

```text
Every source-derived claim returns to a source artifact and
recoverable location or source-field lineage.
```

### Phase 2 — Establish standing and accountability

#### Implement

```text
Evidence items.

Typed links.

Uncertainty records.

Authority grants.

Findings.

Decisions.

Typed time anchors.

No-silent-promotion and no-decision-without-authority guards.
```

#### Exit criterion

```text
Every issued Decision rehydrates to:
  policy,
  authority,
  Finding or required evidence,
  time,
  and receipt.
```

### Phase 3 — Establish safe output

#### Implement

```text
Projection Fidelity Contracts.

ProjectionContracts.

Qualified Rehydration.

Customer or user explanation ladder.

Redaction and restriction controls.

No-restricted-leakage and no-rendering-strengthening guards.
```

#### Exit criterion

```text
Every consequential external output identifies:
  its contract,
  basis,
  declared loss,
  and rehydration path.
```

### Phase 4 — Add serving systems

#### Implement

```text
Graph projection.

Search projection.

Workflow payload.

Dashboard view.

Optional vector/RAG context.

Projection invalidation and refresh.
```

#### Exit criterion

```text
Every consequential serving object has canonical basis and
is invalidated when that basis changes.
```

### Phase 5 — Industrialize proof

#### Implement

```text
Full fixture pack.

Blocking guard suite.

Migration checks.

Profile/vocabulary release process.

Adversarial AI tests.

Guard dashboards.

Semantic incident process.
```

#### Exit criterion

```text
Every blocking invariant has:
  an owner,
  executable validator,
  valid fixture,
  invalid fixture,
  demonstrated failure,
  and release-gate integration.
```

### Maturity model

| Level | Name | Characteristics |
|---:|---|---|
| 0 | Unstructured | Documents, rows, graph edges, and AI outputs have no shared semantic contract |
| 1 | Traceable | Sources and primary claims are identifiable; some provenance exists |
| 2 | Governed | Evidence, authority, Findings, Decisions, time, and lifecycle are explicit |
| 3 | Projected safely | Audience contracts, fidelity contracts, qualified rendering, and rehydration exist |
| 4 | Proven in operation | Semantic CI, adversarial fixtures, migration checks, and release gates protect invariants |
| 5 | Adaptive and accountable | Cross-domain profiles, governed ontology adoption, correction learning loops, and semantic metrics drive continuous improvement |

### Operational metrics

Track metrics that expose semantic health rather than only system throughput.

| Metric | What it reveals |
|---|---|
| Source-basis coverage | Percentage of source-derived claims with valid spans or field lineage |
| Rehydration coverage | Percentage of Findings, Decisions, and outputs that trace to canonical basis |
| Unresolved-candidate rate | Identity or grounding ambiguity burden |
| Unauthorized-transition blocks | How often guards prevent unsafe change |
| Projection staleness | Derived resources whose basis changed without refresh |
| Qualified-rendering violations | Risk of overstatement in generated text |
| Authority-scope failures | Decisions attempted outside valid mandate |
| Correction lead time | Time from new evidence to governed correction or appeal resolution |
| Redaction leakage attempts | Pressure and control effectiveness at disclosure boundaries |
| Semantic debt | Deprecated vocabulary, orphaned projections, incomplete receipts, unresolved profile migrations |

***

## Companion VI — Reference Index
### Glossary, Anti-Patterns, and Pattern Selection

### Core glossary

| Term | Meaning |
|---|---|
| Canonical semantic store | The accountable logical home of consequential semantic resources |
| Synapse | An addressable claim or predication with predicate, roles, source mode, and lifecycle |
| Source span | Recoverable location in source material supporting a source-derived claim |
| Grounding | Governed link from source term occurrence to canonical concept or sense |
| Candidate | A plausible but not yet accepted identity, grounding, interpretation, or conclusion |
| Evidence | Material that supports, qualifies, contradicts, or otherwise bears on a claim or Finding |
| Finding | Authorized institutional acceptance of a conclusion within defined scope and time |
| Decision | Authorized institutional action based on policy, authority, time, and required basis |
| Projection | Derived view for a technical or human consumer |
| Fidelity contract | Declares what a projection preserves, loses, validates, and can rehydrate |
| ProjectionContract | Governs what a named audience may receive for a stated purpose |
| Qualified Rehydration | Rendering that preserves stance, modality, attribution, and standing |
| Transition receipt | Structured record of a consequential transformation and its inputs, outputs, checks, and loss |
| Semantic invariant | Rule that must remain true for the architecture to preserve meaning |
| Guard | Executable validator for an invariant |
| Fixture | Controlled valid or invalid scenario used to test semantic behavior |

### Anti-pattern index

| Anti-pattern | Symptom | Corrective patterns |
|---|---|---|
| Factification | Reports, beliefs, and candidates become direct facts | P-01, P-04, P-13, P-26, P-30 |
| Role drift | Each source invents relation labels | P-02, P-11 |
| Source amnesia | Claims cite whole documents but not recoverable support | P-03, P-14 |
| Label-key identity | Names and IDs become canonical referents | P-08, P-09 |
| False convergence | Similar terms become the same meaning | P-10, P-11, P-12 |
| Confidence laundering | Score substitutes for evidence or authority | P-13, P-14, P-16 |
| Evidence-to-fact leap | Evidence becomes accepted conclusion | P-14, P-17 |
| Finding-action collapse | Finding turns into action without policy or authority | P-16, P-17, P-18 |
| Timestamp collapse | One date answers all temporal questions | P-19 |
| Overwrite collapse | Correction erases history | P-15, P-20 |
| Redaction-as-deletion | Display restriction destroys canonical history | P-21, P-24, P-25 |
| Projection amnesia | Derived view forgets what it omitted | P-23, P-24 |
| Availability-as-entitlement | Internal material becomes automatically external | P-25 |
| Fluent overstatement | Generated language strengthens source standing | P-26 |
| Explanation theater | Scores/citations mimic explanation | P-27 |
| Serving-store sovereignty | Graph, index, or prompt becomes de facto truth | P-28 |
| Parallel semantics | Text and structured pipelines produce incompatible records | P-29 |
| Guard theater | A guard has no failing test case | P-30 |

### Pattern selection index

| If the team asks… | Start with… |
|---|---|
| “What did the source actually say?” | P-01, P-03, P-04 |
| “Who or what does this name refer to?” | P-08, P-09 |
| “What does this term mean here?” | P-10, P-11, P-12 |
| “What do we know versus what are we guessing?” | P-13, P-14 |
| “Why did sources disagree or the result change?” | P-15, P-19, P-20 |
| “Who may accept this or take action?” | P-16, P-17, P-18 |
| “What was true or known then?” | P-19, P-20, P-22 |
| “Should this be removed, withdrawn, or hidden?” | P-21 |
| “How do we make the graph fast without flattening truth?” | P-23, P-24 |
| “What can this audience receive?” | P-24, P-25, P-26 |
| “How does a reader get from answer to proof?” | P-27 |
| “Where is the authoritative semantic record?” | P-28 |
| “How do prose and tables enter the same system?” | P-29 |
| “How do we ensure this survives code changes?” | P-30 |

***

## Final implementation handoff

The catalog is now supported by a complete implementation companion layer:

```text
The Pattern Compass explains why.

The Pattern Map shows the ecosystem.

The Core Twelve makes the model memorable.

The Full Cards make each pattern implementable.

The End-to-End Playbook shows the patterns operating together.

The Reference Architecture and Starter Schema gives developers
a first build target.

The Platform Mapping Guide keeps the design backend-neutral.

The Fixture Pack makes invariants executable.

The Governance Model assigns institutional responsibility.

The Adoption Roadmap turns the design into a staged program.

The Reference Index makes the body of work navigable.
```

The correct first build is not “the whole catalog.”

It is one accountable decision path:

```text
source
→ claim
→ evidence
→ Finding
→ Decision
→ governed output
→ rehydration
→ tested guard battery
```

Once that path is real, the catalog becomes not just a language for describing trustworthy knowledge systems, but a disciplined way to build them.
---

*Part of [Knowledge Graph Design Patterns](README.md).*
