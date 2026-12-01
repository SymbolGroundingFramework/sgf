# Roles and Typed Predication Composition

> **Status: proposed constitutional amendment.** Reproduced here because it is the
> reasoning behind *P-02 Role-Bound Participant* and *P-06 Recursive Synapse Group*.
> It is a proposal, not the adopted grammar.




**Status:** Proposed Constitutional Amendment

**Version:** 1.0.0-draft

**Scope:** SGF Core, UMS, UODS-to-UMS compilation, prose-to-UMS compilation, HFF/AFP payloads, pattern catalog, schemas, fixtures, and book architecture

**Supersedes:** Any prior doctrine that treats a complete child Synapse as a `CONTENT` participant role of a parent Synapse

**Requires review by:** SGF grammar steward, UMS schema steward, compiler maintainer, protocol maintainer, ontology/profile steward, and conformance-test owner



***



## 1. Purpose



This amendment separates two concepts that must not share one representation:



```text

Semantic roles:

&#x20; Functions played by participants, values, and circumstances

&#x20; within one predication.



Composition joins:

&#x20; Typed relationships among complete predications, groups,

&#x20; evidence bundles, procedures, and lifecycle records.

```



The amendment establishes:



> **Roles belong inside predications. Joins relate predications.**



A Synapse remains the atomic representation of one predication. It has an open predicate vocabulary and a closed fifteen-role participant grammar. Complete Synapses are not role fillers. They relate to other Synapses through a typed composition grammar.



This amendment therefore:



```text

1\. Adopts a canonical closed inventory of fifteen semantic roles.



2\. Removes CONTENT as a canonical semantic role.



3\. Replaces proposition-as-role nesting with typed Synapse joins.



4\. Separates containment, nesting, typed inter-predication relation,

&#x20;  and lifecycle relation into distinct composition families.



5\. Preserves the no-silent-promotion rule through standing, source

&#x20;  mode, typed joins, contracts, and guards rather than a CONTENT slot.



6\. Defines migration requirements for schemas, compilers, projections,

&#x20;  HFF/AFP payloads, documentation, and conformance fixtures.

```



***



## 2. Constitutional rule



### 2.1 Closed role grammar



Every Synapse represents one atomic predication.



A Synapse has:



```text

One predicate:

&#x20; Open vocabulary.



Zero or more role bindings:

&#x20; Closed vocabulary of fifteen semantic roles.



Source, standing, evidence, authority, time, lifecycle,

and projection metadata as required.

```



The predicate vocabulary remains open.



The role vocabulary is fixed.



> **New predicates do not require new role types. New domains do not invent private participant-role labels.**



### 2.2 Composition grammar



A complete Synapse, SynapseGroup, Finding, Decision, EvidenceItem, or other addressable semantic resource may relate to another addressable resource through a typed join or specialized lifecycle record.



Composition does not use participant roles.



> **A complete predication may be contained, nested, related, corrected, superseded, retracted, or otherwise connected through a typed relation. It is not thereby a participant in the parent predication.**



### 2.3 One-home rule



Every semantic relationship has one canonical home.



```text

Participant function within one Synapse:

&#x20; RoleBinding.



Membership in a group:

&#x20; GroupMembership.



Scope/nesting relation among predications:

&#x20; SynapseJoin.



Independent semantic relation:

&#x20; TypedLink.



Standing-changing correction or supersession:

&#x20; LifecycleRelation / CorrectionSupersession.



Projection-specific edge:

&#x20; ProjectedRelation.

```



No relationship may be stored canonically in two of these forms merely for query convenience.



Read models and projections may expose derived relation views.



***



## 3. Canonical Fifteen Semantic Roles



The following inventory is the canonical closed role grammar.



### 3.1 Core participant roles



| Role | Definition | Example |

|---|---|---|

| `AGENT` | Intentional initiator, performer, controller, or actor of a process | Technician measured resistance |

| `PATIENT` | Entity directly affected, changed, acted upon, or undergoing a process | Technician repaired the pump |

| `THEME` | Entity moved, located, possessed, communicated, perceived, or otherwise centrally involved without necessarily being altered | Carrier transported the shipment |

| `EXPERIENCER` | Entity that perceives, believes, feels, knows, remembers, or undergoes mental experience | Analyst suspects compromise |

| `RECIPIENT` | Entity that receives a transferred object, communication, service, or effect | Bank sent notice to customer |

| `BENEFICIARY` | Entity for whose benefit or disadvantage an action occurs | Company approved credit for customer |



