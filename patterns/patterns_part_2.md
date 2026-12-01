# The Thirty-Pattern Design Language
### How the Full Catalog Fits Together

The Core Twelve preserve a claim from source expression through qualified output. They are the memorable center of the catalog.

A working system needs more.

It must decide what names refer to, preserve competing interpretations, distinguish evidence from institutional acceptance, preserve the time at which a Decision became valid, govern what each audience may receive, and detect when a later change silently destroys one of those distinctions.

The full catalog contains **thirty knowledge-system design patterns** arranged in six families.

> **A pattern is a reusable solution to a recurring loss of meaning. A family is a set of patterns that preserve one class of distinction through the source-to-answer chain.**

This section is the catalog’s design language. It does not yet give every pattern its full implementation card. It gives every pattern its place, purpose, trigger, dependencies, and relationship to the larger architecture.

***

## The complete map

```text
SOURCE MATERIAL
  documents · records · policies · measurements · logs · messages · models
        │
        ▼
I. CLAIM STRUCTURE
  Preserve what was said.
        │
        ▼
II. IDENTITY AND GROUNDING
  Preserve what names and terms refer to.
        │
        ▼
III. EVIDENCE, UNCERTAINTY, AND AUTHORITY
  Preserve what the system may believe, accept, or act on.
        │
        ▼
IV. TIME AND LIFECYCLE
  Preserve what was true, known, accepted, or changed when.
        │
        ▼
V. PROJECTION AND EXPLANATION
  Preserve what a particular audience may receive.
        │
        ▼
VI. OPERATION AND PROOF
  Preserve accountability after the system leaves the whiteboard.
        │
        ▼
ACCOUNTABLE ANSWER
```

The order matters.

```text
A system cannot safely ground a term until it has preserved
the source expression in which the term appeared.

It cannot safely accept a Finding until it has preserved
evidence, conflict, authority, and time.

It cannot safely project an answer until it has preserved
what the canonical record says and what the audience may receive.

It cannot prove projection fidelity unless the canonical record,
transition history, and loss declaration exist.
```

The catalog is therefore a directed design language, not a menu of interchangeable features.

***

## Family I — Claim Structure
### Preserve what was said

A source does not arrive as a clean database fact. It arrives as language, record structure, measurement, policy, procedure, event, report, denial, question, condition, or claim about another claim.

The first family preserves that structure before later systems simplify it.

| ID | Pattern | Trigger | Main distinction preserved |
|---|---|---|---|
| P-01 | Canonical Synapse Card | A claim has source, stance, evidence, time, qualification, or lifecycle | Claim identity |
| P-02 | Role-Bound Participant | A claim has multiple participants whose functions matter | Participant role |
| P-03 | Source-Span Anchor | A reader may need exact source wording | Source basis |
| P-04 | Nested Content | A claim contains another proposition | Scope and stance |
| P-05 | Ordered Synapse Stream | Sequence changes procedure, narrative, or temporal meaning | Order |
| P-06 | Recursive Synapse Group | Claims form an argument, procedure, evidence packet, or bundle | Higher-order composition |
| P-07 | Typed Beside Link | Independent claims support, qualify, contradict, explain, or supersede one another | Inter-claim relation |

### P-01 — Canonical Synapse Card

**What it does:** Represents one source-grounded predication as an addressable object.

**Use it when:** The system may later ask who asserted the claim, what supports it, whether it was denied, what time applies, whether it was revised, or what Decision relied on it.

**Do not use it when:** A stable direct property or settled relation is enough.

**Depends on:** Nothing beyond canonical IDs.

**Enables:** Evidence, authority, time, nested content, Finding, Decision, projection, and rehydration.

**Primary anti-pattern:** Factification—the claim disappears into a direct edge or field.

***

### P-02 — Role-Bound Participant

**What it does:** Uses a closed or governed role vocabulary to bind participants to a claim.

**Use it when:** The relation has more than one participant or when the role of each participant affects meaning.

**Do not use it when:** A simple stable binary relation answers all required questions.

**Depends on:** P-01 Canonical Synapse Card.

**Enables:** Cross-system semantic interoperability, role validation, n-ary relations, and controlled projection.

**Primary anti-pattern:** Role drift—every source or developer invents a local relation label.

***

### P-03 — Source-Span Anchor

**What it does:** Links a source-derived claim to exact recoverable source material.

