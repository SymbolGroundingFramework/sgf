# Pattern Interaction Matrix
### Dependencies, Triggers, Invalidations, and Guards

The thirty patterns are not a checklist of independent features. They form a dependency network.

A source claim creates a need for source basis. Source basis creates a need for identity and grounding. Grounding and evidence create a need for uncertainty, authority, time, and review. Findings and Decisions create a need for projection contracts, qualified rendering, receipts, correction, and semantic CI.

> **A pattern becomes necessary not because another pattern exists, but because a new question, consequence, transformation, or audience boundary requires a distinction the current model cannot preserve.**

This matrix is designed for architects, developers, reviewers, and program owners who need to answer:

```text
What does this pattern require?

What patterns does it commonly trigger?

What downstream resources become stale when it changes?

Which guard proves that it is working?

What is the smallest safe implementation dependency set?
```

***

## How to Read the Matrix

### Column meanings

| Column | Meaning |
|---|---|
| **Requires** | Patterns or structures that normally must exist first |
| **Commonly triggers** | Patterns often added once this one is in use |
| **Invalidates or refreshes** | Resources that must be reconsidered when this pattern’s records change |
| **Primary guard** | The first executable rule that should protect the pattern |
| **Minimum tier** | The earliest Minimal Viable Semantic System tier where this pattern typically belongs |

### Tier key

```text
A:
  Traceable Knowledge.

B:
  Governed Assessment.

C:
  Accountable Decision.
```

### Interaction rule

A dependency can be:

```text
Hard:
  The dependent pattern is structurally incomplete without it.

Conditional:
  Required only when a certain consequence or source form exists.

Operational:
  Not required for semantic representation alone, but required
  before production use.
```

For example:

```text
P-04 Nested Content
requires P-01 Synapse because the outer and inner claims need identity.

P-17 Finding Record
requires P-14 Evidence, P-16 Authority, and P-19 Time when
the Finding is consequential.

P-23 Convenience Relation Projection
requires P-24 Fidelity Contract operationally, because a serving
edge must declare its canonical basis and loss boundary.
```

***

## Master Matrix
### All Thirty Patterns