### 3.2 Contextual roles



| Role | Definition | Example |

|---|---|---|

| `TIME` | Time, interval, duration, deadline, or temporal qualification relevant to the predication | Payment posted at 09:14 |

| `LOCATION` | Place, region, system context, jurisdiction, or spatial setting | Device accessed system from Chicago |

| `SOURCE` | Origin, starting point, provenance location, or entity from which transfer, movement, derivation, or flow begins | Funds moved from Account A |

| `DESTINATION` | Endpoint, goal location, target system, or entity to which transfer, movement, or flow goes | Funds moved to Account B |

| `MANNER` | Way, mode, quality, procedure, or style in which a process occurs | Technician inspected manually |

| `INSTRUMENT` | Tool, device, method, vehicle, system, or means used to perform a process | Lab measured resistance using meter M |

| `CAUSE` | Event, state, force, or entity causally responsible for a process or condition | Flood damaged equipment |

| `REASON` | Purpose, rationale, motive, justification, or explanatory ground for intentional action or decision | Reviewer escalated case because evidence conflicted |

| `ATTRIBUTE` | Property, dimension, quality, classification axis, measured feature, or aspect under predication | Lab measured resistance |



### 3.3 Role use rules



```text

A role binding MUST identify:

&#x20; - the owning Synapse;

&#x20; - one canonical role code;

&#x20; - one target resource or value;

&#x20; - target type;

&#x20; - source/provenance where required;

&#x20; - status where lifecycle applies.



A role binding MAY include:

&#x20; - ordinal;

&#x20; - unit;

&#x20; - qualifier;

&#x20; - confidence or measurement precision;

&#x20; - validity interval;

&#x20; - source basis;

&#x20; - profile-specific metadata.



A role binding MUST NOT:

&#x20; - use a local ad hoc role name as a canonical role;

&#x20; - represent a complete child Synapse;

&#x20; - replace a group-membership relation;

&#x20; - replace a typed inter-predication relation;

&#x20; - replace lifecycle/supersession structure.

```



### 3.4 Role compatibility



Each Semantic Profile defines:



```text

Which roles are permitted for each predicate.



Which roles are required.



Minimum and maximum cardinality.



Allowed target types.



Validation rules.



Role-specific qualifier requirements.

```



Example:



```text

MEASURE:

&#x20; required:

&#x20;   AGENT

&#x20;   THEME

&#x20;   ATTRIBUTE



&#x20; optional:

&#x20;   TIME

&#x20;   LOCATION

&#x20;   INSTRUMENT

&#x20;   MANNER



&#x20; value:

&#x20;   represented through profile-defined measurement value

&#x20;   structure or a Theme/Attribute-associated value resource,

&#x20;   not through a separate universal VALUE role.

```



Example:



```text

TRANSFER:

&#x20; required:

&#x20;   AGENT or source-system assertion actor

&#x20;   THEME

&#x20;   SOURCE

&#x20;   DESTINATION



&#x20; optional:

&#x20;   RECIPIENT

&#x20;   BENEFICIARY

&#x20;   TIME

&#x20;   INSTRUMENT

&#x20;   REASON

```



***



## 4. Composition Grammar



Composition relates complete predications and other semantic resources.



The canonical composition families are:



```text

1\. CONTAINMENT

2\. NESTING

3\. TYPED INTER-PREDICATION RELATION

4\. LIFECYCLE RELATION

```



These families are semantically distinct and must not be substituted for one another.



***



### 4.1 Family I — Containment



### Purpose



Containment represents membership of peer Synapses or groups in a named collection, procedure, plan, argument packet, evidence bundle, narrative unit, or set.



### Canonical resources



```text

SynapseGroup

GroupMember

```



### Structure



```text

SynapseGroup

&#x20; group_id

&#x20; group_kind

&#x20; status

&#x20; source basis

&#x20; authority where required

&#x20; time where required



GroupMember

&#x20; group_id

&#x20; member_resource_id

&#x20; member_kind

&#x20; membership_kind

&#x20; ordinal

&#x20; order_kind

&#x20; status

```



### Examples



#### Unordered task collection



```text

Group:

&#x20; Today’s tasks



Members:

&#x20; Buy groceries.

&#x20; Call bank.

&#x20; Write report.

```



```text

GroupMember:

&#x20; membership_kind = MEMBER

&#x20; ordinal = null

&#x20; order_kind = null

```



#### Ordered procedure



