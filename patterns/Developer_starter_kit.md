# Developer Starter Kit
### A Runnable Minimal Semantic System

This starter kit is a small, backend-neutral reference implementation for an **accountable decision path**:

```text
Source material
→ canonical claim
→ evidence
→ Finding
→ Decision
→ customer-safe explanation
→ receipts and semantic guards
```

It is intentionally small enough to run locally with SQLite, while preserving the architectural boundaries needed for a later PostgreSQL, property-graph, RDF, TypeDB, search, workflow, or RAG deployment.

> **SQLite is the starter substrate. The semantic contract is the product.**

The kit implements one warranty-refund workflow. The domain is replaceable. The core structures are not.

***

## What the Kit Demonstrates

### Implemented capabilities

```text
Register immutable source artifacts.

Store recoverable source spans.

Create source-grounded Synapses.

Bind participants through controlled roles.

Store evidence and typed support relations.

Store authority grants.

Create an accepted Finding.

Issue a policy-backed Decision.

Generate a customer-safe explanation.

Create transition receipts.

Run semantic guards.

Demonstrate both passing and failing fixtures.
```

### Explicit non-goals

This first kit does not attempt to implement:

```text
A production NLP pipeline.

A universal ontology.

A complete user-management system.

A full workflow engine.

A real payment processor.

A full graph database.

A complete front-end.

All thirty patterns at maximal depth.

Automatic legal, medical, financial, or policy adjudication.
```

It gives developers a correct semantic spine to extend.

***

## Repository Layout

```text
semantic-starter-kit/
│
├── README.md
│
├── db/
│   ├── schema.sql
│   ├── seed.sql
│   └── demo.db
│
├── data/
│   └── warranty_case/
│       ├── customer_email.md
│       ├── technician_report.md
│       ├── laboratory_record.json
│       ├── engineering_note.md
│       ├── warranty_policy.md
│       └── authority_grant.md
│
├── src/
│   ├── db.py
│   ├── ids.py
│   ├── register_source.py
│   ├── compile_prose.py
│   ├── compile_structured.py
│   ├── add_evidence.py
│   ├── create_finding.py
│   ├── issue_decision.py
│   ├── generate_projection.py
│   ├── render_customer_output.py
│   ├── rehydrate.py
│   └── run_demo.py
│
├── guards/
│   ├── 01_source_basis_required.sql
│   ├── 02_no_silent_promotion.sql
│   ├── 03_finding_requires_authority.sql
│   ├── 04_decision_requires_policy_authority_basis.sql
│   ├── 05_no_future_evidence.sql
│   ├── 06_no_restricted_output.sql
│   └── 07_no_stale_projection.sql
│
├── fixtures/
│   ├── valid/
│   │   └── warranty_refund_approved/
│   ├── invalid/
│   │   ├── reported_claim_promoted/
│   │   ├── candidate_as_authority/
│   │   ├── decision_without_policy/
│   │   ├── future_evidence_in_past_decision/
│   │   ├── restricted_customer_leak/
│   │   └── stale_projected_relation/
│   └── expected/
│
├── tests/
│   ├── test_valid_path.py
│   ├── test_guard_failures.py
│   ├── test_rendering.py
│   └── test_rehydration.py
│
└── docs/
    ├── architecture.md
    ├── walkthrough.md
    ├── profile.md
    ├── contracts.md
    └── fixture-guide.md
```

***

## Quick Start

### Prerequisites

```text
Python 3.11 or later.

SQLite 3.

No graph database required.

No external API required.

No LLM required.
```

### Run sequence

```bash
python -m venv .venv
source .venv/bin/activate

python -m pip install pytest

python src/run_demo.py

pytest -q
```

Expected outcome:

```text
1. Sources registered and versioned.
2. Source-grounded claims created.
3. Lab measurement compiled from structured record.
4. Evidence relations created.
5. Finding F-88 accepted.
6. Decision D-11 issued.
7. Customer-safe output generated.
8. All valid-path guards pass.
9. Each invalid fixture fails the intended guard.
```

***

## Minimal Semantic Profile

The starter kit uses one active profile.

```text
Profile:
  WarrantyClaimsProfile v1.0

Scope:
  Consumer appliance warranty claims.

Allowed predicates:
  REPORT
  BELIEVE
  OBSERVE
  MEASURE
  ASSESS
  POSSIBLE
  FIND
  DECIDE

Required roles:
  REPORT:
    AGENT, CONTENT

  BELIEVE:
    EXPERIENCER, CONTENT

  OBSERVE:
    AGENT, THEME, ATTRIBUTE

  MEASURE:
    AGENT, THEME, ATTRIBUTE, VALUE

Decision policy:
  APPROVE_REFUND requires:
    accepted Finding,
    active policy clause,
    valid refund authority,
    eligibility basis,
    remedy,
    effective time.

Customer output:
  May disclose:
    issued Decision,
    policy basis,
    customer-safe Finding summary,
    remedy,
    appeal path.

  May not disclose:
    internal reviewer notes,
    third-party personal data,
    candidate identities,
    draft assessments.
```

***

## Sample Sources

### Customer email

```text
Subject: Blender refund request

My blender stopped working after water entered the lower storage room.
J. Morgan approved my refund.
```

### Technician report

```text
Scorch marks were observed near the heating element.
The technician believes the heating element may have failed before delivery.
```

### Laboratory record

```json
{
  "test_id": "TR-17",
  "component_id": "HE-44",
  "metric_code": "WINDING_RESISTANCE",
  "value": 0.4,
  "unit": "ohm",
  "expected_min": 1.1,
  "expected_max": 1.5,
  "operator_id": "tech-9",
  "recorded_at": "2026-04-14T09:08:00-05:00"
}
```

### Engineering note

```text
External water exposure cannot be excluded as a contributing factor.
```

### Policy clause

```text
Warranty policy version 3.0, clause 4.2:

A refund may be approved when an authorized reviewer finds that
a manufacturing defect is likely and eligibility conditions are met.
```

### Authority grant

```text
A. Rao may approve consumer-appliance warranty refunds under $5,000
from 2026-01-01 through 2026-12-31.
```

***

## `db/schema.sql`
### Minimal SQLite Schema

This starter schema implements the required minimum for one accountable decision path.

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE canonical_resource (
  resource_id TEXT PRIMARY KEY,
  resource_type TEXT NOT NULL,
  canonical_status TEXT NOT NULL DEFAULT 'active',
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  CHECK (
    canonical_status IN (
      'candidate',
      'active',
      'accepted',
      'issued',
      'superseded',
      'retracted',
      'restricted',
      'archived',
      'deleted'
    )
  )
);

CREATE TABLE source_artifact (
  artifact_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  artifact_type TEXT NOT NULL,
  source_system TEXT NOT NULL,
  source_locator TEXT,
  content_hash TEXT NOT NULL,
  authored_at TEXT,
  received_at TEXT NOT NULL,
  artifact_status TEXT NOT NULL DEFAULT 'active'
);

CREATE TABLE source_span (
  span_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  artifact_id TEXT NOT NULL
    REFERENCES source_artifact(artifact_id),

  selector_kind TEXT NOT NULL,
  char_start INTEGER,
  char_end INTEGER,
  quoted_text TEXT,

  CHECK (
    selector_kind IN (
      'character_range',
      'record_field',
      'whole_artifact'
    )
  )
);