| ID | Pattern | Requires | Commonly triggers | Invalidates or refreshes | Primary guard | Tier |
|---|---|---|---|---|---|---:|
| P-01 | Canonical Synapse Card | Canonical IDs; predicate vocabulary | P-02, P-03, P-04, P-14, P-19 | Evidence links, Findings, projections based on changed claim | No source-derived consequential claim without addressable Synapse | A |
| P-02 | Role-Bound Participant | P-01; role vocabulary | P-11, P-14, P-29 | Queries, projections, and Findings dependent on changed roles | Predicate-role compatibility and cardinality guard | A |
| P-03 | Source-Span Anchor | P-01; source artifact/versioning | P-14, P-26, P-27 | Extractions, evidence, summaries, source-grounded projections | No source-derived claim without recoverable source basis | A |
| P-04 | Nested Content | P-01, P-02 | P-13, P-26, P-30 | Any direct assertion or output derived from embedded claim | No-silent-promotion guard | A |
| P-05 | Ordered Synapse Stream | P-01; order-kind vocabulary | P-19, P-22 | Procedure views, timeline reports, sequence-dependent Decisions | No cycle and no order-kind conflation | B |
| P-06 | Recursive Synapse Group | P-01; group-kind vocabulary | P-14, P-17, P-27 | Evidence packets, decision bundles, review packets | No recursive containment cycle | B |
| P-07 | Typed Beside Link | P-01; link-type vocabulary | P-14, P-15, P-20 | Findings, explanations, conflict views, projections | Controlled link type and required metadata guard | B |
| P-08 | Canonical Identity and Alias | Canonical IDs; entity classes | P-09, P-16, P-25 | Identity-dependent claims, authority uses, audience targeting | No source alias treated as canonical identity without accepted assignment | A |
| P-09 | Candidate Entity Resolution | P-08; uncertainty storage | P-13, P-16, P-30 | Authority, Decisions, identity-dependent projections | No candidate entity used as accepted identity or authority | B |
| P-10 | Dictionary Grounding | Term occurrences; concept registry | P-11, P-12, P-13 | Semantic queries, classifications, ontology enrichments | Accepted grounding must use active approved concept/version | A |
| P-11 | Semantic Profile | P-10; profile registry | P-12, P-17, P-18, P-30 | Claims, Findings, Decisions, projections governed by changed profile | Claim predicate/role/profile conformance guard | A |
| P-12 | Ontology Adoption Gate | P-10, P-11 | P-14, P-17, P-24 | Inferred annotations, ontology-derived projections | Inference cannot become Finding/Decision basis without permitted transition | B |
| P-13 | Candidate, Ghost, and Gap | P-01 or P-08/P-10; uncertainty types | P-14, P-17, P-26 | Outputs that incorrectly assume closure | No unresolved candidate used as accepted basis | A |
| P-14 | Evidence and Proof Trace | P-01, P-03, P-07 | P-15, P-17, P-18, P-27 | Findings, Decisions, explanations, evidence projections | Accepted Finding/Decision must have inspectable support path | B |
| P-15 | Conflict and Supersession | P-07, P-14, P-19 | P-20, P-22, P-27 | Current Findings, Decisions, graph edges, outputs | No conflict silently overwritten; active supersession must be explicit | B |
| P-16 | Authority Reference | P-08, P-19; mandate/policy resources | P-17, P-18, P-25 | Findings, Decisions, output authorizations | Authority must be active, in scope, and time-valid | B |
| P-17 | Finding Record | P-14, P-16, P-19, P-11 | P-18, P-23, P-27 | Decision bases, graph edges, explanations | No accepted Finding without evidence, authority, scope, time, receipt | B |
| P-18 | Decision Record | P-17, P-16, P-19, P-11; policy | P-21, P-23, P-25, P-27 | Workflow actions, customer outputs, reports, dashboards | No issued Decision without policy, basis, authority, time, remedy | C |
| P-19 | Multi-Clock Time Anchor | Addressable resources; time-kind vocabulary | P-20, P-22, P-30 | Historical answers, validity checks, authority and policy use | No future evidence/policy/authority in past action | B |
| P-20 | Correction and Supersession Row | P-15, P-19; addressable prior/successor | P-21, P-22, P-23, P-24 | Current-state views, graph edges, outputs, workflow state | No overwrite of consequential record without successor, reason, time, authority | B |
| P-21 | Retraction, Deletion, and Redaction Split | P-19; projection controls | P-24, P-25, P-22 | Access views, outputs, search index, vector context | Redaction must not delete canonical history; restricted content must not project | C |
| P-22 | Transition Receipt | P-11, P-19; input/output IDs | P-24, P-28, P-30 | Audit, replay, debugging, rehydration | Every consequential output has successful receipt with inputs, outputs, profile, validation | B |
| P-23 | Convenience Relation Projection | Canonical basis; P-24; P-22 | P-25, P-27, P-30 | Graph edges, search facets, cached relations | No consequential projection without basis, contract, receipt, freshness | C |
| P-24 | Projection Fidelity Contract | P-22, P-28; canonical source scope | P-23, P-25, P-26, P-27 | All derived views affected by changed contract | No consequential projection without preservation, loss, validation, rehydration | A |
| P-25 | ProjectionContract | P-24, P-21, P-16 where disclosure authority matters | P-26, P-27, P-30 | Generated outputs, APIs, AI contexts, partner feeds | No output without active audience/purpose/disclosure contract | C |
| P-26 | Qualified Rehydration | P-01, P-04, P-13, P-24, P-25 | P-27, P-30 | Generated summaries, explanations, model answers | No output standing/modality stronger than canonical basis | A |
| P-27 | Progressive Explanation Ladder | P-14, P-17/P-18 as applicable, P-24, P-25 | P-30 | Customer explanations, audit reports, reviewer packets | Consequential output needs answer, reason, basis path, and review/appeal route | B |
| P-28 | Canonical Semantic Store | Canonical IDs; ownership and projection registry | P-24, P-29, P-30 | All projections and replicas | No serving-only resource supports consequential output without canonical basis | A |
| P-29 | Dual Compiler | P-01, P-03, P-10, P-11, P-22 | P-13, P-14, P-28, P-30 | Source-derived claims, evidence, groundings | No source-derived canonical claim without approved compiler or authorized entry transition | A |
| P-30 | Semantic CI and Guard Battery | Named invariants; fixtures; validators; P-22 | All patterns | Releases, profiles, vocabularies, schema, projections, prompts | Every blocking invariant has valid fixture, invalid fixture, and demonstrated failure | A |