**Use it when:** Wording, attribution, policy language, modality, or source interpretation may matter later.

**Do not use it when:** The canonical source is already a stable, atomic, authoritative record and no one needs finer-grained source inspection.

**Depends on:** Source artifact identity and versioning.

**Enables:** Verification, rehydration, challenge, evidence trace, and qualified rendering.

**Primary anti-pattern:** Source amnesia—a claim points vaguely to a document but cannot show the words that support it.

***

### P-04 — Nested Content

**What it does:** Preserves an embedded proposition inside a belief, report, denial, question, condition, or modal claim.

**Use it when:** A source says, believes, denies, asks, suspects, requires, permits, or conditions a proposition.

**Do not use it when:** The proposition is directly asserted with no embedded scope.

**Depends on:** P-01 Canonical Synapse Card and P-02 Role-Bound Participant.

**Enables:** Accurate stance preservation, no-silent-promotion guards, qualified output, and scoped reasoning.

**Primary anti-pattern:** Scope collapse—“X believes P” becomes “P.”

***

### P-05 — Ordered Synapse Stream

**What it does:** Represents one meaningful order among claims or events.

**Use it when:** Procedure, narrative, timeline, utterance sequence, or workflow order changes the answer.

**Do not use it when:** The collection is inherently unordered.

**Depends on:** P-01 Canonical Synapse Card.

**Enables:** Procedure validation, timeline reconstruction, causal review, and staged transition logic.

**Primary anti-pattern:** Order collapse—one order column is used to answer textual, procedural, narrative, and calendar questions indiscriminately.

***

### P-06 — Recursive Synapse Group

**What it does:** Represents a bundle of claims or groups that belong together for a stated purpose.

**Use it when:** Several claims form an argument, evidence packet, procedure, alternative set, narrative unit, or decision package.

**Do not use it when:** A simple typed link between independent claims is enough.

**Depends on:** P-01 Canonical Synapse Card.

**Enables:** Recursive composition, group-level evidence, argument structure, and procedure modeling.

**Primary anti-pattern:** Flat bag collapse—claims are connected but the system cannot explain why they belong together.

***

### P-07 — Typed Beside Link

**What it does:** Connects independent claims through a controlled relation such as `SUPPORTS`, `CONTRADICTS`, `EXPLAINS`, `SUPERSEDES`, or `ALTERNATIVE_TO`.

**Use it when:** Two claims remain independently meaningful but their relationship changes interpretation.

**Do not use it when:** One proposition is inside the scope of another; use P-04 Nested Content instead.

**Depends on:** P-01 Canonical Synapse Card.

**Enables:** Evidence graphs, conflict maps, revision chains, explanation graphs, and alternative reasoning paths.

**Primary anti-pattern:** Generic-link fog—everything is “related to” and no relation has a defined consequence.

***

## Family II — Identity and Grounding
### Preserve what names and terms refer to

The second family governs reference.

A string is not an entity. A label is not a concept. A confidence score is not an authorized identity match. A familiar word is not yet a governed policy term.

| ID | Pattern | Trigger | Main distinction preserved |
|---|---|---|---|
| P-08 | Canonical Identity and Alias | One referent appears under multiple names or IDs | Referent vs. label |
| P-09 | Candidate Entity Resolution | Possible cross-source identity match remains uncertain | Candidate vs. resolved identity |
| P-10 | Dictionary Grounding | A source term needs a controlled meaning | Surface term vs. canonical sense |
| P-11 | Semantic Profile | A deployment needs a bounded vocabulary and rule set | General vocabulary vs. local commitments |
| P-12 | Ontology Adoption Gate | A domain wants formal commitments or inference | Source claim vs. domain axiom |

### P-08 — Canonical Identity and Alias

**What it does:** Separates an entity’s stable identity from its labels, source-system identifiers, aliases, and mentions.

**Use it when:** The same person, product, organization, place, document, policy, or concept appears under multiple durable forms.

**Do not use it when:** A source-local identifier is sufficient and no cross-source joining or semantic continuity is required.

**Depends on:** A canonical identifier policy.

**Enables:** Entity resolution, source-to-source reconciliation, projection, and rehydration.

**Primary anti-pattern:** Label-key identity—surface strings become the identity layer.

**Example:**

```text
Canonical entity:
  entity:customer-847

Aliases:
  Jane R. Morgan
  J. Morgan
  customer_id: 77-102
  CRM: C-4481
```