```text

Group:

&#x20; Cake-baking procedure



Members:

&#x20; Preheat oven.

&#x20; Mix ingredients.

&#x20; Bake cake.

&#x20; Cool cake.

```



```text

GroupMember:

&#x20; membership_kind = ORDERED_MEMBER

&#x20; ordinal = 1, 2, 3, 4

&#x20; order_kind = PROCEDURAL

```



### Containment rules



```text

Containment expresses membership.



Containment does not by itself express:

&#x20; - semantic scope;

&#x20; - evidentiary support;

&#x20; - causation;

&#x20; - contradiction;

&#x20; - correction;

&#x20; - authority;

&#x20; - temporal precedence.



A group MAY contain:

&#x20; - Synapses;

&#x20; - SynapseGroups;

&#x20; - Findings;

&#x20; - Decisions;

&#x20; - EvidenceItems;

&#x20; - other profile-approved resources.



A group MUST declare its group kind.



A recursive group MUST NOT contain itself directly or indirectly.

```



***



### 4.2 Family II — Nesting



### Purpose



Nesting represents a parent-child scope relation in which one complete predication or group is structurally embedded under another predication.



Nesting is used for:



```text

Belief.



Report.



Assertion.



Denial.



Question.



Quotation.



Possibility.



Necessity.



Condition.



Consequence.



Policy requirement.



Policy permission.



Argument premise.



Argument conclusion.



Considered hypothesis.



Other profile-approved scope relationships.

```



### Canonical resource



```text

SynapseJoin

```



### Structure



```text

SynapseJoin

&#x20; join_id

&#x20; parent_synapse_id

&#x20; child_resource_id

&#x20; child_resource_kind

&#x20; join_family = NEST

&#x20; join_kind

&#x20; ordinal

&#x20; polarity

&#x20; modality

&#x20; source basis

&#x20; standing

&#x20; effective time

&#x20; status

&#x20; transition receipt

```



### Example: belief



```text

Parent Synapse S-1:

&#x20; BELIEVE

&#x20;   EXPERIENCER → Bob



Child Synapse S-2:

&#x20; CAUSE

&#x20;   CAUSE → Flood

&#x20;   PATIENT → Damage



SynapseJoin J-1:

&#x20; parent_synapse_id → S-1

&#x20; child_resource_id → S-2

&#x20; join_family → NEST

&#x20; join_kind → BELIEF_SCOPE

```



This means:



```text

Bob believes that flood caused damage.

```



It does not mean:



```text

Flood caused damage.

```



### Example: report with several child propositions



```text

Parent Synapse S-10:

&#x20; REPORT

&#x20;   AGENT → Inspector



Child Synapse S-11:

&#x20; PASS_INSPECTION

&#x20;   THEME → Pump-7



Child Synapse S-12:

&#x20; UNRESERVED

&#x20;   THEME → Pump-7



Child Synapse S-13:

&#x20; DISPATCH_READY

&#x20;   THEME → Pump-7

```



```text

S-10 ──NESTS[ASSERTED_CONTENT, ordinal=1]──► S-11

S-10 ──NESTS[ASSERTED_CONTENT, ordinal=2]──► S-12

S-10 ──NESTS[ASSERTED_CONTENT, ordinal=3]──► S-13

```



A parent may have:



```text

Zero child Synapses.



One child Synapse.



Several child Synapses.



A child SynapseGroup.



Nested children at arbitrary depth.

```



### Example: policy conditional



```text

Parent Synapse S-20:

&#x20; POLICY_RULE

&#x20;   AGENT → WarrantyPolicy-v3



Child Synapse S-21:

&#x20; MANUFACTURING_DEFECT_LIKELY

&#x20;   THEME → Product



Child Synapse S-22:

&#x20; REFUND_ELIGIBLE

&#x20;   THEME → Claim

```



```text

S-20 ──NESTS[CONDITION]──► S-21

S-20 ──NESTS[CONSEQUENCE]──► S-22

```



### Example: argument



```text

Parent Synapse S-30:

&#x20; ARGUE

&#x20;   AGENT → EngineeringReviewer



S-31:

&#x20; MEASURE

&#x20;   AGENT → Lab

&#x20;   THEME → Component

&#x20;   ATTRIBUTE → Resistance



S-32:

&#x20; OBSERVE

&#x20;   AGENT → Technician

&#x20;   THEME → Component

&#x20;   ATTRIBUTE → ScorchMarks



S-33:

&#x20; MANUFACTURING_DEFECT_LIKELY

&#x20;   THEME → Component

```