***

## Family Dependency Matrix
### What Each Family Needs From the Others

| Family | Depends most on | Produces for | Primary architectural risk |
|---|---|---|---|
| Claim Structure | Canonical IDs, sources, controlled roles | Grounding, evidence, time, rendering | Source wording collapses into unqualified relation |
| Identity and Grounding | Claims, source context, vocabulary | Authority, evidence, policy, query, ontology | Labels and scores become meaning or identity |
| Evidence, Uncertainty, Authority | Claims, grounding, source basis, time | Findings, Decisions, explanations | Evidence, confidence, or expertise becomes action |
| Time and Lifecycle | Addressable resources, authority, contracts | Historical reconstruction, correction, refresh | Current state erases historical basis |
| Projection and Explanation | Canonical store, standing, contracts, receipts | Graphs, APIs, AI, reports, customer outputs | Derived views claim more or disclose more than basis permits |
| Operation and Proof | All prior families | Production conformance | Semantic rules remain documentation rather than enforced behavior |

***

## Hard Dependency Chains
### The Most Important Paths

### Chain 1 — Source claim to qualified language

```text
P-01 Canonical Synapse Card
  → P-03 Source-Span Anchor
  → P-04 Nested Content, when needed
  → P-13 Candidate, Ghost, and Gap, when needed
  → P-24 Projection Fidelity Contract
  → P-25 ProjectionContract, when audience-specific
  → P-26 Qualified Rehydration
  → P-30 Semantic CI
```

#### What this protects

```text
“The contractor believes flood caused damage.”
```

from becoming:

```text
“Flood caused damage.”
```

without a separate authorized basis.

### Chain 2 — Identity to authority

```text
P-08 Canonical Identity and Alias
  → P-09 Candidate Entity Resolution
  → P-13 Candidate, Ghost, and Gap
  → P-16 Authority Reference
  → P-17 Finding Record and/or P-18 Decision Record
  → P-30 Semantic CI
```

#### What this protects

```text
“J. Morgan approved the refund.”
```

from becoming:

```text
“Jane Morgan validly approved the refund.”
```

when the identity match remains unresolved.

### Chain 3 — Evidence to Decision

```text
P-01 Canonical Synapse Card
  → P-03 Source-Span Anchor
  → P-14 Evidence and Proof Trace
  → P-16 Authority Reference
  → P-17 Finding Record
  → P-19 Multi-Clock Time Anchor
  → P-18 Decision Record
  → P-22 Transition Receipt
  → P-30 Semantic CI
```

#### What this protects

```text
Technician note + lab measurement
```

from becoming:

```text
Refund approved.
```

without a Finding, policy, authority, time, and Decision transition.

### Chain 4 — Correction to projection refresh

```text
P-15 Conflict and Supersession
  → P-19 Multi-Clock Time Anchor
  → P-20 Correction and Supersession Row
  → P-22 Transition Receipt
  → P-23 Convenience Relation Projection
  → P-24 Projection Fidelity Contract
  → P-25 ProjectionContract
  → P-30 Semantic CI
```

#### What this protects

```text
Superseded Finding
```

from continuing to drive:

```text
Active graph edge.

Dashboard status.

Customer explanation.

Workflow action.

RAG context.
```