The aliases may be correct. They are not the entity itself.

***

### P-09 — Candidate Entity Resolution

**What it does:** Stores possible identity links as candidates rather than silently merging records.

**Use it when:** Matching signals are suggestive but not conclusive.

**Do not use it when:** A governed source or authority resolves identity unambiguously.

**Depends on:** P-08 Canonical Identity and Alias.

**Enables:** Human review, confidence reporting, evidence accumulation, and no-silent-promotion validation.

**Primary anti-pattern:** Match laundering—a high-scoring similarity match becomes canonical identity.

**Example:**

```text
Source mention:
  “J. Morgan”

Candidates:
  Jane R. Morgan — 0.72
  James Morgan — 0.24
  John Morgan — 0.04

Status:
  open
```

The ranking is useful. It is not identity.

***

### P-10 — Dictionary Grounding

**What it does:** Connects a term occurrence to a governed canonical sense under a named namespace, version, context, and status.

**Use it when:** A word may have more than one relevant meaning, must interoperate across systems, or affects policy, inference, or consequential action.

**Do not use it when:** The string is a literal value or opaque identifier with no meaningful sense ambiguity.

**Depends on:** Controlled vocabulary and canonical term IDs.

**Enables:** Cross-system meaning, ontology use, profile validation, semantic query, and translation.

**Primary anti-pattern:** False convergence—similar labels become the same meaning without authorization.

**Example:**

```text
Source term:
  “flood”

Grounding:
  policy.water_damage.flood.v3

Status:
  candidate / grounded / rejected / unresolved

Basis:
  source context + reviewer or matching policy
```

Grounding establishes reference. It does not establish that flood caused the damage.

***

### P-11 — Semantic Profile

**What it does:** Defines the vocabulary, constraints, inference permissions, role rules, and projection rules active in one deployment or use case.

**Use it when:** A general framework must operate within a bounded domain, organization, policy regime, or application context.

**Do not use it when:** The system has no controlled semantics beyond simple source-local values.

**Depends on:** P-10 Dictionary Grounding.

**Enables:** Consistent compilation, validation, profile-specific projection, and versioned governance.

**Primary anti-pattern:** Hidden local semantics—application assumptions live in code, prompts, or tribal knowledge rather than a declared profile.

**Example:**

```text
WarrantyClaimsProfile v3:
  permitted predicates:
    REPORT, OBSERVE, MEASURE, ASSESS, APPROVE

required evidence for:
  APPROVE_REFUND

allowed projections:
  customer, reviewer, workflow
```

***

### P-12 — Ontology Adoption Gate

**What it does:** Separates source-grounded records from formal domain commitments and controls how ontology axioms enter a system.

**Use it when:** A team needs a taxonomy, ontology, reasoning profile, or formal inference boundary.

**Do not use it when:** A controlled vocabulary or simple taxonomy answers the actual questions.

**Depends on:** P-10 Dictionary Grounding and P-11 Semantic Profile.

**Enables:** Formal inference, controlled commitments, compatibility with RDF/OWL, and domain governance.

**Primary anti-pattern:** Ontology overwrite—source disagreement disappears because the ontology is treated as the record of all world facts.

**Example:**

```text
Source:
  “The engineer suspects drainage failure.”

Ontology:
  DRAINAGE_FAILURE is a permitted causal category.

Correct result:
  The source claim remains a suspicion.
  The ontology does not turn suspicion into fact.
```

***

## Family III — Evidence, Uncertainty, and Authority
### Preserve what the system may say, accept, or do

A system can represent a claim without accepting it. It can attach evidence without concluding. It can conclude without deciding. It can decide without disclosing every internal basis.

This family preserves those boundaries.

| ID | Pattern | Trigger | Main distinction preserved |
|---|---|---|---|
| P-13 | Candidate, Ghost, and Gap | Ambiguity, absence, or unresolved meaning | Unknown vs. guessed |
| P-14 | Evidence and Proof Trace | A claim needs inspectable support | Claim vs. support |
| P-15 | Conflict and Supersession | Sources disagree or later records replace prior claims | Disagreement vs. overwrite |
| P-16 | Authority Reference | Acceptance or action depends on mandate and scope | Authority vs. truth |
| P-17 | Finding Record | Institution accepts a position about a record | Evidence vs. acceptance |
| P-18 | Decision Record | Institution takes a governed action | Finding vs. action |