```text

S-30 ──NESTS[PREMISE, ordinal=1]──► S-31

S-30 ──NESTS[PREMISE, ordinal=2]──► S-32

S-30 ──NESTS[CONCLUSION]──────────► S-33

```



### Nesting rules



```text

A nested child remains a complete Synapse or Group.



A nested child MUST retain its own source, standing, time,

and lifecycle where applicable.



A nested child MUST NOT gain independent direct-assertion standing

solely because it exists.



The parent-child scope relation MUST be typed.



A profile MUST define which nesting kinds are valid for

which parent predicates.



A nesting relation MAY be ordered.



A nesting relation MAY carry polarity, modality, quote scope,

or other profile-defined scope metadata.



Nesting cycles are prohibited unless an explicit profile defines

and validates a finite self-referential construction.

```



### No-silent-promotion rule for nesting



```text

If a child Synapse is reachable only through a NEST join:

&#x20; its default standing remains scoped/embedded.



A child may become independently active only through a separate,

receipted, profile-permitted transition:

&#x20; evidence,

&#x20; Finding,

&#x20; Decision,

&#x20; direct source assertion,

&#x20; or another explicitly defined basis.



Retracting or superseding the parent changes the active scope relation.

It does not automatically create or destroy world truth.

```



***



### 4.3 Family III — Typed Inter-Predication Relation



### Purpose



This family represents a typed relation between independently meaningful claims, Findings, Decisions, evidence items, or groups.



### Canonical resource



```text

TypedLink

```



### Structure



```text

TypedLink

&#x20; link_id

&#x20; source_resource_id

&#x20; target_resource_id

&#x20; link_family = RELATE

&#x20; link_type

&#x20; rationale

&#x20; source basis

&#x20; standing

&#x20; authority where required

&#x20; time

&#x20; status

&#x20; transition receipt

```



### Core relation types



```text

SUPPORTS

QUALIFIES

CONTRADICTS

EXPLAINS

ALTERNATIVE_TO

CORROBORATES

DERIVES_FROM

DEPENDS_ON

ENABLES

CAUSES

```



Profiles may permit additional relation types, but must not redefine the core meanings.



### Example: support



```text

S-40:

&#x20; Lab measured resistance at 0.4 ohm.



F-1:

&#x20; Manufacturing defect likely.



TypedLink:

&#x20; S-40 ──SUPPORTS──► F-1

```



### Example: qualification



```text

S-41:

&#x20; Engineering noted water exposure cannot be excluded.



F-1:

&#x20; Manufacturing defect likely.



TypedLink:

&#x20; S-41 ──QUALIFIES──► F-1

```



### Example: conflict



```text

S-42:

&#x20; Carrier recorded delivery status DELIVERED.



S-43:

&#x20; Customer reported package not received.



TypedLink:

&#x20; S-42 ──CONTRADICTS──► S-43

```



The relation may be asymmetric or scoped.



The system must not assume logical negation merely because records conflict.



### Typed relation rules



```text

Both endpoints remain independently addressable.



A typed relation does not imply containment.



A typed relation does not imply nesting.



A typed relation does not imply lifecycle replacement.



A typed relation MUST use controlled vocabulary.



A profile MAY define symmetry, transitivity, inverse, or

incompatibility behavior for a relation type.



A relation that changes standing or invalidates projections

belongs in the Lifecycle family, not only this family.

```



***



### 4.4 Family IV — Lifecycle Relation



### Purpose



Lifecycle relations represent changes to the standing, validity, applicability, availability, or projection eligibility of a resource.



### Canonical resources



```text

CorrectionSupersession

LifecycleDisposition

```



### Lifecycle relation types



```text

CORRECTS

SUPERSEDES

AMENDS

RETRACTS

REPLACES

INVALIDATES

ARCHIVES

REDACTS

DELETES

RESTRICTS_ACCESS

```



### Structure



```text

LifecycleRelation

&#x20; relation_id

&#x20; prior_resource_id

&#x20; successor_or_target_resource_id

&#x20; lifecycle_kind

&#x20; reason

&#x20; basis

&#x20; authority

&#x20; effective time

&#x20; transaction time

&#x20; scope

&#x20; status

&#x20; transition receipt

&#x20; projection impact

```



### Example: supersession