### Chain 5 — Canonical source to safe AI answer

```text
P-28 Canonical Semantic Store
  → P-29 Dual Compiler
  → P-01 / P-03 / P-04
  → P-10 / P-11 / P-13
  → P-14 / P-17 / P-18 as applicable
  → P-24 / P-25
  → P-26 / P-27
  → P-30
```

#### What this protects

```text
Retrieved document, graph relation, or vector chunk
```

from becoming:

```text
A confident AI answer with no standing, time, disclosure,
or rehydration control.
```

***

## Pattern Trigger Matrix
### When One Pattern Means You Probably Need Another

| If you implement… | Ask immediately… | If yes, add… |
|---|---|---|
| P-01 Synapse | Does wording or source stance matter? | P-03 Source-Span Anchor |
| P-01 Synapse | Does the claim contain another proposition? | P-04 Nested Content |
| P-01 Synapse | Are there more than two semantically meaningful participants? | P-02 Role-Bound Participant |
| P-01 Synapse | Can claims be disputed or supported? | P-07 Typed Beside Link and P-14 Evidence |
| P-03 Source Span | Can sources be revised or withdrawn? | P-19 Time, P-20 Supersession, P-21 Lifecycle Split |
| P-08 Identity | Can matching remain uncertain? | P-09 Candidate Resolution and P-13 Uncertainty |
| P-10 Grounding | Are formal taxonomy or inference commitments needed? | P-11 Profile and P-12 Ontology Gate |
| P-14 Evidence | Will the organization accept a conclusion? | P-16 Authority and P-17 Finding |
| P-17 Finding | Will the organization act? | P-18 Decision |
| P-18 Decision | Will any external or downstream system consume it? | P-24 Fidelity, P-25 Contract, P-27 Explanation |
| P-18 Decision | Can Decisions change or be appealed? | P-19 Time, P-20 Supersession, P-21 Lifecycle Split |
| P-23 Graph Projection | Can its canonical basis change? | P-20 Supersession, P-24 Fidelity, P-30 stale-projection guard |
| P-25 Audience Contract | Will language be generated dynamically? | P-26 Qualified Rehydration and P-30 output validation |
| P-28 Canonical Store | Do prose and structured records both enter? | P-29 Dual Compiler |
| P-29 Dual Compiler | Can parser/model outputs be wrong or overconfident? | P-13 Uncertainty and P-30 fixtures |

***

## Invalidation Matrix
### What Must Be Rechecked When Canonical Material Changes

A system is not correct merely because it records a correction. It must identify what downstream material became stale.

| Changed resource | Typical change | Must recheck or refresh |
|---|---|---|
| Source artifact | New version, withdrawal, correction | Source spans, extracted claims, evidence items, summaries, source-derived groundings |
| Source span | Extraction offset or quote correction | Synapses, evidence relations, generated explanations, citations |
| Synapse | Claim retraction, correction, scope change | Evidence links, Findings, projections, RAG chunks, outputs |
| Alias assignment | Identity accepted, rejected, or split | Authority references, case ownership, access scope, customer targeting, prior joins |
| Grounding | Candidate accepted, rejected, or vocabulary deprecated | Classification views, ontology enrichments, policy checks, semantic search |
| Evidence item | Measurement corrected or reliability changed | Findings, Decisions, explanations, risk models, audits |
| Conflict record | New contradiction or alternative explanation | Findings under review, Decisions, customer explanations, case status |
| Authority grant | Expired, revoked, scope changed | Findings, Decisions, generated outputs, workflow permissions |
| Finding | Accepted, qualified, superseded, retracted | Decisions, graph edges, dashboards, AI context, customer explanations |
| Decision | Issued, amended, superseded, retracted | Workflow actions, customer notifications, account state, invoices/payments, reports |
| Policy clause | Revision or effective-date change | Decision validation, policy explanations, rule engines, future workflow |
| Time anchor | Corrected event/transaction/effective time | Historical queries, Decision basis checks, authority/policy validity |
| Supersession record | New successor or corrected reason | Current-state views, all dependent projections, appeal packet |
| Lifecycle disposition | Redaction, deletion, restriction, retraction | Search index, vector store, APIs, dashboards, generated outputs |
| Fidelity contract | Preservation/loss rule changes | Projection generators, validators, documentation, existing views |
| ProjectionContract | Audience, purpose, or disclosure change | APIs, AI contexts, rendering templates, output validators |
| Rendering rule | Qualification phrase or standing mapping change | Generated outputs, LLM prompts, answer tests |
| Semantic Profile | Predicate, role, transition, or inference change | Compilers, validators, Findings, Decisions, projections, CI fixtures |
| Ontology adoption | Mapping or inference scope changes | Inferred annotations, retrieval, classifications, downstream findings |
| Guard invariant | Rule expanded or revised | Fixtures, release gates, historical quality scan, remediation backlog |