### P-13 — Candidate, Ghost, and Gap

**What it does:** Preserves unresolved alternatives, missing information, known absence, and ambiguity.

**Use it when:** The system identifies a meaningful uncertainty that it cannot responsibly resolve.

**Do not use it when:** The source, policy, or authorized reviewer has already resolved the question.

**Depends on:** Candidate identity, grounding, or claim structures.

**Enables:** Honest uncertainty, human review, anti-oracle tests, and safer AI outputs.

**Primary anti-pattern:** Forced closure—system chooses a clean answer because no object exists for “unresolved.”

***

### P-14 — Evidence and Proof Trace

**What it does:** Connects a claim, Finding, or Decision to source evidence, derivation, rule application, and review.

**Use it when:** A later reader may ask “How do you know?” or “Why did the system do that?”

**Do not use it when:** The record is stable, low consequence, and cannot reasonably be challenged.

**Depends on:** P-01 Synapse, P-03 Source Span, and usually P-07 Typed Beside Link.

**Enables:** Progressive explanation, human review, audit, Decision basis, and rehydration.

**Primary anti-pattern:** Confidence laundering—a score appears where an argument should be.

**Example:**

```text
Finding:
  likely manufacturing defect

Evidence:
  technician observation
  laboratory measurement
  source-policy applicability

Review:
  quality engineer assessment

Authority:
  quality-review mandate
```

***

### P-15 — Conflict and Supersession

**What it does:** Preserves competing claims and records governed replacement without deleting prior semantic history.

**Use it when:** Sources disagree, interpretations compete, or a later claim corrects or supersedes an earlier one.

**Do not use it when:** A later value is merely a non-consequential refresh of transient cache state.

**Depends on:** P-01 Synapse and P-07 Typed Beside Link.

**Enables:** Appeals, revision history, temporal queries, challenge, and correction.

**Primary anti-pattern:** Overwrite collapse—later data silently erases the fact that a prior claim existed.

**Example:**

```text
Claim A:
  Department = Sales

Claim B:
  Department = Marketing

Supersession:
  B SUPERSEDES A
  reason: reorganization
  authority: HR Operations
  effective: 2026-01-15
```

***

### P-16 — Authority Reference

**What it does:** Records who or what has standing to accept, decide, or disclose a claim within a defined scope.

**Use it when:** The system must distinguish expert opinion, source assertion, institutional acceptance, delegated action, and disclosure permission.

**Do not use it when:** The system has no consequential acceptance, action, or disclosure boundary.

**Depends on:** Identity, profile, and usually evidence structures.

**Enables:** Findings, Decisions, governance, scoped reasoning, and audit.

**Primary anti-pattern:** Authority flag collapse—`is_authoritative = true` substitutes for mandate, scope, and basis.

**Example:**

```text
Authority:
  A. Rao

Mandate:
  Warranty approval authority

Scope:
  Claims below $5,000

Effective period:
  2026-01-01 through 2026-12-31
```

Authority is not truth. It is standing to perform a governed act.

***

### P-17 — Finding Record

**What it does:** Represents an authorized institutional acceptance about a record.

**Use it when:** Evidence, conflict, policy, or review must become an explicit accepted position before action may occur.

**Do not use it when:** The system only preserves source claims or candidate analyses and no institution is accepting a position.

**Depends on:** P-14 Evidence Trace, P-16 Authority Reference, P-19 Multi-Clock Time.

**Enables:** Decision, explanation, audit, and review.

**Primary anti-pattern:** Evidence-to-fact leap—supporting material silently becomes institutional conclusion.

**Example:**

```text
Finding:
  Manufacturing defect likely

Basis:
  Technician observation + lab measurement

Authority:
  Quality reviewer

Status:
  accepted

Time:
  2026-04-22
```

***

### P-18 — Decision Record

**What it does:** Represents an authorized institutional action or determination distinct from the Finding that may support it.

**Use it when:** An institution issues approval, denial, hold, release, escalation, treatment, or another consequential action.

**Do not use it when:** The system only records evidence or Findings and no governed action occurs.

**Depends on:** P-17 Finding Record, P-16 Authority Reference, policy basis, time.

**Enables:** Workflow, customer explanation, appeal, compliance, and projection.

**Primary anti-pattern:** Finding-action collapse—accepted facts become action without a record of policy, authority, or remedy.