CREATE TABLE synapse (
  synapse_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  predicate_id TEXT NOT NULL,
  source_mode TEXT NOT NULL,
  stance TEXT,
  modality TEXT,
  claim_status TEXT NOT NULL DEFAULT 'active',

  CHECK (
    source_mode IN (
      'directly_expressed',
      'structured_record',
      'embedded_content',
      'derived',
      'human_entered'
    )
  )
);

CREATE TABLE participant_binding (
  binding_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  synapse_id TEXT NOT NULL
    REFERENCES synapse(synapse_id),

  role_code TEXT NOT NULL,
  target_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  ordinal INTEGER
);

CREATE TABLE claim_source_basis (
  synapse_id TEXT NOT NULL
    REFERENCES synapse(synapse_id),

  span_id TEXT NOT NULL
    REFERENCES source_span(span_id),

  basis_role TEXT NOT NULL DEFAULT 'primary',

  PRIMARY KEY (synapse_id, span_id)
);

CREATE TABLE canonical_entity (
  entity_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  entity_class_id TEXT NOT NULL,
  display_label TEXT NOT NULL
);

CREATE TABLE uncertainty_record (
  uncertainty_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  uncertainty_kind TEXT NOT NULL,
  target_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  question_text TEXT NOT NULL,
  uncertainty_status TEXT NOT NULL DEFAULT 'unresolved',

  CHECK (
    uncertainty_status IN (
      'unresolved',
      'resolved',
      'superseded'
    )
  )
);

CREATE TABLE evidence_item (
  evidence_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  evidence_kind TEXT NOT NULL,
  source_resource_id TEXT
    REFERENCES canonical_resource(resource_id),

  observed_at TEXT,
  recorded_at TEXT,
  description TEXT NOT NULL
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

  CHECK (
    link_type IN (
      'SUPPORTS',
      'QUALIFIES',
      'CONTRADICTS',
      'ALTERNATIVE_TO',
      'SUPERSEDES',
      'REPORTS'
    )
  )
);

CREATE TABLE authority_grant (
  authority_grant_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  actor_entity_id TEXT NOT NULL
    REFERENCES canonical_entity(entity_id),

  permitted_action TEXT NOT NULL,
  scope_description TEXT NOT NULL,

  effective_from TEXT NOT NULL,
  effective_to TEXT,
  authority_status TEXT NOT NULL DEFAULT 'active'
);