### Invalidation rule

When a resource changes, do not ask only:

```text
“What row should update?”
```

Ask:

```text
“What conclusions, Decisions, projections, and outputs depended on
the prior standing of this resource?”
```

That question is the difference between update propagation and semantic accountability.

***

## Guard Matrix
### One Primary Guard Per Pattern

Every pattern should have at least one primary guard. Complex deployments will have more.

| ID | Pattern | Primary guard question |
|---|---|---|
| P-01 | Canonical Synapse Card | Does every consequential claim have an addressable canonical resource? |
| P-02 | Role-Bound Participant | Are predicate roles valid, complete, and within cardinality constraints? |
| P-03 | Source-Span Anchor | Can every source-derived claim return to recoverable source material? |
| P-04 | Nested Content | Has embedded content been promoted to direct assertion without authorization? |
| P-05 | Ordered Synapse Stream | Does ordered structure contain cycles or mix incompatible order kinds? |
| P-06 | Recursive Synapse Group | Does recursive membership contain self-containment or untyped group purpose? |
| P-07 | Typed Beside Link | Is every inter-claim relation controlled, typed, and sufficiently specified? |
| P-08 | Canonical Identity and Alias | Is a source alias being treated as canonical identity without accepted assignment? |
| P-09 | Candidate Entity Resolution | Is an unresolved candidate used as accepted identity, authority, or decision subject? |
| P-10 | Dictionary Grounding | Does accepted grounding use active concept, vocabulary, version, and profile? |
| P-11 | Semantic Profile | Does each claim and transition conform to active profile rules? |
| P-12 | Ontology Adoption Gate | Has ontology inference been used beyond its approved standing or purpose? |
| P-13 | Candidate, Ghost, and Gap | Has unresolved uncertainty been silently converted into a clean answer? |
| P-14 | Evidence and Proof Trace | Can every accepted Finding or Decision rehydrate to inspectable support? |
| P-15 | Conflict and Supersession | Have competing claims been overwritten instead of explicitly related? |
| P-16 | Authority Reference | Is the authority active, in scope, and effective at the relevant time? |
| P-17 | Finding Record | Does every accepted Finding have evidence, scope, authority, time, and receipt? |
| P-18 | Decision Record | Does every issued Decision have policy, basis, authority, time, remedy, and receipt? |
| P-19 | Multi-Clock Time Anchor | Is later information being used as if it were available earlier? |
| P-20 | Correction and Supersession Row | Does each correction preserve prior/successor, reason, basis, authority, and time? |
| P-21 | Retraction, Deletion, and Redaction Split | Is a redaction deleting history or is restricted content leaking into a projection? |
| P-22 | Transition Receipt | Does every consequential output have a complete and successful receipt? |
| P-23 | Convenience Relation Projection | Does every serving relation have active basis, contract, receipt, and freshness? |
| P-24 | Projection Fidelity Contract | Does every consequential projection declare preservation, loss, validation, and rehydration? |
| P-25 | ProjectionContract | Does every output match an active audience/purpose/disclosure contract? |
| P-26 | Qualified Rehydration | Is language stronger, broader, less attributed, or more certain than basis permits? |
| P-27 | Progressive Explanation Ladder | Can a consequential answer supply reason, basis path, and review route? |
| P-28 | Canonical Semantic Store | Is a serving-only resource being used as a consequential semantic authority? |
| P-29 | Dual Compiler | Did source-derived material enter without approved compiler or authorized entry route? |
| P-30 | Semantic CI and Guard Battery | Does every blocking rule have known pass and fail fixtures with demonstrated failure? |