**Example:**

```text
Decision:
  Approve refund

Basis:
  Finding F-88

Policy:
  Warranty clause 4.2

Authority:
  A. Rao

Effective:
  2026-04-23
```

***

## Family IV — Time and Lifecycle
### Preserve what changed, when, and under what standing

Every consequential system eventually encounters a temporal challenge.

```text
What happened?

When was it said?

When did the system learn it?

When was it valid?

When did an authority accept it?

When did a later correction replace it?

What did the system know at the time of the Decision?
```

A single timestamp cannot answer all of these questions.

| ID | Pattern | Trigger | Main distinction preserved |
|---|---|---|---|
| P-19 | Multi-Clock Time Anchor | Multiple relevant kinds of “when” | Time type |
| P-20 | Correction and Supersession Row | Prior claim changes under governed reason | History and revision |
| P-21 | Retraction, Deletion, and Redaction Split | A record must be withdrawn, removed, or hidden | Lifecycle meaning |
| P-22 | Transition Receipt | A consequential state change occurs | Transition accountability |

### P-19 — Multi-Clock Time Anchor

**What it does:** Distinguishes event, assertion, valid, transaction, and revision time.

**Use it when:** The answer changes depending on which kind of “when” the reader means.

**Do not use it when:** The source is a low-consequence immutable reading with one relevant timestamp.

**Depends on:** Claim or record identity.

**Enables:** Temporal audit, historically accurate Decisions, revision, and policy applicability.

**Primary anti-pattern:** Timestamp collapse—one date field pretends to answer several incompatible temporal questions.

**Example:**

```text
Event time:
  Damage occurred April 2.

Assertion time:
  Contractor report written April 5.

Transaction time:
  Report ingested April 6.

Finding time:
  Reviewer accepted finding April 12.

Decision time:
  Denial issued April 13.

Revision time:
  Engineering evidence arrived April 14.
```

The April 14 report may support appeal. It cannot become the basis for the April 13 Decision without revising history.

***

### P-20 — Correction and Supersession Row

**What it does:** Records that one claim replaces another, including the reason, authority, and time.

**Use it when:** A prior claim can be corrected, revised, superseded, or otherwise replaced in a way that matters.

**Do not use it when:** A change is merely a non-semantic refresh of derived cache data.

**Depends on:** P-01 Synapse or another addressable claim representation; P-19 time.

**Enables:** Historical reconstruction, appeal, replay, audit, projection invalidation.

**Primary anti-pattern:** Silent overwrite.

***

### P-21 — Retraction, Deletion, and Redaction Split

**What it does:** Keeps distinct lifecycle acts separate.

```text
Retraction:
  A claim was withdrawn.

Deletion:
  A record should not exist in the canonical store.

Redaction:
  A record exists but may not be shown in a given context.
```

**Use it when:** A system must preserve semantic history while managing correction, privacy, retention, or disclosure.

**Do not use it when:** The data has no consequence and deletion is truly administrative.

**Depends on:** Claim identity, status, and projection controls.

**Enables:** Privacy-safe audit, regulatory response, accurate historical reconstruction.

**Primary anti-pattern:** Redaction as deletion—the system destroys evidence that something was claimed when it only needed to withhold the content.

***

### P-22 — Transition Receipt

**What it does:** Records what a consequential transformation ran, what it consumed, what it produced, and what checks passed.

**Use it when:** A parser, compiler, reviewer, policy engine, projection, or migration changes semantic or institutional standing.

**Do not use it when:** The transformation is purely local, transient, and cannot affect a consequential claim or output.

**Depends on:** Semantic Transition Contract, source identity, validation mechanisms.

**Enables:** Audit, reproducibility, debugging, rollback, conformance, and operational accountability.

**Primary anti-pattern:** Invisible state change—system state changes but no one can reconstruct why.

**Example:**

```text
Receipt:
  run_id: compile-2026-04-18-01
  source_hash: 7ab3
  profile: WarrantyClaimsProfile-v3
  created:
    12 candidate claims
    3 grounded terms
  rejected:
    1 unsupported identity promotion
  guards:
    all passed
  loss:
    none at canonical stage
```

***

## Family V — Projection and Explanation
### Produce outputs without severing their basis

A graph, dashboard, API response, workflow payload, vector context, model prompt, customer letter, and reviewer display are all projections.