```text

Finding F-1:

&#x20; Water exposure likely.



Finding F-2:

&#x20; Manufacturing defect likely.



CorrectionSupersession:

&#x20; F-2 ──SUPERSEDES──► F-1



Reason:

&#x20; Newly reviewed laboratory measurement and appeals review.



Authority:

&#x20; Appeals board.



Effective:

&#x20; 2026-04-22.

```



### Example: retraction



```text

Claim C-1:

&#x20; Customer alleged package was damaged at delivery.



Later source:

&#x20; Customer withdraws allegation.



Lifecycle relation:

&#x20; C-2 ──RETRACTS──► C-1

```



The original claim remains historical.



The retraction does not establish that the original claim was false.



### Example: redaction



```text

SourceSpan SP-9:

&#x20; Internal engineering note containing third-party identity.



LifecycleDisposition:

&#x20; REDACT

&#x20; scope = customer-facing projection

&#x20; basis = privacy policy

```



Redaction does not equal deletion.



### Lifecycle rules



```text

Lifecycle relations MUST identify reason, basis, time, scope,

and status.



Standing-changing lifecycle relations MUST identify authority

where the active profile requires it.



Supersession and correction MUST preserve prior and successor

resource identities.



Lifecycle changes MUST trigger projection invalidation or

refresh according to dependent contracts.



Redaction MUST NOT delete canonical history unless a separate

authorized deletion rule applies.



No lifecycle operation may rewrite historical Decision basis

without preserving the prior state and transition receipt.

```



***



## 5. Canonical Data Model



### 5.1 Core resources



```text

Synapse

RoleBinding

SynapseGroup

GroupMember

SynapseJoin

TypedLink

CorrectionSupersession

LifecycleDisposition

```



### 5.2 Synapse



```text

Synapse

&#x20; synapse_id

&#x20; predicate_id

&#x20; source_mode

&#x20; assertion_kind

&#x20; standing

&#x20; profile_id

&#x20; status

&#x20; source basis

&#x20; time references

&#x20; receipt references

```



### 5.3 RoleBinding



```text

RoleBinding

&#x20; binding_id

&#x20; synapse_id

&#x20; role_code

&#x20; target_resource_id

&#x20; target_kind

&#x20; ordinal

&#x20; qualifier

&#x20; source basis

&#x20; status

```



Constraint:



```text

target_kind MUST NOT be Synapse or SynapseGroup.



Complete predications and groups are linked by composition structures,

not role bindings.

```



### 5.4 SynapseGroup and GroupMember



```text

SynapseGroup

&#x20; group_id

&#x20; group_kind

&#x20; status

&#x20; source basis

&#x20; time

&#x20; authority

&#x20; receipt



GroupMember

&#x20; group_id

&#x20; member_resource_id

&#x20; member_kind

&#x20; membership_kind

&#x20; ordinal

&#x20; order_kind

&#x20; status

```



### 5.5 SynapseJoin



```text

SynapseJoin

&#x20; join_id

&#x20; parent_synapse_id

&#x20; child_resource_id

&#x20; child_kind

&#x20; join_family = NEST

&#x20; join_kind

&#x20; ordinal

&#x20; scope_polarity

&#x20; scope_modality

&#x20; source basis

&#x20; standing

&#x20; effective time

&#x20; status

&#x20; receipt

```



### 5.6 TypedLink



```text

TypedLink

&#x20; link_id

&#x20; source_resource_id

&#x20; target_resource_id

&#x20; link_family = RELATE

&#x20; link_type

&#x20; rationale

&#x20; source basis

&#x20; status

&#x20; time

&#x20; receipt

```



### 5.7 Lifecycle structures



```text

CorrectionSupersession

&#x20; prior_resource_id

&#x20; successor_resource_id

&#x20; lifecycle_kind

&#x20; reason

&#x20; basis

&#x20; authority

&#x20; effective time

&#x20; scope

&#x20; status

&#x20; receipt



LifecycleDisposition

&#x20; target_resource_id

&#x20; disposition_kind

&#x20; reason

&#x20; policy

&#x20; authority

&#x20; effective time

&#x20; disclosure scope

&#x20; recoverability

&#x20; status

&#x20; receipt

```



***



## 6. Compiler Contract Changes



### 6.1 Prose-to-UMS compiler



The prose compiler MUST:



```text

1\. Create Synapses for each extracted predication.



2\. Bind only entity/value/context resources through the

&#x20;  Closed Fifteen RoleBinding grammar.



3\. Create SynapseJoin records for nested propositions,

&#x20;  quotation, beliefs, reports, denial, questions, modality,

&#x20;  conditions, arguments, and policy scope.



4\. Create SynapseGroup and GroupMember records for:

&#x20;  lists,

&#x20;  procedures,

&#x20;  evidence packets,

&#x20;  narratives,

&#x20;  alternatives,

&#x20;  arguments,

&#x20;  and other grouped structures.



5\. Create TypedLink records for:

&#x20;  support,

&#x20;  qualification,

&#x20;  contradiction,

&#x20;  explanation,

&#x20;  alternatives,

&#x20;  derivation,

&#x20;  and other independent relations.



6\. Create Lifecycle records for:

&#x20;  correction,

&#x20;  supersession,

&#x20;  retraction,

&#x20;  amendment,

&#x20;  redaction,

&#x20;  deletion,

&#x20;  or access restriction.



7\. Preserve source spans, source mode, uncertainty,

&#x20;  grounding status, time, and receipts at every stage.

```



### 6.2 UODS-to-UMS compiler



The UODS-to-UMS compiler MUST:



```text

1\. Create OperationalRecordAssertions or source-grounded Synapses

&#x20;  from UODS/native records.



2\. Bind operational entities, amounts, codes, locations, times,

&#x20;  instruments, source/destination accounts, and other in-record

&#x20;  participants through the Closed Fifteen RoleBinding grammar.



3\. Represent record-to-record or event-to-event dependencies,

&#x20;  corrections, reversals, and status transitions through typed

&#x20;  relations or lifecycle structures.



4\. Preserve:

&#x20;  operational grain,

&#x20;  source-system identity,

&#x20;  native record key,

&#x20;  UODS identity,

&#x20;  schema version,

&#x20;  record version,

&#x20;  field lineage,

&#x20;  event time,

&#x20;  transaction time,

&#x20;  valid time,

&#x20;  validation status,

&#x20;  correction/reversal lineage,

&#x20;  and compiler receipt.



5\. Never emit a complete UMS child Synapse as a role filler.

```



***



## 7. Projection Rules



### 7.1 Property-graph projection



A property graph MAY project:



```text

RoleBinding:

&#x20; (:Synapse)-[:HAS_AGENT]->(:Entity)



Containment:

&#x20; (:Group)-[:CONTAINS {ordinal, orderKind}]->(:Synapse)



Nesting:

&#x20; (:Synapse)-[:NESTS {kind, scope, ordinal}]->(:Synapse)



Typed relation:

&#x20; (:Resource)-[:SUPPORTS]->(:Resource)



Lifecycle:

&#x20; (:Resource)-[:SUPERSEDES {reason, effectiveAt}]->(:Resource)

```



These are projections. The canonical basis remains UMS structures.



### 7.2 RDF projection



An RDF projection MAY represent:



```text

RoleBinding:

&#x20; explicit role property or qualified binding resource.



Containment:

&#x20; membership relation/resource.



Nesting:

&#x20; qualified relation resource with:

&#x20;   parent,

&#x20;   child,

&#x20;   join kind,

&#x20;   source basis,

&#x20;   standing,

&#x20;   time.



Typed relation:

&#x20; controlled RDF property or relation resource.



Lifecycle:

&#x20; explicit supersession/correction/disposition resource.

```



RDF serialization must not collapse nesting into direct assertion.



### 7.3 HFF payload



HFF semantic bundles SHOULD carry separate arrays or relation objects for:



```text

synapses

roleBindings

synapseGroups

groupMembers

synapseJoins

typedLinks

lifecycleRelations

sourceDocuments

sourceSpans

proofTraces

gapReports

lexiconManifest

```



A receiver must be able to distinguish:



```text

Participant binding.



Group membership.



Nested scope.



Independent relation.



Lifecycle transition.

```



***



## 8. Guard Battery



The migration requires new or revised guards.



## G-ROLE-01 — Closed Fifteen



```text

Every RoleBinding.role_code MUST belong to the canonical

fifteen-role vocabulary.



Expected:

&#x20; zero unknown or deprecated role codes.

```



## G-ROLE-02 — No Synapse as Role Filler



```text

No RoleBinding.target_kind may equal:

&#x20; Synapse

&#x20; SynapseGroup



Expected:

&#x20; zero rows.

```



## G-COMP-01 — Typed Nesting Required



```text

Every nested child Synapse MUST be connected through a SynapseJoin

with join_family = NEST and controlled join_kind.



Expected:

&#x20; zero untyped parent-child nesting links.

```