***

## Minimum Dependency Sets
### The Smallest Safe Pattern Bundles

The following bundles are not replacements for the full catalog. They are practical minimums for common outcomes.

### Bundle A — Source-grounded internal RAG

Use when the system answers:

```text
“What do the sources say?”
```

Minimum patterns:

```text
P-01 Canonical Synapse Card
P-03 Source-Span Anchor
P-04 Nested Content
P-10 Dictionary Grounding
P-11 Semantic Profile
P-13 Candidate, Ghost, and Gap
P-24 Projection Fidelity Contract
P-26 Qualified Rehydration
P-28 Canonical Semantic Store
P-29 Dual Compiler
P-30 Semantic CI and Guard Battery
```

Primary risks prevented:

```text
Source reports becoming facts.

Retrieved text becoming authority.

Model summary losing attribution or modality.

Search chunks becoming untraceable.
```

### Bundle B — Internal investigation or assessment

Use when the system answers:

```text
“What does the current evidence support?”
```

Add:

```text
P-02 Role-Bound Participant
P-07 Typed Beside Link
P-08 Canonical Identity and Alias
P-09 Candidate Entity Resolution
P-14 Evidence and Proof Trace
P-15 Conflict and Supersession
P-16 Authority Reference
P-17 Finding Record
P-19 Multi-Clock Time Anchor
P-20 Correction and Supersession Row
P-22 Transition Receipt
P-27 Progressive Explanation Ladder
```

Primary risks prevented:

```text
Scores becoming conclusions.

Candidates becoming identities.

Evidence becoming Findings without authority.

Conflict disappearing into current state.

Later evidence rewriting earlier assessment.
```

### Bundle C — Rights-affecting or customer-facing action

Use when the system answers:

```text
“What action did the institution take, why, and what may
this audience receive?”
```

Add:

```text
P-18 Decision Record
P-21 Retraction, Deletion, and Redaction Split
P-23 Convenience Relation Projection
P-25 ProjectionContract
```

Primary risks prevented:

```text
Finding becoming action without policy.

Internal material leaking externally.

Graph/dashboard status becoming Decision authority.

Stale or superseded basis driving action.

Customer explanation overstating the record.
```

***

## Pattern Interaction by Lifecycle
### Which Patterns Participate at Each Stage

| Lifecycle stage | Core patterns | Key output |
|---|---|---|
| Source registration | P-03, P-19, P-22, P-28 | Versioned artifact and receipt |
| Source compilation | P-01, P-02, P-04, P-29 | Source-grounded Synapses |
| Reference resolution | P-08, P-09, P-10, P-11, P-13 | Candidate or accepted identity/grounding |
| Evidence assembly | P-06, P-07, P-14, P-15 | Support, qualification, conflict map |
| Institutional assessment | P-16, P-17, P-19, P-22 | Accepted Finding |
| Institutional action | P-18, P-19, P-22 | Issued Decision |
| Correction and lifecycle | P-15, P-20, P-21, P-22 | Supersession, retraction, redaction, deletion record |
| Serving projection | P-23, P-24, P-28 | Fast graph/API/search relation |
| Audience output | P-25, P-26, P-27 | Qualified explanation |
| Operational proof | P-30 | Release-safe semantic system |

***

## Pattern Interaction by Failure
### Start From the Defect