They are not automatically canonical.

| ID | Pattern | Trigger | Main distinction preserved |
|---|---|---|---|
| P-23 | Convenience Relation Projection | A consumer needs a fast simplified graph relation | Canonical claim vs. serving edge |
| P-24 | Projection Fidelity Contract | A derived view omits or transforms material | Declared preservation and loss |
| P-25 | ProjectionContract | A named audience needs a governed output | Audience and purpose boundary |
| P-26 | Qualified Rehydration | Structured claims become human language | Stance and modality in rendering |
| P-27 | Progressive Explanation Ladder | A reader needs more than an answer | Answer-to-basis path |

### P-23 — Convenience Relation Projection

**What it does:** Builds useful traversal edges, denormalized views, or serving relations from richer canonical structures.

**Use it when:** A graph, search system, dashboard, or workflow needs efficient access to an already-governed relation.

**Do not use it when:** The projected relation will become the sole record or will silently replace the canonical structure.

**Depends on:** Canonical claim, Finding, or Decision; P-24 fidelity rules.

**Enables:** Fast graph traversal without semantic amnesia.

**Primary anti-pattern:** Projection becomes truth.

***

### P-24 — Projection Fidelity Contract

**What it does:** States the source basis, preserved distinctions, declared losses, validation rules, and rehydration path of a projection.

**Use it when:** A derived view can influence an answer, action, disclosure, or later semantic interpretation.

**Do not use it when:** The transformation is an inconsequential transient cache with no semantic or audience effect.

**Depends on:** Canonical record and rehydration path.

**Enables:** Projection soundness, platform mappings, loss ledgers, and audit.

**Primary anti-pattern:** Projection amnesia—the view no longer knows what it dropped.

***

### P-25 — ProjectionContract

**What it does:** Governs output for a named audience, purpose, scope, time, disclosure boundary, and shape.

**Use it when:** Different consumers legitimately need different views of the same canonical record.

**Do not use it when:** There is only one low-consequence consumer and no meaningful disclosure or purpose boundary.

**Depends on:** P-24 fidelity, authority, policy, and canonical basis.

**Enables:** Customer explanations, reviewer packets, workflow outputs, partner feeds, AI contexts.

**Primary anti-pattern:** Availability becomes entitlement—internal material is exposed because it exists.

***

### P-26 — Qualified Rehydration

**What it does:** Renders source-grounded or governed structure into readable language without erasing stance, qualification, modality, or attribution.

**Use it when:** A graph, record, or model output must become a human-readable explanation, report, summary, or answer.

**Do not use it when:** The target is a purely machine-readable internal identifier.

**Depends on:** Claim structure, source stance, projection rules.

**Enables:** Faithful explanations, trustworthy generated language, source-aware summaries.

**Primary anti-pattern:** Fluent overstatement.

***

### P-27 — Progressive Explanation Ladder

**What it does:** Gives readers a path from a short answer to claim, source, evidence, derivation, policy, authority, uncertainty, and projection boundary.

**Use it when:** Users may challenge, appeal, inspect, or act on a result.

**Do not use it when:** The output is non-consequential and no reader needs explanation beyond the value itself.

**Depends on:** Evidence trace, authority reference, projection contract, rehydration.

**Enables:** Human review, appeal, audit, accessible explanation.

**Primary anti-pattern:** Confidence-score theater.

**Example:**

```text
Level 1:
  “Refund approved.”

Level 2:
  “Approved under warranty clause 4.2.”

Level 3:
  “Based on Finding F-88.”

Level 4:
  “Finding F-88 relied on a technician observation and laboratory measurement.”

Level 5:
  “Open source spans, evidence items, authority, policy version,
   transition receipt, and declared omissions.”
```

***

## Family VI — Operation and Proof
### Keep the architecture accountable in production

A system can preserve meaning in a prototype and lose it during ingestion, export, migration, model integration, vocabulary change, or a shortcut added under deadline pressure.

The final family makes accountability operational.

| ID | Pattern | Trigger | Main distinction preserved |
|---|---|---|---|
| P-28 | Canonical Semantic Store | Multiple systems need one accountable semantic home | Canonicality |
| P-29 | Dual Compiler | Prose and structured records enter one semantic architecture | Input parity |
| P-30 | Semantic CI and Guard Battery | Semantic loss must be detected automatically | Conformance |

### P-28 — Canonical Semantic Store