## G-COMP-02 — No Nested Promotion



```text

A child Synapse reachable only through a NEST join MUST NOT

appear as direct assertion, Finding basis, Decision basis, or

audience output unless a separate receipted transition establishes

that standing.



Expected:

&#x20; zero violations.

```



## G-COMP-03 — Containment Is Not Nesting



```text

A GroupMember relation MUST NOT be used as the sole representation

of a scoped proposition.



Expected:

&#x20; zero group-only representations for belief/report/denial/

question/condition structures.

```



## G-COMP-04 — Typed Relation Vocabulary



```text

Every TypedLink.link_type MUST belong to active controlled

relation vocabulary for the profile.



Expected:

&#x20; zero unknown link types.

```



## G-LIFE-01 — Lifecycle Completeness



```text

Every correction, supersession, retraction, amendment, redaction,

or deletion relation MUST include required basis, reason, scope,

time, status, and authority where profile requires it.



Expected:

&#x20; zero incomplete lifecycle records.

```



## G-LIFE-02 — No Stale Projection



```text

No active projection may depend on a superseded, retracted,

deleted, or restricted canonical basis without contract-approved

historical context.



Expected:

&#x20; zero stale active projections.

```



***



## 9. Migration Plan



## Phase 1 — Freeze and inventory



```text

1\. Freeze new uses of CONTENT as a role.



2\. Inventory:

&#x20;  - schema columns;

&#x20;  - role seed values;

&#x20;  - compiler output;

&#x20;  - validators;

&#x20;  - query templates;

&#x20;  - rehydrators;

&#x20;  - HFF/AFP serializers;

&#x20;  - fixtures;

&#x20;  - documentation;

&#x20;  - glossary terms;

&#x20;  - pattern cards;

&#x20;  - code tests.



3\. Record every current use of:

&#x20;  CONTENT

&#x20;  HAS_CONTENT

&#x20;  parent_synapse_id

&#x20;  nested content

&#x20;  proposition-valued participant

```



## Phase 2 — Adopt the canonical amendment



```text

1\. Review the amendment against:

&#x20;  - linguistic cases;

&#x20;  - compiler cases;

&#x20;  - UODS cases;

&#x20;  - graph/RDF mappings;

&#x20;  - HFF/AFP exchange;

&#x20;  - OMEGA perception/state transitions;

&#x20;  - fixtures.



2\. Approve or revise the canonical fifteen inventory.



3\. Approve composition join vocabulary.



4\. Issue an amendment receipt and version.

```



## Phase 3 — Schema migration



```text

1\. Add:

&#x20;  SynapseJoin.



2\. Add:

&#x20;  GroupMember fields for membership/order semantics as needed.



3\. Add:

&#x20;  lifecycle relation extensions as needed.



4\. Migrate existing CONTENT bindings:

&#x20;  RoleBinding(parent, CONTENT, child)

&#x20;  →

&#x20;  SynapseJoin(parent, child, NEST, inferred join kind).



5\. Preserve migration receipt and original source IDs.



6\. Deprecate CONTENT role.



7\. Enforce:

&#x20;  no Synapse/SynapseGroup target through RoleBinding.

```



## Phase 4 — Compiler migration



```text

1\. Prose compiler writes SynapseJoin for nested propositions.



2\. UODS-to-UMS compiler writes joins where operational records

&#x20;  contain compound propositions, conditions, correction relations,

&#x20;  or grouped procedures.



3\. Rehydrators traverse SynapseJoin for scoped language.



4\. Projection adapters emit NESTS relationships from SynapseJoin.



5\. HFF serializers emit joins separately from role bindings.

```



## Phase 5 — Fixture migration



Required fixtures:



```text

Bob believes P.



Board denied P.



Report asserts P, Q, and R.



Policy: if P then Q.



Argument: P and Q support R.



Analyst considered P versus Q.



Nested quotation:

&#x20; A reported that B denied that C believed P.



Unordered task group.



Ordered procedure group.



Evidence supports Finding.



Finding supersedes Finding.



Retraction and redaction.

```



## Phase 6 — Conformance sweep



```text

1\. Run schema validation.



2\. Run role inventory validation.



3\. Run nesting and promotion guards.



4\. Run round-trip rehydration tests.



5\. Run graph/RDF/HFF projection tests.



6\. Run old-fixture compatibility tests where migration adapters exist.



7\. Publish migration report:

&#x20;  passed,

&#x20;  failed,

&#x20;  deferred,

&#x20;  profile-specific exception.

```