| Observed defect | Likely missing distinction | Patterns to inspect first |
|---|---|---|
| Chatbot states a report as a fact | Stance, nested content, rendering | P-01, P-04, P-26, P-30 |
| System merges two people with same name | Alias versus identity, candidate state | P-08, P-09, P-13 |
| Policy keyword triggers wrong workflow | Grounding, profile, policy/Decision boundary | P-10, P-11, P-17, P-18 |
| Analyst conclusion has no explanation | Evidence trace, authority, receipt | P-14, P-16, P-17, P-22 |
| Dashboard shows outdated cause | Supersession, projection invalidation | P-15, P-20, P-23, P-24 |
| Customer sees internal notes | Audience contract, redaction, rendering | P-21, P-25, P-26, P-30 |
| New evidence seems to alter a past decision | Multi-clock time, correction | P-19, P-20, P-22 |
| Graph edge cannot explain why it exists | Canonical basis, projection contract | P-23, P-24, P-28 |
| LLM executes a suggested action | Decision and authority boundary | P-16, P-18, P-22, P-25 |
| Developers bypass semantics in a new ingestion path | Compiler lineage, CI | P-29, P-30 |
| Guard exists but release still broke meaning | Fixture gap, guard theater | P-30 |

***

## Implementation Sequencing Matrix
### What to Build Before What

| Build milestone | Required patterns | Do not build next until |
|---|---|---|
| Canonical source intake | P-01, P-03, P-11, P-22, P-28, P-29 | Every source-derived claim has recoverable basis |
| Safe language and RAG | Prior milestone + P-04, P-10, P-13, P-24, P-26, P-30 | Model cannot strengthen standing or retrieve restricted/stale material |
| Identity and evidence review | Prior milestone + P-02, P-07, P-08, P-09, P-14, P-15 | Candidates, conflicts, and evidence remain explicit |
| Findings | Prior milestone + P-16, P-17, P-19 | Every accepted Finding has authority, basis, time, scope, receipt |
| Decisions | Prior milestone + P-18 | Every issued Decision has policy, authority, basis, remedy, time, receipt |
| Customer/partner output | Prior milestone + P-21, P-25, P-27 | Output has disclosure contract, qualification, appeal/rehydration path |
| Graph and serving projections | Prior milestone + P-23, P-24 | Every serving edge has basis, contract, receipt, freshness policy |
| Full production conformance | All relevant patterns + P-20, P-30 | Every blocking invariant has demonstrated pass and fail fixtures |

***

## The One-Page Architect Checklist
### Before Adding a New Capability

When a team proposes a new capability, answer these questions in order.

```text
1. What canonical resource changes or is created?

2. Is it:
   a source claim,
   candidate,
   evidence item,
   Finding,
   Decision,
   projection,
   or output?

3. What source, field lineage, or derivation supports it?

4. Does it require identity or grounding?
   If so, is that reference accepted or candidate?

5. What uncertainty or conflict must remain visible?

6. Who has authority for the transition?

7. Which time kinds matter?

8. Can the new record supersede, retract, redact, or invalidate
   existing material?

9. What downstream Findings, Decisions, projections, outputs,
   graph edges, search chunks, vector embeddings, or workflows
   depend on it?

10. What audience may receive it and for what purpose?

11. What must the output preserve, what may it omit,
    and how does it rehydrate?

12. Which guard prevents the most dangerous failure?

13. Which invalid fixture proves that the guard can fire?
```

If the team cannot answer these questions, the capability is not ready to become consequential.

***

## Closing Principle
### Patterns Are a System of Mutual Support

No single pattern makes a knowledge system accountable.

```text
Source spans without claims preserve text but not standing.

Claims without evidence preserve assertions but not support.

Evidence without authority preserves reasoning but not institutional acceptance.

Findings without Decisions preserve conclusions but not actions.

Decisions without audience contracts preserve action but not safe disclosure.

Projections without receipts preserve convenience but not accountability.

Guards without failing fixtures preserve intention but not proof.
```

The patterns work because they preserve each other’s boundaries.

> **A trustworthy system is not the one with the most metadata. It is the one in which every consequential answer can survive the questions its own architecture should ask of it.**
---

*Part of [Knowledge Graph Design Patterns](README.md).*