**What it does:** Maintains one durable, source-grounded semantic record before projections distribute data to serving systems.

**Use it when:** Multiple platforms, consumers, or teams need different views of the same consequential material.

**Do not use it when:** The system has one stable low-consequence data source and one consumer with no semantic transformation.

**Depends on:** Canonical identity, claim structure, source basis, controlled vocabulary.

**Enables:** One-Home Law, projection fidelity, rehydration, multiple serving layers.

**Primary anti-pattern:** Drifting copies—graph, warehouse, prompt, dashboard, and application database each carry a different implicit truth.

***

### P-29 — Dual Compiler

**What it does:** Compiles prose and structured operational records into the same UMS while preserving their different source characteristics.

**Use it when:** The system ingests both human language and structured records.

**Do not use it when:** The source estate is genuinely one-form and no second compilation path exists.

**Depends on:** UMS, source spans, canonical identity, transition receipts.

**Enables:** Unified source-to-answer architecture across documents and tables.

**Primary anti-pattern:** Parallel semantics—text pipeline and transaction pipeline produce incompatible records that cannot be compared or projected together.

**Example:**

```text
Prose compiler:
  Extracts source-grounded candidate predications from documents.

Structured-record compiler:
  Makes the assertions hidden in rows, updates, and events explicit.

Both:
  Emit governed records into the UMS.
```

***

### P-30 — Semantic CI and Guard Battery

**What it does:** Runs automated checks against forbidden semantic shapes and transition violations.

**Use it when:** The system changes over time, has multiple contributors, or produces consequential outputs.

**Do not use it when:** The model is purely exploratory and no one relies on the result. Even then, fixtures are usually cheap insurance.

**Depends on:** Canonical structures, named invariants, fixtures, and executable checks.

**Enables:** Conformance, migration safety, regression detection, proof of preservation.

**Primary anti-pattern:** Green schema, broken meaning.

**Examples of guards:**

```text
No-Silent-Promotion:
  A reported claim cannot become a direct assertion solely because
  it was projected.

Grounding Guard:
  A term marked grounded must point to an accepted reference,
  not a candidate match.

Supersession Guard:
  A correction must name both prior and successor claims,
  a reason, authority, and time.

Projection Guard:
  Every consequential output must identify its contract,
  basis, declared loss, and rehydration path.

Anti-Oracle Fixture:
  An unresolved pronoun or ambiguous term must remain unresolved;
  the test fails if the system guesses.
```

***

## Pattern dependencies

The thirty patterns do not form a single chain, but they do have a dependency order.

```text
P-01 Synapse
  supports P-02 Roles, P-03 Source Span, P-04 Nested Content,
  P-05 Order, P-06 Groups, P-07 Typed Links.

P-08 Identity and P-10 Grounding
  support controlled participants, terms, and references.

P-13 Candidates and P-14 Evidence
  support qualified standing.

P-16 Authority + P-17 Finding
  support P-18 Decision.

P-19 Time + P-20 Supersession + P-22 Receipt
  preserve transition history.

P-28 Canonical Store
  provides the home from which P-23 through P-27 projections operate.

P-30 Semantic CI
  validates all families.
```

A simpler visual:

```text
Claim
→ Source
→ Grounding
→ Evidence
→ Authority
→ Finding
→ Decision
→ Projection
→ Rehydration
→ Guard
```

The exact pattern path varies by workload.

A product catalog may need:

```text
Identity
→ grounding
→ simple graph projection
```

A warranty system may need:

```text
Synapse
→ source span
→ nested content
→ grounding
→ evidence
→ authority
→ Finding
→ Decision
→ projection contract
→ qualified rehydration
→ semantic CI
```

A fraud workflow may need:

```text
candidate identity
→ evidence trace
→ authority
→ decision
→ customer explanation
→ appeal and supersession
```

The catalog is compositional because consequential systems are compositional.

***

## Pattern selection by symptom

Use the following table when a team describes a problem rather than a desired pattern.