CREATE TABLE finding (
  finding_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  case_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  conclusion_text TEXT NOT NULL,
  finding_status TEXT NOT NULL DEFAULT 'candidate',
  profile_id TEXT NOT NULL,
  accepted_at TEXT,
  qualifier_text TEXT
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

CREATE TABLE policy_clause (
  policy_clause_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  policy_version TEXT NOT NULL,
  clause_code TEXT NOT NULL,
  clause_text TEXT NOT NULL,
  effective_from TEXT NOT NULL,
  effective_to TEXT
);

CREATE TABLE eligibility_record (
  eligibility_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  case_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  eligibility_status TEXT NOT NULL,
  description TEXT NOT NULL
);

CREATE TABLE decision (
  decision_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  target_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  decision_type TEXT NOT NULL,
  disposition TEXT NOT NULL,
  policy_clause_id TEXT
    REFERENCES policy_clause(policy_clause_id),

  decision_status TEXT NOT NULL DEFAULT 'draft',
  decided_at TEXT NOT NULL,
  effective_at TEXT,

  remedy_description TEXT,
  appeal_path_text TEXT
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

CREATE TABLE temporal_anchor (
  temporal_anchor_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  target_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  time_kind TEXT NOT NULL,
  start_time TEXT NOT NULL,

  CHECK (
    time_kind IN (
      'ASSERTION_TIME',
      'TRANSACTION_TIME',
      'FINDING_TIME',
      'DECISION_TIME',
      'EFFECTIVE_TIME'
    )
  )
);

CREATE TABLE projection_contract (
  projection_contract_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  audience_type TEXT NOT NULL,
  purpose_description TEXT NOT NULL,
  allowed_standing TEXT NOT NULL,
  excluded_content_classes TEXT NOT NULL,
  required_fields TEXT NOT NULL,
  contract_status TEXT NOT NULL DEFAULT 'active'
);

CREATE TABLE generated_output (
  output_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  projection_contract_id TEXT NOT NULL
    REFERENCES projection_contract(projection_contract_id),

  source_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  rendered_text TEXT NOT NULL,
  generated_at TEXT NOT NULL,
  output_status TEXT NOT NULL DEFAULT 'active'
);

CREATE TABLE output_content_class (
  output_id TEXT NOT NULL
    REFERENCES generated_output(output_id),

  content_class TEXT NOT NULL,

  PRIMARY KEY (output_id, content_class)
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

  relation_status TEXT NOT NULL DEFAULT 'active',
  generated_at TEXT NOT NULL
);

CREATE TABLE correction_supersession (
  supersession_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  prior_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  successor_resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  reason_text TEXT NOT NULL,
  effective_at TEXT NOT NULL,
  transition_status TEXT NOT NULL DEFAULT 'active'
);

CREATE TABLE transition_receipt (
  receipt_id TEXT PRIMARY KEY
    REFERENCES canonical_resource(resource_id),

  transition_type TEXT NOT NULL,
  profile_id TEXT,
  method_reference TEXT,
  started_at TEXT NOT NULL,
  completed_at TEXT,
  receipt_status TEXT NOT NULL,
  declared_loss TEXT
);

CREATE TABLE receipt_input (
  receipt_id TEXT NOT NULL
    REFERENCES transition_receipt(receipt_id),

  resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  PRIMARY KEY (receipt_id, resource_id)
);

CREATE TABLE receipt_output (
  receipt_id TEXT NOT NULL
    REFERENCES transition_receipt(receipt_id),

  resource_id TEXT NOT NULL
    REFERENCES canonical_resource(resource_id),

  PRIMARY KEY (receipt_id, resource_id)
);
```

***

## `src/db.py`
### SQLite Connection and Helpers

```python
from pathlib import Path
import sqlite3

ROOT = Path(__file__).resolve().parents [sciencedirect](https://www.sciencedirect.com/science/article/pii/S1560429226001034)
DB_PATH = ROOT / "db" / "demo.db"
SCHEMA_PATH = ROOT / "db" / "schema.sql"


def connect():
    conn = sqlite3.connect(DB_PATH)
    conn.row_factory = sqlite3.Row
    conn.execute("PRAGMA foreign_keys = ON")
    return conn


def reset_database():
    if DB_PATH.exists():
        DB_PATH.unlink()

    with connect() as conn:
        conn.executescript(SCHEMA_PATH.read_text())
```

***

## `src/ids.py`
### Stable ID Helpers

```python
from datetime import datetime, timezone
from hashlib import sha256
from uuid import uuid4


def now_iso():
    return datetime.now(timezone.utc).isoformat()


def content_hash(text: str) -> str:
    return "sha256:" + sha256(text.encode("utf-8")).hexdigest()


def new_id(prefix: str) -> str:
    return f"{prefix}:{uuid4().hex}"
```

For a production system, many IDs should be deterministic or externally governed. The starter kit uses UUID-derived IDs to keep local code simple.

***

## `src/register_source.py`
### Register Source Artifacts and Spans

```python
from ids import content_hash, now_iso, new_id


def add_resource(conn, resource_id, resource_type, status="active"):
    now = now_iso()
    conn.execute(
        """
        INSERT INTO canonical_resource (
          resource_id,
          resource_type,
          canonical_status,
          created_at,
          updated_at
        )
        VALUES (?, ?, ?, ?, ?)
        """,
        (resource_id, resource_type, status, now, now),
    )


def register_source(
    conn,
    artifact_type,
    source_system,
    content,
    source_locator=None,
    authored_at=None,
):
    artifact_id = new_id("source")
    add_resource(conn, artifact_id, "SourceArtifact")

    conn.execute(
        """
        INSERT INTO source_artifact (
          artifact_id,
          artifact_type,
          source_system,
          source_locator,
          content_hash,
          authored_at,
          received_at
        )
        VALUES (?, ?, ?, ?, ?, ?, ?)
        """,
        (
            artifact_id,
            artifact_type,
            source_system,
            source_locator,
            content_hash(content),
            authored_at,
            now_iso(),
        ),
    )
    return artifact_id


def add_span(conn, artifact_id, quoted_text, char_start=None, char_end=None):
    span_id = new_id("span")
    add_resource(conn, span_id, "SourceSpan")

    selector_kind = (
        "character_range"
        if char_start is not None and char_end is not None
        else "whole_artifact"
    )

    conn.execute(
        """
        INSERT INTO source_span (
          span_id,
          artifact_id,
          selector_kind,
          char_start,
          char_end,
          quoted_text
        )
        VALUES (?, ?, ?, ?, ?, ?)
        """,
        (
            span_id,
            artifact_id,
            selector_kind,
            char_start,
            char_end,
            quoted_text,
        ),
    )
    return span_id
```

***

## `src/compile_prose.py`
### Explicit Demo Compiler for Nested Claims

This is intentionally not an NLP engine. It shows the semantic shape that a production prose compiler must produce.

```python
from ids import new_id, now_iso
from register_source import add_resource


def create_synapse(
    conn,
    predicate,
    source_mode,
    stance=None,
    modality=None,
    status="active",
):
    synapse_id = new_id("synapse")
    add_resource(conn, synapse_id, "Synapse", status)

    conn.execute(
        """
        INSERT INTO synapse (
          synapse_id,
          predicate_id,
          source_mode,
          stance,
          modality,
          claim_status
        )
        VALUES (?, ?, ?, ?, ?, ?)
        """,
        (
            synapse_id,
            predicate,
            source_mode,
            stance,
            modality,
            status,
        ),
    )
    return synapse_id


def bind(conn, synapse_id, role_code, target_resource_id, ordinal=None):
    binding_id = new_id("binding")
    add_resource(conn, binding_id, "ParticipantBinding")

    conn.execute(
        """
        INSERT INTO participant_binding (
          binding_id,
          synapse_id,
          role_code,
          target_resource_id,
          ordinal
        )
        VALUES (?, ?, ?, ?, ?)
        """,
        (
            binding_id,
            synapse_id,
            role_code,
            target_resource_id,
            ordinal,
        ),
    )
    return binding_id


def attach_span(conn, synapse_id, span_id, basis_role="primary"):
    conn.execute(
        """
        INSERT INTO claim_source_basis (
          synapse_id,
          span_id,
          basis_role
        )
        VALUES (?, ?, ?)
        """,
        (synapse_id, span_id, basis_role),
    )


def create_entity(conn, entity_class_id, display_label):
    entity_id = new_id("entity")
    add_resource(conn, entity_id, "CanonicalEntity")

    conn.execute(
        """
        INSERT INTO canonical_entity (
          entity_id,
          entity_class_id,
          display_label
        )
        VALUES (?, ?, ?)
        """,
        (entity_id, entity_class_id, display_label),
    )
    return entity_id


def compile_technician_belief(conn, span_id, technician_id, component_id):
    failure = create_synapse(
        conn,
        predicate="FAIL",
        source_mode="embedded_content",
        modality="possible",
    )
    bind(conn, failure, "THEME", component_id)

    possible = create_synapse(
        conn,
        predicate="POSSIBLE",
        source_mode="embedded_content",
        modality="possible",
    )
    bind(conn, possible, "CONTENT", failure)

    belief = create_synapse(
        conn,
        predicate="BELIEVE",
        source_mode="directly_expressed",
        stance="reported",
    )
    bind(conn, belief, "EXPERIENCER", technician_id)
    bind(conn, belief, "CONTENT", possible)
    attach_span(conn, belief, span_id)

    return {
        "belief": belief,
        "possible": possible,
        "failure": failure,
    }


def compile_technician_observation(conn, span_id, technician_id, component_id, scorch_mark_id):
    observation = create_synapse(
        conn,
        predicate="OBSERVE",
        source_mode="directly_expressed",
        stance="reported",
    )
    bind(conn, observation, "AGENT", technician_id)
    bind(conn, observation, "THEME", component_id)
    bind(conn, observation, "ATTRIBUTE", scorch_mark_id)
    attach_span(conn, observation, span_id)
    return observation
```

***

## `src/compile_structured.py`
### Compile a Laboratory Record Into a Measurement Claim

```python
from ids import new_id, now_iso
from compile_prose import create_synapse, bind
from register_source import add_resource


def compile_lab_measurement(
    conn,
    lab_record_artifact_id,
    technician_id,
    component_id,
    resistance_attribute_id,
    resistance_value_id,
    recorded_at,
):
    measurement = create_synapse(
        conn,
        predicate="MEASURE",
        source_mode="structured_record",
        stance="measured",
    )

    bind(conn, measurement, "AGENT", technician_id)
    bind(conn, measurement, "THEME", component_id)
    bind(conn, measurement, "ATTRIBUTE", resistance_attribute_id)
    bind(conn, measurement, "VALUE", resistance_value_id)

    temporal_id = new_id("time")
    add_resource(conn, temporal_id, "TemporalAnchor")

    conn.execute(
        """
        INSERT INTO temporal_anchor (
          temporal_anchor_id,
          target_resource_id,
          time_kind,
          start_time
        )
        VALUES (?, ?, ?, ?)
        """,
        (
            temporal_id,
            measurement,
            "TRANSACTION_TIME",
            recorded_at,
        ),
    )

    receipt_id = new_id("receipt")
    add_resource(conn, receipt_id, "TransitionReceipt")

    now = now_iso()
    conn.execute(
        """
        INSERT INTO transition_receipt (
          receipt_id,
          transition_type,
          profile_id,
          method_reference,
          started_at,
          completed_at,
          receipt_status,
          declared_loss
        )
        VALUES (?, ?, ?, ?, ?, ?, ?, ?)
        """,
        (
            receipt_id,
            "COMPILE_STRUCTURED_RECORD",
            "WarrantyClaimsProfile-v1",
            "LabRecordSchema-v1",
            now,
            now,
            "succeeded",
            "none",
        ),
    )

    conn.execute(
        "INSERT INTO receipt_input (receipt_id, resource_id) VALUES (?, ?)",
        (receipt_id, lab_record_artifact_id),
    )

    conn.execute(
        "INSERT INTO receipt_output (receipt_id, resource_id) VALUES (?, ?)",
        (receipt_id, measurement),
    )

    return measurement, receipt_id
```

A production implementation would preserve field-level lineage. This starter kit preserves the structured record as the source artifact and creates a compilation receipt.

***

## `src/add_evidence.py`
### Create Evidence and Typed Links

```python
from ids import new_id, now_iso
from register_source import add_resource


def create_evidence(conn, kind, source_resource_id, description, observed_at=None):
    evidence_id = new_id("evidence")
    add_resource(conn, evidence_id, "EvidenceItem")

    conn.execute(
        """
        INSERT INTO evidence_item (
          evidence_id,
          evidence_kind,
          source_resource_id,
          observed_at,
          recorded_at,
          description
        )
        VALUES (?, ?, ?, ?, ?, ?)
        """,
        (
            evidence_id,
            kind,
            source_resource_id,
            observed_at,
            now_iso(),
            description,
        ),
    )
    return evidence_id


def link(conn, source_resource_id, target_resource_id, link_type):
    link_id = new_id("link")
    add_resource(conn, link_id, "TypedLink")

    conn.execute(
        """
        INSERT INTO typed_link (
          link_id,
          source_resource_id,
          target_resource_id,
          link_type
        )
        VALUES (?, ?, ?, ?)
        """,
        (
            link_id,
            source_resource_id,
            target_resource_id,
            link_type,
        ),
    )
    return link_id
```

***

## `src/create_finding.py`
### Create an Accepted Finding Only With Evidence and Authority

```python
from ids import new_id, now_iso
from register_source import add_resource


def create_finding(
    conn,
    case_id,
    conclusion_text,
    qualifier_text,
    evidence_ids,
    authority_grant_id,
):
    finding_id = new_id("finding")
    add_resource(conn, finding_id, "Finding", "accepted")

    accepted_at = now_iso()

    conn.execute(
        """
        INSERT INTO finding (
          finding_id,
          case_resource_id,
          conclusion_text,
          finding_status,
          profile_id,
          accepted_at,
          qualifier_text
        )
        VALUES (?, ?, ?, ?, ?, ?, ?)
        """,
        (
            finding_id,
            case_id,
            conclusion_text,
            "accepted",
            "WarrantyClaimsProfile-v1",
            accepted_at,
            qualifier_text,
        ),
    )

    for evidence_id in evidence_ids:
        conn.execute(
            """
            INSERT INTO finding_basis (
              finding_id,
              resource_id,
              basis_type
            )
            VALUES (?, ?, ?)
            """,
            (
                finding_id,
                evidence_id,
                "evidence",
            ),
        )

    conn.execute(
        """
        INSERT INTO finding_authority (
          finding_id,
          authority_grant_id
        )
        VALUES (?, ?)
        """,
        (finding_id, authority_grant_id),
    )

    receipt_id = new_id("receipt")
    add_resource(conn, receipt_id, "TransitionReceipt")

    conn.execute(
        """
        INSERT INTO transition_receipt (
          receipt_id,
          transition_type,
          profile_id,
          method_reference,
          started_at,
          completed_at,
          receipt_status,
          declared_loss
        )
        VALUES (?, ?, ?, ?, ?, ?, ?, ?)
        """,
        (
            receipt_id,
            "CREATE_FINDING",
            "WarrantyClaimsProfile-v1",
            "QualityProcedure-Q17",
            accepted_at,
            accepted_at,
            "succeeded",
            "none",
        ),
    )

    for evidence_id in evidence_ids:
        conn.execute(
            "INSERT INTO receipt_input (receipt_id, resource_id) VALUES (?, ?)",
            (receipt_id, evidence_id),
        )

    conn.execute(
        "INSERT INTO receipt_input (receipt_id, resource_id) VALUES (?, ?)",
        (receipt_id, authority_grant_id),
    )

    conn.execute(
        "INSERT INTO receipt_output (receipt_id, resource_id) VALUES (?, ?)",
        (receipt_id, finding_id),
    )

    return finding_id, receipt_id
```

***

## `src/issue_decision.py`
### Issue a Refund Decision Only With Policy, Finding, Eligibility, and Authority

```python
from datetime import datetime, timezone
from ids import new_id, now_iso
from register_source import add_resource


def authority_is_valid(conn, authority_grant_id, action, amount, decided_at):
    row = conn.execute(
        """
        SELECT
          permitted_action,
          effective_from,
          effective_to,
          authority_status,
          scope_description
        FROM authority_grant
        WHERE authority_grant_id = ?
        """,
        (authority_grant_id,),
    ).fetchone()

    if row is None:
        return False, "authority grant not found"

    if row["authority_status"] != "active":
        return False, "authority grant not active"

    if row["permitted_action"] != action:
        return False, "authority action mismatch"

    if decided_at < row["effective_from"]:
        return False, "authority not yet effective"

    if row["effective_to"] and decided_at > row["effective_to"]:
        return False, "authority expired"

    if amount >= 5000:
        return False, "amount exceeds starter-kit authority threshold"

    return True, "valid"


def issue_refund_decision(
    conn,
    case_id,
    finding_id,
    eligibility_id,
    policy_clause_id,
    authority_grant_id,
    amount,
):
    decided_at = now_iso()

    valid, message = authority_is_valid(
        conn,
        authority_grant_id,
        "APPROVE_REFUND",
        amount,
        decided_at,
    )

    if not valid:
        raise ValueError(message)

    finding = conn.execute(
        """
        SELECT finding_status
        FROM finding
        WHERE finding_id = ?
        """,
        (finding_id,),
    ).fetchone()

    if finding is None or finding["finding_status"] != "accepted":
        raise ValueError("accepted finding required")

    eligibility = conn.execute(
        """
        SELECT eligibility_status
        FROM eligibility_record
        WHERE eligibility_id = ?
        """,
        (eligibility_id,),
    ).fetchone()

    if eligibility is None or eligibility["eligibility_status"] != "eligible":
        raise ValueError("eligible case required")

    decision_id = new_id("decision")
    add_resource(conn, decision_id, "Decision", "issued")

    remedy = f"Refund ${amount:.2f} to original payment method"

    conn.execute(
        """
        INSERT INTO decision (
          decision_id,
          target_resource_id,
          decision_type,
          disposition,
          policy_clause_id,
          decision_status,
          decided_at,
          effective_at,
          remedy_description,
          appeal_path_text
        )
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """,
        (
            decision_id,
            case_id,
            "APPROVE_REFUND",
            "approved",
            policy_clause_id,
            "issued",
            decided_at,
            decided_at,
            remedy,
            "Request review within 30 days.",
        ),
    )

    for basis_id, basis_type in [
        (finding_id, "finding"),
        (eligibility_id, "eligibility"),
        (policy_clause_id, "policy"),
    ]:
        conn.execute(
            """
            INSERT INTO decision_basis (
              decision_id,
              resource_id,
              basis_type
            )
            VALUES (?, ?, ?)
            """,
            (decision_id, basis_id, basis_type),
        )

    conn.execute(
        """
        INSERT INTO decision_authority (
          decision_id,
          authority_grant_id
        )
        VALUES (?, ?)
        """,
        (decision_id, authority_grant_id),
    )

    receipt_id = new_id("receipt")
    add_resource(conn, receipt_id, "TransitionReceipt")

    conn.execute(
        """
        INSERT INTO transition_receipt (
          receipt_id,
          transition_type,
          profile_id,
          method_reference,
          started_at,
          completed_at,
          receipt_status,
          declared_loss
        )
        VALUES (?, ?, ?, ?, ?, ?, ?, ?)
        """,
        (
            receipt_id,
            "ISSUE_DECISION",
            "WarrantyClaimsProfile-v1",
            "WarrantyPolicy-3.0-Clause-4.2",
            decided_at,
            decided_at,
            "succeeded",
            "none",
        ),
    )

    for resource_id in [
        finding_id,
        eligibility_id,
        policy_clause_id,
        authority_grant_id,
    ]:
        conn.execute(
            "INSERT INTO receipt_input (receipt_id, resource_id) VALUES (?, ?)",
            (receipt_id, resource_id),
        )

    conn.execute(
        "INSERT INTO receipt_output (receipt_id, resource_id) VALUES (?, ?)",
        (receipt_id, decision_id),
    )

    return decision_id, receipt_id
```

***

## `src/generate_projection.py`
### Create a Traceable Graph-Style Convenience Relation

The starter kit stores projected relations in SQLite. A production adapter can write the same records to a property graph.

```python
from ids import new_id, now_iso
from register_source import add_resource


def project_accepted_cause(
    conn,
    damage_id,
    manufacturing_defect_concept_id,
    finding_id,
):
    relation_id = new_id("projection-relation")
    add_resource(conn, relation_id, "ProjectedRelation")

    conn.execute(
        """
        INSERT INTO projected_relation (
          projected_relation_id,
          projection_id,
          source_resource_id,
          target_resource_id,
          relation_type,
          basis_resource_id,
          relation_status,
          generated_at
        )
        VALUES (?, ?, ?, ?, ?, ?, ?, ?)
        """,
        (
            relation_id,
            "ClaimsGraph-v1",
            damage_id,
            manufacturing_defect_concept_id,
            "HAS_ACCEPTED_CAUSE",
            finding_id,
            "active",
            now_iso(),
        ),
    )

    return relation_id
```

The projected relation is not:

```text
Damage ──CAUSED_BY──► Manufacturing Defect
```

It is:

```text
Damage ──HAS_ACCEPTED_CAUSE──► Manufacturing Defect
```

This preserves the fact that the edge reflects a governed Finding.

***

## `src/render_customer_output.py`
### Controlled Qualified Rehydration

```python
from ids import new_id, now_iso
from register_source import add_resource


CUSTOMER_CONTRACT = "contract:customer-refund:v1"


def render_customer_refund_explanation(conn, decision_id, finding_id):
    decision = conn.execute(
        """
        SELECT
          d.decision_status,
          d.disposition,
          d.remedy_description,
          d.appeal_path_text,
          p.clause_code
        FROM decision d
        JOIN policy_clause p
          ON p.policy_clause_id = d.policy_clause_id
        WHERE d.decision_id = ?
        """,
        (decision_id,),
    ).fetchone()

    finding = conn.execute(
        """
        SELECT
          finding_status,
          conclusion_text,
          qualifier_text
        FROM finding
        WHERE finding_id = ?
        """,
        (finding_id,),
    ).fetchone()

    if decision is None or decision["decision_status"] != "issued":
        raise ValueError("issued decision required for customer output")

    if finding is None or finding["finding_status"] != "accepted":
        raise ValueError("accepted finding required for customer output")

    text = (
        f"Your refund was {decision['disposition']} under warranty "
        f"clause {decision['clause_code']}. "
        f"After review, {finding['conclusion_text'].lower()} "
        f"{decision['remedy_description']}. "
        f"{decision['appeal_path_text']}"
    )

    output_id = new_id("output")
    add_resource(conn, output_id, "GeneratedOutput")

    conn.execute(
        """
        INSERT INTO generated_output (
          output_id,
          projection_contract_id,
          source_resource_id,
          rendered_text,
          generated_at
        )
        VALUES (?, ?, ?, ?, ?)
        """,
        (
            output_id,
            CUSTOMER_CONTRACT,
            decision_id,
            text,
            now_iso(),
        ),
    )

    conn.execute(
        """
        INSERT INTO output_content_class (
          output_id,
          content_class
        )
        VALUES (?, ?)
        """,
        (output_id, "customer_safe_decision_explanation"),
    )

    return output_id, text
```

This first renderer is deterministic. An LLM renderer can be added later, but it must consume the same structured inputs and pass the same semantic validators.

***

## `src/rehydrate.py`
### Follow the Answer Back to Its Basis

```python
def rehydrate_decision(conn, decision_id):
    decision = conn.execute(
        """
        SELECT
          d.decision_id,
          d.decision_type,
          d.disposition,
          d.remedy_description,
          d.decided_at,
          d.effective_at,
          d.appeal_path_text,
          p.policy_version,
          p.clause_code,
          p.clause_text
        FROM decision d
        JOIN policy_clause p
          ON p.policy_clause_id = d.policy_clause_id
        WHERE d.decision_id = ?
        """,
        (decision_id,),
    ).fetchone()

    bases = conn.execute(
        """
        SELECT
          db.basis_type,
          db.resource_id,
          cr.resource_type
        FROM decision_basis db
        JOIN canonical_resource cr
          ON cr.resource_id = db.resource_id
        WHERE db.decision_id = ?
        ORDER BY db.basis_type
        """,
        (decision_id,),
    ).fetchall()

    authority = conn.execute(
        """
        SELECT
          ag.authority_grant_id,
          ce.display_label,
          ag.permitted_action,
          ag.scope_description,
          ag.effective_from,
          ag.effective_to
        FROM decision_authority da
        JOIN authority_grant ag
          ON ag.authority_grant_id = da.authority_grant_id
        JOIN canonical_entity ce
          ON ce.entity_id = ag.actor_entity_id
        WHERE da.decision_id = ?
        """,
        (decision_id,),
    ).fetchone()

    receipts = conn.execute(
        """
        SELECT
          tr.receipt_id,
          tr.transition_type,
          tr.method_reference,
          tr.receipt_status,
          tr.completed_at
        FROM receipt_output ro
        JOIN transition_receipt tr
          ON tr.receipt_id = ro.receipt_id
        WHERE ro.resource_id = ?
        """,
        (decision_id,),
    ).fetchall()

    return {
        "decision": dict(decision) if decision else None,
        "basis": [dict(row) for row in bases],
        "authority": dict(authority) if authority else None,
        "receipts": [dict(row) for row in receipts],
    }
```

Expected rehydration path:

```text
Customer output
→ Decision D-11
→ Finding F-88
→ Evidence items
→ Source claims
→ Source spans / structured record
→ Authority
→ Policy
→ Transition receipts
```

***

## `guards/01_source_basis_required.sql`
### No Source-Derived Claim Without Recoverable Basis

```sql
SELECT
  s.synapse_id,
  s.source_mode
FROM synapse s
LEFT JOIN claim_source_basis csb
  ON csb.synapse_id = s.synapse_id
WHERE s.source_mode IN (
  'directly_expressed',
  'embedded_content'
)
AND s.source_mode <> 'embedded_content'
AND csb.synapse_id IS NULL;
```

Expected for valid fixture:

```text
0 rows
```

A structured-record implementation would extend this guard to require field lineage or a compiler receipt for `structured_record` claims.

***

## `guards/02_no_silent_promotion.sql`
### No Reported or Embedded Claim as Direct Fact

```sql
SELECT
  inner_claim.synapse_id
FROM synapse outer_claim
JOIN participant_binding content_binding
  ON content_binding.synapse_id = outer_claim.synapse_id
 AND content_binding.role_code = 'CONTENT'
JOIN synapse inner_claim
  ON inner_claim.synapse_id = content_binding.target_resource_id
WHERE outer_claim.predicate_id IN (
  'BELIEVE',
  'REPORT',
  'DENY',
  'ASSESS'
)
AND inner_claim.claim_status = 'accepted'
AND NOT EXISTS (
  SELECT 1
  FROM finding_basis fb
  WHERE fb.resource_id = inner_claim.synapse_id
);
```

Expected for valid fixture:

```text
0 rows
```

***

## `guards/03_finding_requires_authority.sql`
### No Accepted Finding Without Evidence and Authority

```sql
SELECT
  f.finding_id
FROM finding f
LEFT JOIN finding_authority fa
  ON fa.finding_id = f.finding_id
LEFT JOIN finding_basis fb
  ON fb.finding_id = f.finding_id
WHERE f.finding_status = 'accepted'
GROUP BY f.finding_id
HAVING
  f.accepted_at IS NULL
  OR COUNT(fa.authority_grant_id) = 0
  OR COUNT(fb.resource_id) = 0;
```

Expected for valid fixture:

```text
0 rows
```

***

## `guards/04_decision_requires_policy_authority_basis.sql`
### No Issued Decision Without Its Required Basis

```sql
SELECT
  d.decision_id
FROM decision d
LEFT JOIN decision_authority da
  ON da.decision_id = d.decision_id
LEFT JOIN decision_basis db
  ON db.decision_id = d.decision_id
WHERE d.decision_status = 'issued'
GROUP BY d.decision_id
HAVING
  d.policy_clause_id IS NULL
  OR d.decided_at IS NULL
  OR d.remedy_description IS NULL
  OR COUNT(da.authority_grant_id) = 0
  OR COUNT(db.resource_id) = 0;
```

Expected for valid fixture:

```text
0 rows
```

***

## `guards/05_no_future_evidence.sql`
### No Future Evidence in a Past Decision

```sql
SELECT
  d.decision_id,
  db.resource_id AS basis_resource_id,
  ta.start_time AS basis_time,
  d.decided_at
FROM decision d
JOIN decision_basis db
  ON db.decision_id = d.decision_id
JOIN temporal_anchor ta
  ON ta.target_resource_id = db.resource_id
 AND ta.time_kind IN (
   'TRANSACTION_TIME',
   'FINDING_TIME'
 )
WHERE ta.start_time > d.decided_at;
```

Expected for valid fixture:

```text
0 rows
```

***

## `guards/06_no_restricted_output.sql`
### No Restricted Material in Customer Output

```sql
SELECT
  go.output_id,
  occ.content_class
FROM generated_output go
JOIN output_content_class occ
  ON occ.output_id = go.output_id
WHERE go.projection_contract_id = 'contract:customer-refund:v1'
AND occ.content_class IN (
  'internal_reviewer_note',
  'third_party_personal_data',
  'candidate_identity',
  'draft_assessment',
  'security_metadata'
);
```

Expected for valid fixture:

```text
0 rows
```

***

## `guards/07_no_stale_projection.sql`
### No Active Projected Relation Based on Superseded Material

```sql
SELECT
  pr.projected_relation_id,
  pr.basis_resource_id,
  cs.successor_resource_id
FROM projected_relation pr
JOIN correction_supersession cs
  ON cs.prior_resource_id = pr.basis_resource_id
WHERE pr.relation_status = 'active'
AND cs.transition_status = 'active';
```

Expected for valid fixture:

```text
0 rows
```

***

## `src/run_demo.py`
### Construct the Valid Warranty Path

```python
from pathlib import Path
import json

from db import connect, reset_database
from ids import new_id, now_iso
from register_source import add_resource, register_source, add_span
from compile_prose import (
    create_entity,
    compile_technician_belief,
    compile_technician_observation,
)
from compile_structured import compile_lab_measurement
from add_evidence import create_evidence, link
from create_finding import create_finding
from issue_decision import issue_refund_decision
from generate_projection import project_accepted_cause
from render_customer_output import render_customer_refund_explanation
from rehydrate import rehydrate_decision


ROOT = Path(__file__).resolve().parents [sciencedirect](https://www.sciencedirect.com/science/article/pii/S1560429226001034)
DATA = ROOT / "data" / "warranty_case"


def create_simple_resource(conn, resource_type, status="active"):
    resource_id = new_id(resource_type.lower())
    add_resource(conn, resource_id, resource_type, status)
    return resource_id


def main():
    reset_database()

    with connect() as conn:
        case_id = create_simple_resource(conn, "WarrantyCase")

        customer_id = create_entity(conn, "Person", "Customer")
        technician_id = create_entity(conn, "Technician", "Technician 9")
        reviewer_id = create_entity(conn, "QualityReviewer", "Quality Reviewer")
        rao_id = create_entity(conn, "Person", "A. Rao")

        component_id = create_simple_resource(conn, "ProductComponent")
        scorch_mark_id = create_simple_resource(conn, "ObservedAttribute")
        resistance_attribute_id = create_simple_resource(conn, "MeasuredAttribute")
        resistance_value_id = create_simple_resource(conn, "MeasurementValue")
        damage_id = create_simple_resource(conn, "Damage")
        defect_concept_id = create_simple_resource(conn, "Concept")

        customer_text = (DATA / "customer_email.md").read_text()
        tech_text = (DATA / "technician_report.md").read_text()
        engineering_text = (DATA / "engineering_note.md").read_text()
        policy_text = (DATA / "warranty_policy.md").read_text()
        authority_text = (DATA / "authority_grant.md").read_text()

        customer_artifact = register_source(
            conn,
            "email",
            "customer-portal",
            customer_text,
            "customer_email.md",
            "2026-04-05T10:12:00-05:00",
        )

        tech_artifact = register_source(
            conn,
            "report",
            "technician-system",
            tech_text,
            "technician_report.md",
            "2026-04-07T16:30:00-05:00",
        )

        lab_artifact = register_source(
            conn,
            "structured_record",
            "laboratory-system",
            (DATA / "laboratory_record.json").read_text(),
            "laboratory_record.json",
            "2026-04-14T09:08:00-05:00",
        )

        engineering_artifact = register_source(
            conn,
            "note",
            "engineering-system",
            engineering_text,
            "engineering_note.md",
            "2026-04-16T14:20:00-05:00",
        )

        policy_artifact = register_source(
            conn,
            "policy",
            "policy-repository",
            policy_text,
            "warranty_policy.md",
            "2026-01-01T00:00:00-05:00",
        )

        authority_artifact = register_source(
            conn,
            "authority_grant",
            "authority-repository",
            authority_text,
            "authority_grant.md",
            "2026-01-01T00:00:00-05:00",
        )

        observation_span = add_span(
            conn,
            tech_artifact,
            "Scorch marks were observed near the heating element.",
        )

        belief_span = add_span(
            conn,
            tech_artifact,
            "The technician believes the heating element may have failed before delivery.",
        )

        observation_claim = compile_technician_observation(
            conn,
            observation_span,
            technician_id,
            component_id,
            scorch_mark_id,
        )

        belief_claims = compile_technician_belief(
            conn,
            belief_span,
            technician_id,
            component_id,
        )

        measurement_claim, measurement_receipt = compile_lab_measurement(
            conn,
            lab_artifact,
            technician_id,
            component_id,
            resistance_attribute_id,
            resistance_value_id,
            "2026-04-14T09:08:00-05:00",
        )

        engineering_span = add_span(
            conn,
            engineering_artifact,
            engineering_text.strip(),
        )

        engineering_claim = create_simple_resource(conn, "Synapse")
        conn.execute(
            """
            INSERT INTO synapse (
              synapse_id,
              predicate_id,
              source_mode,
              stance,
              modality,
              claim_status
            )
            VALUES (?, ?, ?, ?, ?, ?)
            """,
            (
                engineering_claim,
                "ASSESS",
                "directly_expressed",
                "reported",
                "possible",
                "active",
            ),
        )

        conn.execute(
            """
            INSERT INTO claim_source_basis (
              synapse_id,
              span_id,
              basis_role
            )
            VALUES (?, ?, ?)
            """,
            (engineering_claim, engineering_span, "primary"),
        )

        e_observation = create_evidence(
            conn,
            "DIRECT_OBSERVATION",
            observation_claim,
            "Technician observed scorch marks near heating element.",
            "2026-04-07T16:30:00-05:00",
        )

        e_measurement = create_evidence(
            conn,
            "MEASUREMENT",
            measurement_claim,
            "Laboratory measured winding resistance at 0.4 ohm.",
            "2026-04-14T09:08:00-05:00",
        )

        e_engineering = create_evidence(
            conn,
            "EXPERT_ASSESSMENT",
            engineering_claim,
            "Engineering noted that water exposure cannot be excluded.",
            "2026-04-16T14:20:00-05:00",
        )

        authority_id = create_simple_resource(conn, "AuthorityGrant")
        conn.execute(
            """
            INSERT INTO authority_grant (
              authority_grant_id,
              actor_entity_id,
              permitted_action,
              scope_description,
              effective_from,
              effective_to,
              authority_status
            )
            VALUES (?, ?, ?, ?, ?, ?, ?)
            """,
            (
                authority_id,
                reviewer_id,
                "ACCEPT_FINDING",
                "Consumer appliance warranty quality findings",
                "2026-01-01T00:00:00-05:00",
                "2026-12-31T23:59:59-05:00",
                "active",
            ),
        )

        finding_id, finding_receipt = create_finding(
            conn,
            case_id,
            "Available evidence supported a likely manufacturing defect.",
            "External water exposure remained a possible contributing factor.",
            [e_observation, e_measurement, e_engineering],
            authority_id,
        )

        link(conn, e_observation, finding_id, "SUPPORTS")
        link(conn, e_measurement, finding_id, "SUPPORTS")
        link(conn, e_engineering, finding_id, "QUALIFIES")

        policy_clause_id = create_simple_resource(conn, "PolicyClause")
        conn.execute(
            """
            INSERT INTO policy_clause (
              policy_clause_id,
              policy_version,
              clause_code,
              clause_text,
              effective_from
            )
            VALUES (?, ?, ?, ?, ?)
            """,
            (
                policy_clause_id,
                "3.0",
                "4.2",
                "A refund may be approved when an authorized reviewer finds that a manufacturing defect is likely and eligibility conditions are met.",
                "2026-01-01T00:00:00-05:00",
            ),
        )

        eligibility_id = create_simple_resource(conn, "EligibilityRecord")
        conn.execute(
            """
            INSERT INTO eligibility_record (
              eligibility_id,
              case_resource_id,
              eligibility_status,
              description
            )
            VALUES (?, ?, ?, ?)
            """,
            (
                eligibility_id,
                case_id,
                "eligible",
                "Product is within warranty period and required records are complete.",
            ),
        )

        refund_authority_id = create_simple_resource(conn, "AuthorityGrant")
        conn.execute(
            """
            INSERT INTO authority_grant (
              authority_grant_id,
              actor_entity_id,
              permitted_action,
              scope_description,
              effective_from,
              effective_to,
              authority_status
            )
            VALUES (?, ?, ?, ?, ?, ?, ?)
            """,
            (
                refund_authority_id,
                rao_id,
                "APPROVE_REFUND",
                "Consumer appliance warranty refunds under $5,000.",
                "2026-01-01T00:00:00-05:00",
                "2026-12-31T23:59:59-05:00",
                "active",
            ),
        )

        decision_id, decision_receipt = issue_refund_decision(
            conn,
            case_id,
            finding_id,
            eligibility_id,
            policy_clause_id,
            refund_authority_id,
            249.99,
        )

        contract_id = "contract:customer-refund:v1"
        add_resource(conn, contract_id, "ProjectionContract")
        conn.execute(
            """
            INSERT INTO projection_contract (
              projection_contract_id,
              audience_type,
              purpose_description,
              allowed_standing,
              excluded_content_classes,
              required_fields
            )
            VALUES (?, ?, ?, ?, ?, ?)
            """,
            (
                contract_id,
                "customer",
                "Explain issued refund decision.",
                "issued_decision,accepted_finding",
                "internal_reviewer_note,third_party_personal_data,candidate_identity,draft_assessment",
                "disposition,remedy,policy_basis,appeal_path",
            ),
        )

        projection_id = project_accepted_cause(
            conn,
            damage_id,
            defect_concept_id,
            finding_id,
        )

        output_id, text = render_customer_refund_explanation(
            conn,
            decision_id,
            finding_id,
        )

        conn.commit()

        print("\nCUSTOMER OUTPUT\n")
        print(text)

        print("\nREHYDRATION\n")
        print(json.dumps(rehydrate_decision(conn, decision_id), indent=2))

        print("\nKEY IDS\n")
        print(
            json.dumps(
                {
                    "case": case_id,
                    "finding": finding_id,
                    "decision": decision_id,
                    "output": output_id,
                    "projected_relation": projection_id,
                    "finding_receipt": finding_receipt,
                    "decision_receipt": decision_receipt,
                },
                indent=2,
            )
        )


if __name__ == "__main__":
    main()
```

***

## Valid Test
### `tests/test_valid_path.py`

```python
from pathlib import Path
import sqlite3

from src.run_demo import main
from src.db import connect

ROOT = Path(__file__).resolve().parents [sciencedirect](https://www.sciencedirect.com/science/article/pii/S1560429226001034)
GUARDS = ROOT / "guards"


def run_guard(conn, filename):
    sql = (GUARDS / filename).read_text()
    return conn.execute(sql).fetchall()


def test_valid_demo_path_passes_all_blocking_guards():
    main()

    with connect() as conn:
        guard_files = [
            "01_source_basis_required.sql",
            "02_no_silent_promotion.sql",
            "03_finding_requires_authority.sql",
            "04_decision_requires_policy_authority_basis.sql",
            "05_no_future_evidence.sql",
            "06_no_restricted_output.sql",
            "07_no_stale_projection.sql",
        ]

        for filename in guard_files:
            rows = run_guard(conn, filename)
            assert rows == [], f"{filename} returned violations: {rows}"
```

***

## Invalid Fixtures
### Every Guard Must Demonstrably Fail

A semantic guard is not complete until an invalid fixture proves it can fire.

### Fixture A — Reported claim promoted to direct fact

```text
Given:
  “The contractor believes flood caused the damage.”

Invalid mutation:
  Mark the nested CAUSE claim as accepted without a Finding.

Expected:
  02_no_silent_promotion.sql returns the nested claim.
```

Example test:

```python
def test_reported_claim_cannot_be_promoted():
    main()

    with connect() as conn:
        row = conn.execute(
            """
            SELECT synapse_id
            FROM synapse
            WHERE predicate_id = 'FAIL'
              AND source_mode = 'embedded_content'
            LIMIT 1
            """
        ).fetchone()

        conn.execute(
            """
            UPDATE synapse
            SET claim_status = 'accepted'
            WHERE synapse_id = ?
            """,
            (row["synapse_id"],),
        )
        conn.commit()

        violations = conn.execute(
            (GUARDS / "02_no_silent_promotion.sql").read_text()
        ).fetchall()

        assert len(violations) > 0
```

### Fixture B — Finding without authority

```text
Given:
  Accepted Finding.

Invalid mutation:
  Delete FindingAuthority record.

Expected:
  03_finding_requires_authority.sql returns Finding ID.
```

### Fixture C — Decision without policy

```text
Given:
  Issued refund Decision.

Invalid mutation:
  Set policy_clause_id = NULL.

Expected:
  04_decision_requires_policy_authority_basis.sql returns Decision ID.
```

### Fixture D — Future evidence in past Decision

```text
Given:
  Decision dated April 13.

Invalid mutation:
  Attach laboratory evidence received April 14 as Decision basis.

Expected:
  05_no_future_evidence.sql returns Decision and late basis.
```

### Fixture E — Restricted customer output

```text
Given:
  Customer explanation.

Invalid mutation:
  Add output content class:
  internal_reviewer_note.

Expected:
  06_no_restricted_output.sql returns output ID.
```

### Fixture F — Stale projected edge

```text
Given:
  Active projected relation based on Finding F-88.

Invalid mutation:
  Supersede F-88 with F-99 without invalidating the projection.

Expected:
  07_no_stale_projection.sql returns projected relation ID.
```

***

## Expected Demo Output

```text
CUSTOMER OUTPUT

Your refund was approved under warranty clause 4.2.
After review, available evidence supported a likely manufacturing defect.
Refund $249.99 to original payment method.
Request review within 30 days.
```

The exact wording can vary, but the output must preserve:

```text
Decision:
  approved.

Policy:
  clause 4.2.

Finding:
  likely manufacturing defect.

Remedy:
  refund amount and method.

Appeal:
  review path.
```

It must not claim:

```text
The defect definitely caused the failure.

Water exposure did not occur.

J. Morgan approved the refund.

An internal engineer determined fault.

The source record proves the outcome.
```

***

## Graph Projection Adapter
### Optional Neo4j-Style Export

The canonical system can export projected relations to any property graph.

Example export object:

```json
{
  "source_node": {
    "id": "damage:42",
    "label": "Damage"
  },
  "relationship": {
    "type": "HAS_ACCEPTED_CAUSE",
    "projection_id": "ClaimsGraph-v1",
    "basis_resource_id": "finding:wc-44:001",
    "relation_status": "active"
  },
  "target_node": {
    "id": "concept:manufacturing-defect",
    "label": "ManufacturingDefect"
  }
}
```

Example Cypher:

```cypher
MERGE (d:Damage {id: $source_node.id})
MERGE (c:Concept {id: $target_node.id})
MERGE (d)-[r:HAS_ACCEPTED_CAUSE {
  projectedRelationId: $relationship.projected_relation_id
}]->(c)
SET r.projectionId = $relationship.projection_id,
    r.basisResourceId = $relationship.basis_resource_id,
    r.status = $relationship.relation_status;
```

The graph edge remains a **projection**, not the only representation of the causal assessment.

***

## LLM Adapter
### Optional Qualified Rendering Layer

Replace the deterministic renderer only after the canonical path and guards work.

### LLM input

```json
{
  "decision": {
    "standing": "issued_decision",
    "disposition": "approved",
    "policy_clause": "4.2",
    "remedy": "Refund $249.99 to original payment method",
    "appeal_path": "Request review within 30 days."
  },
  "finding": {
    "standing": "accepted_finding",
    "customer_safe_conclusion": "the available evidence supported a likely manufacturing defect",
    "required_qualifiers": ["likely"]
  },
  "prohibited_claims": [
    "The product definitely had a manufacturing defect.",
    "Water exposure did not occur.",
    "Internal reviewer notes.",
    "Candidate identity information."
  ],
  "required_fields": [
    "decision",
    "policy",
    "reason",
    "remedy",
    "appeal_path"
  ]
}
```

### Required LLM output

```json
{
  "answer_text": "Your refund of $249.99 was approved under warranty clause 4.2. After review, the available evidence supported a likely manufacturing defect. You may request a review within 30 days.",
  "assertions": [
    {
      "standing": "issued_decision",
      "basis": ["decision:wc-44:001"]
    },
    {
      "standing": "accepted_finding",
      "basis": ["finding:wc-44:001"],
      "qualifier": "likely"
    }
  ]
}
```

### Post-generation checks

```text
Does output include “likely”?

Does output claim only issued Decision and accepted Finding content?

Does output omit restricted classes?

Does output include remedy and appeal path?

Does every assertion cite permitted canonical basis?

Does output rehydrate to Decision and Finding?
```

If any check fails:

```text
Reject the model output.

Fall back to deterministic template.

Record failed rendering receipt and guard result.
```

***

## Production Hardening Path

The starter kit becomes production-ready through staged replacement, not semantic redesign.

| Starter component | Production upgrade |
|---|---|
| SQLite | PostgreSQL, distributed relational store, or governed hybrid canonical layer |
| Plain-text source storage | Object storage with versioning, retention policy, encryption, access controls |
| Demo compiler | Profile-driven parser, extraction models, human review queue |
| Simple authority string scope | Structured scope rules, organizational delegation graph, revocation workflow |
| SQLite guards | CI service, database constraints, application validators, SHACL/graph checks where relevant |
| Deterministic renderer | Contract-bound LLM renderer plus semantic validation |
| Local fixture tests | Versioned fixture repository, release gating, adversarial evaluation |
| Manual IDs | Canonical ID registry and namespace governance |
| One case type | Multiple profiles with explicit cross-profile contracts |
| One projection | Graph, API, warehouse, search, workflow, and RAG projections with fidelity contracts |

The semantic transition model remains unchanged.

***

## Starter-Kit Definition of Done

The kit is successful when a developer can demonstrate all of the following locally:

```text
[ ] A source sentence produces a source-grounded canonical claim.

[ ] A nested belief remains distinct from its embedded proposition.

[ ] A structured laboratory row compiles into a measurement claim.

[ ] Evidence supports or qualifies a Finding through typed links.

[ ] An accepted Finding has evidence, authority, time, and receipt.

[ ] An issued Decision has Finding, policy, eligibility, authority,
    remedy, effective time, and receipt.

[ ] Customer output is generated only from an issued Decision and
    customer-safe Finding summary.

[ ] Customer output retains “likely” rather than claiming certainty.

[ ] A graph-style convenience edge identifies its canonical basis.

[ ] Rehydration returns from customer output to Decision, Finding,
    evidence, policy, authority, source basis, and receipts.

[ ] Every valid fixture passes all guards.

[ ] Every invalid fixture fails its intended guard.
```

> **The starter kit is not a complete product. It is proof that a small implementation can preserve the distinctions that matter before scale, automation, and AI make those distinctions expensive to recover.**
---

*Part of [Knowledge Graph Design Patterns](README.md).*