***



## 10. Book and Documentation Changes



### 10.1 Required new chapter



Add:



## The Closed Fifteen and the Composition Grammar

## Participants Are Not Predications



Core thesis:



> **A role explains how a participant functions within one predication. A join explains how complete predications relate. Confusing the two makes a semantic grammar either too loose to preserve composition or too overloaded to preserve participant structure.**



### 10.2 Required chapter revisions



| Chapter or artifact | Required revision |

|---|---|

| UMS Core Resource Model | Add distinct RoleBinding, SynapseJoin, GroupMember, TypedLink, LifecycleRelation |

| Semantic Mapping | Define role mapping separately from composition mapping |

| Prose-to-UMS Compiler | Emit typed nesting joins rather than CONTENT roles |

| UODS-to-UMS Compiler | Keep operational events/records distinct from join structure |

| Pattern P-02 | Restrict roles to in-predication participant/context functions |

| Pattern P-04 | Replace with Scoped Predication Join |

| Pattern P-05 | Clarify ordered containment |

| Pattern P-06 | Clarify group containment |

| Pattern P-07 | Clarify independent typed relations |

| Pattern P-15/P-20/P-21 | Clarify lifecycle family and specialized records |

| Projection Atlas | Show composition-family projections |

| HFF/AFP chapters | Serialize joins separately and preserve scope/lifecycle distinctions |

| Glossary | Define role, composition, containment, nesting, typed relation, lifecycle relation |

| Starter kit | Add SynapseJoin schema, compiler logic, fixtures, and guards |



### 10.3 Terms to retire or qualify



```text

CONTENT role:

&#x20; Deprecated as a canonical role.



HAS_CONTENT:

&#x20; May remain as a derived projection/view label only when it maps

&#x20; to a canonical SynapseJoin of a profile-defined nesting kind.



parent_synapse_id:

&#x20; Deprecated as canonical storage unless it is a generated,

&#x20; non-authoritative traversal cache derived from SynapseJoin.



Nested content:

&#x20; Replace in canonical prose with:

&#x20; nested predication,

&#x20; scoped predication,

&#x20; or typed nesting join.

```



***



## 11. Decision Criteria



This amendment should be accepted only if it satisfies all of the following.



```text

[ ] The classic closed fifteen-role inventory remains sufficient

&#x20;   for in-predication participants and circumstances.



[ ] Nesting is recursively representable.



[ ] One parent can have multiple children.



[ ] One child can be referenced by more than one parent where

&#x20;   source/provenance rules permit.



[ ] Grouping and nesting remain distinct.



[ ] Independent support/conflict links remain distinct from nesting.



[ ] Lifecycle changes retain reason, basis, authority, time,

&#x20;   scope, and projection impact.



[ ] Embedded propositions cannot silently become direct facts.



[ ] Query ergonomics remain acceptable.



[ ] Prose compiler output remains simple and testable.



[ ] UODS-to-UMS compiler can map structured compound records.



[ ] RDF, LPG, HFF, AFP, and UMS projections preserve the same

&#x20;   canonical distinctions.



[ ] Migration does not create dual canonical homes.



[ ] Semantic CI fixtures demonstrate both valid and invalid cases.

```



***



## 12. Final Amendment Statement



If adopted, this amendment establishes the following SGF/UMS grammar:



```text

One Synapse:

&#x20; one open-vocabulary predicate

&#x20; plus zero or more bindings from a closed fifteen-role grammar.



Many Synapses:

&#x20; related by typed composition structures.



Containment:

&#x20; groups hold peer members.



Ordered containment:

&#x20; groups hold members with declared order semantics.



Nesting:

&#x20; parent and child predications are connected through typed

&#x20; scope joins.



Typed relation:

&#x20; independent predications support, qualify, contradict,

&#x20; explain, derive from, or otherwise relate to one another.



Lifecycle:

&#x20; corrections, supersessions, retractions, redactions,

&#x20; and other standing-changing transitions use specialized,

&#x20; receipted lifecycle structures.



Standing:

&#x20; prevents a nested, grouped, linked, inferred, or source-derived

&#x20; predication from silently becoming a direct assertion, Finding,

&#x20; Decision, or external statement.

```



> **The predicate vocabulary is open. The participant grammar is closed. The composition grammar is explicit. Meaning remains grounded, structured, testable, and transferable.**
---

*Part of [Knowledge Graph Design Patterns](../README.md).*