| Symptom | Likely loss | Start with |
|---|---|---|
| “We cannot tell who said this.” | Source stance or source span lost | P-01, P-03, P-04 |
| “The graph turns reports into facts.” | Nested content or stance collapse | P-04, P-13, P-30 |
| “The same person has three records.” | Identity/alias confusion | P-08, P-09 |
| “The matcher is probably right, but we cannot be sure.” | Candidate promoted too soon | P-09, P-13, P-30 |
| “We cannot explain why the system concluded this.” | Evidence or derivation missing | P-14, P-27 |
| “Two sources disagree and one keeps overwriting the other.” | Conflict and revision collapse | P-15, P-20 |
| “The decision exists, but no one knows who could make it.” | Authority missing | P-16, P-17, P-18 |
| “The record changed, and now we cannot reconstruct the old basis.” | Time/revision collapse | P-19, P-20, P-21, P-22 |
| “The customer sees too much or too little.” | Projection boundary absent | P-24, P-25, P-27 |
| “The chatbot states uncertain things as facts.” | Qualified output and transition governance absent | P-13, P-24, P-26, P-30 |
| “Our graph and warehouse disagree.” | No canonical home or fidelity contract | P-28, P-24, P-30 |
| “A new ingestion path bypassed all our semantic rules.” | Conformance not operationalized | P-29, P-30 |

***

## Pattern selection by consequence

Not every system needs the same pattern stack.

| System type | Typical minimum stack |
|---|---|
| Product catalog | P-08, P-10, perhaps P-23 |
| Supply-chain events | P-01, P-02, P-19, P-20, P-28 |
| Document knowledge graph | P-01 through P-07, P-10, P-13, P-14 |
| Legal, claims, compliance, or investigation system | P-01 through P-30, selectively applied |
| AI/RAG answer system | P-03, P-04, P-10, P-13, P-14, P-24 through P-27, P-30 |
| Fraud or risk decision system | P-08, P-09, P-13 through P-22, P-24 through P-30 |
| Customer explanation system | P-14, P-16 through P-18, P-24 through P-27, P-30 |

The correct stack is not the largest stack.

> **Start with the patterns required to defend the answer the system must actually give. Add structure only when a named question, transition, audit, or audience boundary requires it.**

***

## The catalog’s laws

The thirty patterns are constrained by five laws.

| Law | What it prevents |
|---|---|
| Accountable Transition Law | Consequential state change without basis, authority, time, validation, and rehydration |
| No-Silent-Promotion Rule | Candidate, report, score, or inference becoming stronger material by convenience |
| Projection Soundness Law | A derived view asserting more than its canonical basis supports |
| One-Home Law | Semantic authority drifting across duplicate stores and projections |
| Minimum-Sufficient-Semantics Rule | Both under-modeling and unnecessary semantic machinery |

The laws tell a team what must always remain true.

The patterns tell a team how to make it true.

The guards tell a team whether it remains true after the code changes.

***

## The catalog’s anti-patterns

The patterns exist because the following failures recur.

```text
Factification:
  Reported or believed content becomes a direct assertion.

Edge collapse:
  A relationship carries source, evidence, or stance it cannot preserve.

Role drift:
  Every system invents its own semantic relation labels.

Source amnesia:
  A claim cannot return to the wording that produced it.

False convergence:
  Similar labels or names become one identity.

Forced closure:
  Ambiguity is resolved because the system has no object for unknown.

Confidence laundering:
  A score stands where evidence and authority should stand.

Overwrite collapse:
  A correction erases prior semantic history.

Authority flag collapse:
  “Authoritative” replaces scope, mandate, and basis.

Finding-action collapse:
  Accepted conclusion becomes action without a governed Decision.

Projection amnesia:
  A view forgets what it omitted.

Explanation theater:
  A confidence score or citation list masquerades as a reason.

Semantic bypass:
  A new pipeline writes directly to a serving store and skips the canonical record.

Guard theater:
  A test exists but has never been made to fail.
```

The exact anti-pattern registry can expand. The core point remains:

> **A graph can be valid, fast, and semantically wrong.**

***

## The full design-language result

After this scale, a reader should be able to say:

```text
I know the six families.

I know the thirty patterns.

I know which patterns preserve claims, meaning, standing,
time, projections, and operational proof.

I know the dependencies among them.

I can enter the catalog from a symptom, a source type,
a consequence level, or a desired output.

I know that patterns are not laws, laws are not contracts,
and contracts are not tests.

I know where to go next:
  a full pattern card,
  an end-to-end walkthrough,
  or a platform-specific implementation reference.
```

The next scale is the **full Pattern Card library**. Each card turns one pattern from a name and map location into an implementable, testable design decision.
---

*Part of [Knowledge Graph Design Patterns](README.md).*
