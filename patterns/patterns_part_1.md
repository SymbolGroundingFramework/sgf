# The Pattern Compass
### Why These Patterns Exist

Knowledge graphs rarely fail because they lack nodes, edges, labels, or queries.

They fail when they lose the distinctions needed to defend a consequential answer.

A report becomes a fact.

A candidate match becomes an identity.

An observation becomes a measurement.

A policy clause becomes a conclusion.

Evidence becomes a Finding.

A Finding becomes a Decision.

A Decision becomes an answer for an audience that was never considered when the record was created.

Each transition may be useful. Each can also make the system appear more certain, more authoritative, or more entitled to act than its source, evidence, policy, authority, and time basis actually support.

The patterns in this catalog exist to prevent that loss.

> **A pattern preserves a distinction that a simpler representation would flatten.**

The catalog is organized around six questions.

```text
1. What did the source actually say?

2. What do the names and terms inside it refer to?

3. What is asserted, supported, unresolved, accepted,
   actionable, or prohibited?

4. What was true, known, accepted, or valid at the relevant time?

5. What may this audience receive, and what was omitted?

6. How can the system prove that it preserved those distinctions?
```

The patterns do not demand that every graph become a semantic monument.

A stable product attribute may remain a property.

A settled taxonomy edge may remain a direct edge.

A low-consequence lookup table may need no evidence graph, source span, or audience-specific projection.

The threshold is consequence.

> **When loss of a distinction would make a later answer indefensible, preserve it.**

That is the catalog’s governing rule.

A pattern is not merely a graph shape. It is a named response to a recurring failure. Every pattern answers:

```text
What problem does this solve?

Why does the simple model fail?

What is the smallest adequate structure?

What distinction does it preserve?

What does it cost?

When should it not be used?

How can a team test that it is working?
```

The result is not a collection of tricks for Neo4j, RDF, TypeDB, or any other platform.

> **The pattern is universal. The encoding is local. The invariant must survive both.**

***

## The Pattern Map
### Thirty Patterns in Six Families

The catalog follows the path from source material to accountable answer.

```text
SOURCE MATERIAL
  documents · records · policies · measurements · logs · model outputs
        │
        ▼
1. PRESERVE THE CLAIM
        │
        ▼
2. GROUND MEANING
        │
        ▼
3. PRESERVE STANDING
        │
        ▼
4. PRESERVE CHANGE
        │
        ▼
5. PRODUCE GOVERNED OUTPUTS
        │
        ▼
6. PROVE THE ARCHITECTURE HOLDS
        │
        ▼
ACCOUNTABLE ANSWER
```

### Family 1 — Preserve the Claim

#### The question

> **What did the source actually say?**

A source may report, deny, believe, question, qualify, or condition a proposition without directly asserting the proposition itself. It may contain procedures, arguments, sequences, alternatives, and nested claims.

These patterns preserve the structure of what was said before downstream systems simplify it.

| Pattern | Preserves | Prevents |
|---|---|---|
| Canonical Synapse Card | One source-grounded predication | A claim disappearing into an unqualified edge or row |
| Role-Bound Participant | Controlled roles within a claim | Arbitrary relation labels and role drift |
| Source-Span Anchor | Exact recoverable source basis | Claims that cannot answer “Where did this come from?” |
| Nested Content | Claims inside claims | “Someone believes P” becoming “P” |
| Ordered Synapse Stream | Sequence and order | Procedure, narrative, and timeline collapse |
| Recursive Synapse Group | Higher-order thought units | Arguments and bundles becoming flat bags of claims |
| Typed Beside Link | Relations among independent claims | Generic “related to” links hiding support, conflict, or revision |

#### Flagship insight

> **A graph can preserve every entity in a sentence while losing the proposition the sentence actually asserted.**

***

### Family 2 — Ground Meaning

#### The question

> **What do the names and terms in this source refer to?**

A source label is not a canonical identity. A string match is not a governed reference. A high similarity score is not a justified entity resolution. A vocabulary may guide a system without replacing what its sources said.

These patterns govern the transition from surface form to controlled reference.

| Pattern | Preserves | Prevents |
|---|---|---|
| Canonical Identity and Alias | Durable identity distinct from labels and source IDs | One name becoming several entities, or several entities merging silently |
| Candidate Entity Resolution | Competing identity hypotheses | A likely match becoming a canonical identity by convenience |
| Dictionary Grounding | Governed term-to-sense reference | Labels or embeddings becoming meanings without authority |
| Semantic Profile | Deployment-specific vocabulary and constraints | One system’s local assumptions becoming universal semantics |
| Ontology Adoption Gate | Domain commitments separate from source claims | Ontology axioms erasing disagreement or source uncertainty |

#### Flagship insight

> **Similarity can suggest where to look. It cannot authorize what the system is entitled to mean.**

***

### Family 3 — Preserve Standing

#### The question

> **What is asserted, supported, unresolved, accepted, actionable, or prohibited?**

A system must distinguish a source claim from its evidence, an evidence set from an institutional Finding, a Finding from a Decision, and a candidate from a governed conclusion.

These patterns preserve uncertainty, conflict, evidence, authority, and institutional standing.

| Pattern | Preserves | Prevents |
|---|---|---|
| Candidate, Ghost, and Gap | Alternatives, absence, ambiguity, and unresolved states | Systems guessing because uncertainty has no home |
| Evidence and Proof Trace | Support, derivation, and basis | “How do you know?” becoming unanswerable |
| Conflict and Supersession | Competing claims and governed replacement | One source overwriting another without explanation |
| Authority Reference | Scope and mandate of an authority | `is_authoritative = true` replacing a real justification |
| Finding Record | Authorized institutional acceptance | Evidence becoming a conclusion by implication |
| Decision Record | Authorized action under policy and time | Findings becoming actions without a decision boundary |

#### Flagship insight

> **A claim’s content does not determine what the system may do with it. Its governed basis does.**

***

### Family 4 — Preserve Change

#### The question

> **What was true, known, accepted, or valid at the relevant time?**

Consequential systems must distinguish when something happened, when it was said, when the system learned it, when it was valid, and when it was corrected. They must distinguish correction from overwrite, retraction from deletion, and redaction from erasure.

| Pattern | Preserves | Prevents |
|---|---|---|
| Multi-Clock Time Anchor | Event, assertion, valid, transaction, and revision time | One timestamp answering several incompatible questions |
| Correction and Supersession Row | Prior claim, successor claim, reason, and authority | Silent historical rewrite |
| Retraction, Deletion, and Redaction Split | Different lifecycle acts | Destroying evidence of a claim when only display must change |
| Transition Receipt | What changed, under which rule, and with what validation | System state changing without an accountable record of the change |

#### Flagship insight

> **A later record may support reconsideration. It cannot become the basis for an earlier Decision without rewriting history.**

***

### Family 5 — Produce Governed Outputs

#### The question

> **What may this audience receive, what was omitted, and how can the output return to its basis?**

Graphs, reports, dashboards, search results, vector contexts, workflow payloads, customer explanations, and model prompts are all projections. They simplify a richer record for a particular purpose.

These patterns make simplification useful without allowing it to become semantic amnesia.

| Pattern | Preserves | Prevents |
|---|---|---|
| Convenience Relation Projection | Fast serving edges derived from canonical claims | The serving graph becoming the only truth |
| Projection Fidelity Contract | Preservation, declared loss, validation, rehydration | A derived view silently claiming completeness or authority |
| ProjectionContract | Audience, purpose, disclosure boundary, output shape | Internal material becoming automatically external material |
| Qualified Rehydration | Stance, modality, attribution, and source qualification in language | “Reported,” “may,” and “denied” disappearing from generated output |
| Progressive Explanation Ladder | Path from answer to claim, source, derivation, policy, and uncertainty | Confidence scores and citations masquerading as explanations |

#### Flagship insight

> **A projection may simplify meaning. It must preserve the way back.**

***

### Family 6 — Prove the Architecture Holds

#### The question

> **How does a team know that the patterns still work after the system changes?**

A good model can still fail in production through new ingestion paths, undocumented exports, prompt changes, stale vocabulary, improper migrations, or a developer shortcut that silently bypasses the canonical record.

These patterns make semantic accountability testable.

| Pattern | Preserves | Prevents |
|---|---|---|
| Canonical Semantic Store | One accountable semantic home | Competing partial truths across graph, warehouse, prompt, and dashboard |
| Dual Compiler | Consistent intake from prose and structured records | Separate pipelines creating incompatible semantics |
| Semantic CI and Guard Battery | Executable checks for forbidden semantic shapes | Valid-looking but semantically broken releases |

#### Flagship insight

> **A guard that has never been made to fail is a line in a file, not a test.**

***

## The Core Twelve
### A Field Guide to the Canonical Patterns

The full design language contains thirty patterns. These twelve are the **canonical core**: the smallest memorable set that preserves the claim, its source, its qualification, its uncertainty, its support, and its accountable projection.

A reader should be able to carry these twelve mentally. A team will usually need additional supporting patterns to implement them well.

***

### P-01 — Canonical Synapse Card
#### Give a claim an identity of its own

#### Purpose

Represent one source-grounded predication as an addressable semantic object.

#### The problem

A direct edge or row can represent a relation:

```text
Damage ──CAUSED_BY──► Flood
```

But it may not preserve what later questions need to ask about that relation:

```text
Who asserted it?

Was it directly asserted, reported, denied, or inferred?

What source supports it?

What evidence challenges it?

When was it valid?

What Decision relied on it?

What audience may receive it?
```

#### The minimum pattern

```text
Synapse
  predicate
  source basis
  stance or source mode
  participant bindings
```

#### Example

```text
“The contractor believes flood caused the damage.”

Synapse A:
  BELIEVE
  EXPERIENCER → Contractor
  CONTENT → Synapse B

Synapse B:
  CAUSE
  CAUSER → Flood
  EFFECT → Damage
```

#### Why it matters

The contractor’s belief remains distinct from the causal proposition inside the belief. The system can preserve both claims without directly asserting the inner causal proposition as a world fact.

#### Use it when

Use a Synapse when a later question concerns the claim itself:

```text
Source.

Stance.

Evidence.

Time.

Status.

Conflict.

Authority.

Revision.

Projection.
```

#### Do not use it when

Do not use it for settled, simple, low-consequence relations that no later question will qualify or challenge.

```text
Whale ──IS_A──► Mammal
```

may remain a direct relation.

***

### P-02 — Role-Bound Participant
#### Preserve what each participant does in the claim

#### Purpose

Connect a claim to its participants through a controlled role vocabulary.

#### The problem

Arbitrary edge labels and source-specific field names create semantic drift.

```text
customer

buyer

purchaser

requester

account holder

initiator
```

These may be different roles, synonyms, or context-dependent approximations. A system that invents a new label whenever language changes eventually requires expensive mappings between every vocabulary.

#### The minimum pattern

```text
Synapse
  ├─ AGENT → entity
  ├─ THEME → entity
  ├─ TIME → value
  └─ CONTENT → Synapse
```

#### Example

```text
ORDER
  AGENT → Jane
  THEME → Blender X
  TIME → 2026-03-03
```

#### Why it matters

The predicate carries the event or relation type. The role binding carries each participant’s semantic function within that particular claim.

The same entity can be:

```text
AGENT in one claim.

PATIENT in another.

RECIPIENT in another.

EXPERIENCER in another.
```

The identity remains stable; the role remains local to the claim.

#### Use it when

Use role-bound participants for multi-party claims, events, reports, actions, policies, and nested propositions.

#### Do not use it when

Do not introduce a role-binding structure for a simple stable value that does not require participants beyond one entity and one literal.

***

### P-03 — Source-Span Anchor
#### Preserve the exact evidence behind a source-derived claim

#### Purpose

Anchor a semantic unit to a recoverable location in source material.

#### The problem

A graph may store a claim and a document URL:

```text
Claim → Report.pdf
```

That is often insufficient.

A reviewer still has to search the whole document to answer:

```text
Which sentence supports this?

Which version of the document?

Which clause?

Which words did the parser interpret this way?

Did the source say “is,” “may be,” “reported,” or “denied”?
```

#### The minimum pattern

```text
Claim
  → SourceSpan
      document identity
      content version or hash
      location selector
      quoted text or re-slice method
```

#### Example

```text
Synapse S-42
  → SourceSpan SP-42

SP-42:
  document: contractor-report-42
  version: hash-7ab3
  characters: 81–124
  text: “believes flood caused the lower-level damage”
```

#### Why it matters

The Source-Span Anchor makes a claim inspectable without requiring a reviewer to reconstruct the extraction by searching the original artifact manually.

It also allows a system to distinguish:

```text
A direct assertion.

A report.

A denial.

A question.

A qualified possibility.

A policy condition.
```

#### Use it when

Use it for source-derived claims whose wording, stance, policy language, evidence basis, or ambiguity could matter later.

#### Do not use it when

Do not force source spans onto stable reference data or simple structured records when the relevant provenance is already explicit, durable, and sufficient for the consequence.

***

### P-04 — Nested Content
#### Preserve claims inside claims

#### Purpose

Represent propositions inside belief, reporting, denial, questioning, modality, policy conditions, and other forms of scoped content.

#### The problem

The sentence:

> “The contractor believes flood caused the damage.”

contains two claims.

```text
Contractor believes P.

P = Flood caused damage.
```

A direct causal edge represents only the inner proposition. It removes the outer predicate and silently promotes `P`.

#### The minimum pattern

```text
Outer claim
  CONTENT → inner claim
```

#### Example

```text
REPORT
  AGENT → Technician
  CONTENT → POSSIBLE(OVERHEATING(Blender X))
```

The source can therefore contain a diagnostic hypothesis without the system asserting the diagnosis directly.

#### Why it matters

Nested Content prevents one of the most common forms of semantic laundering:

```text
X said P
→ P

X believes P
→ P

X denied P
→ not-P

X asked whether P
→ P

Policy says if P then Q
→ P and Q
```

All of these transitions are invalid unless a separate governed process authorizes them.

#### Use it when

Use it when the source has embedded propositions, quote scope, reported speech, belief, denial, questions, conditions, modality, or attribution.

#### Do not use it when

Do not use it for a direct simple assertion with no embedded proposition.

***

### P-05 — Ordered Synapse Stream
#### Preserve sequence when order changes meaning

#### Purpose

Represent the order of events, claims, steps, or utterances.

#### The problem

A flat collection can tell a reader that several things occurred. It may not tell them in what order.

That matters because sequence is not one thing.

```text
Textual order:
  The order in which words appeared.

Narrative order:
  The order in which a story presents events.

Procedural order:
  The required sequence of steps.

Calendar order:
  The time at which events occurred.
```

These orders can coincide. They often do not.

#### The minimum pattern

```text
Claim A
  NEXT → Claim B
  NEXT → Claim C
```

The relation must state which kind of order it represents.

#### Example

```text
Inspection
  PROCEDURALLY_NEXT → Measurement

Measurement
  PROCEDURALLY_NEXT → Finding

Finding
  PROCEDURALLY_NEXT → Decision
```

#### Why it matters

A system that confuses procedural order with calendar order can answer a compliance question with a timeline answer. A system that confuses text order with event order can treat a narrative sequence as causation.

#### Use it when

Use it for procedures, plans, narratives, timelines, conversation turns, review sequences, and ordered evidence chains.

#### Do not use it when

Do not use it for collections that have no meaningful order.

***

### P-06 — Recursive Synapse Group
#### Preserve a larger unit of thought

#### Purpose

Represent procedures, arguments, evidence bundles, alternatives, narratives, and groups of claims that belong together for a stated reason.

#### The problem

A flat graph can connect every claim to every other claim. It cannot tell a reader why several claims belong together.

```text
A policy condition.

A measurement.

A report.

A reviewer assessment.

A Decision.
```

These are not merely nearby facts. They may form a procedure, an argument, an evidence bundle, or a set of alternatives.

#### The minimum pattern

```text
Group
  group kind
  members → claims and/or groups
```

#### Example

```text
Refund Review Group
  kind: evidence-and-decision-bundle

  contains:
    Purchase record
    Technician report
    Laboratory measurement
    Policy clause
    Finding
    Decision
```

A group may contain another group.

```text
Appeal package
  contains:
    Original refund review group
    New engineering review group
    Appeal decision group
```

#### Why it matters

Recursive groups preserve composition without forcing every relationship into a flat sequence or a generic “related to” edge.

#### Use it when

Use it when multiple claims are considered, executed, or interpreted together.

#### Do not use it when

Do not use it when individual claims need only one explicit typed relation to one another.

***

### P-07 — Typed Beside Link
#### Connect independent claims without collapsing them

#### Purpose

Represent support, contradiction, explanation, alternative, revision, and other typed relations among independent claims or groups.

#### The problem

Many graphs solve every inter-claim relationship with a generic link.

```text
Claim A ──RELATED_TO──► Claim B
```

This tells a reader almost nothing.

Does A support B?

Contradict B?

Explain B?

Supersede B?

Offer an alternative reading?

Provide evidence for B?

Belong beside B in a procedure?

#### The minimum pattern

```text
Claim A
  ──SUPPORTS / CONTRADICTS / EXPLAINS / SUPERSEDES /
     ALTERNATIVE_TO──►
Claim B
```

#### Example

```text
Laboratory measurement
  ──SUPPORTS──►
Finding: likely manufacturing defect

Engineering report
  ──QUALIFIES──►
Finding: likely manufacturing defect
```

#### Why it matters

Typed Beside Links preserve the independence of both claims while stating their relation.

This differs from Nested Content:

```text
Nested Content:
  One claim contains another.

Typed Beside Link:
  Two independent claims relate to each other.
```

#### Use it when

Use it when claims, Findings, Decisions, evidence items, or groups remain independently meaningful but must be connected through a named relation.

#### Do not use it when

Do not use it to represent embedded content. Use `CONTENT` when one proposition is inside another proposition.

***

### P-08 — Candidate, Ghost, and Gap
#### Preserve uncertainty instead of manufacturing certainty

#### Purpose

Represent candidate identities, unresolved readings, missing information, known absence, and ambiguity as first-class system states.

#### The problem

A system encounters an ambiguous reference:

> “Bob met Bill. He left.”

The pronoun *he* may refer to Bob or Bill.

A weak system chooses one.

A more cautious system records both candidates but quietly selects the highest-scoring one for downstream use.

A trustworthy system preserves the ambiguity until an authorized basis resolves it.

#### The minimum pattern

```text
Candidate set
  alternatives
  evidence or rationale
  rank or confidence
  status: open / accepted / rejected

or

Gap
  expected information
  reason unavailable
  scope
```

#### Example

```text
Mention:
  “he”

Candidate references:
  Bob, confidence 0.55
  Bill, confidence 0.45

Status:
  unresolved
```

#### Why it matters

The pattern makes “unknown” a valid output.

```text
Candidate.

Unresolved.

Competing interpretations.

Insufficient evidence.

LEGAL_GAP.
```

The system does not become less useful because it preserves uncertainty. It becomes safer because it does not invent standing it lacks.

#### Use it when

Use it whenever the system can identify alternatives but cannot justify choosing one.

#### Do not use it when

Do not preserve artificial ambiguity after a source, policy, or authorized reviewer has unambiguously resolved it.

***

### P-09 — Evidence and Proof Trace
#### Make the support behind a claim inspectable

#### Purpose

Connect claims, Findings, and Decisions to the evidence, derivation, review, and policy basis that support them.

#### The problem

A system can produce a conclusion:

```text
Likely manufacturing defect.
```

It may also display a confidence score.

```text
0.82
```

Neither answers:

```text
According to whom?

On what evidence?

Through what reasoning or review?

Under which policy?

What evidence contradicts the conclusion?

What did the system not consider?
```

#### The minimum pattern

```text
Claim or Finding
  ← evidence item
  ← source span
  ← derivation or review
  ← authority
  ← policy basis
```

#### Example

```text
Finding:
  Manufacturing defect likely

Supported by:
  Technician observation of scorch marks
  Laboratory resistance measurement

Qualified by:
  Engineering report on drainage context

Accepted by:
  Quality reviewer under procedure Q-17
```

#### Why it matters

The pattern turns “the system says so” into an inspectable chain.

It separates:

```text
The claim.

The source.

The evidence.

The derivation.

The Finding.

The Decision.
```

#### Use it when

Use it for claims that may affect Findings, Decisions, workflows, regulated outputs, or explanations.

#### Do not use it when

Do not require a proof trace for a stable, low-consequence value that no one will later challenge.

***

### P-10 — Convenience Relation Projection
#### Serve the graph without replacing the canonical claim

#### Purpose

Materialize fast, readable graph edges from richer canonical claims, Findings, or Decisions.

#### The problem

The UMS may preserve:

```text
A source claim.

A nested proposition.

Evidence.

Conflict.

A Finding.

A Decision.

Authority.

Time.

Projection rules.
```

A graph consumer may need only a fast traversal edge:

```text
Damage ──HAS_ACCEPTED_CAUSE──► Flood
```

If the system exposes only the rich canonical structure, ordinary traversal may become cumbersome.

If it exposes only the simple edge, it loses the basis.

#### The minimum pattern

```text
Canonical claim / Finding / Decision
  → governed projection
      → convenience edge
```

#### Example

```text
Canonical Finding F-88:
  Flood is accepted as a covered causal factor
  under review procedure R-12.

Graph projection:
  Damage ──HAS_ACCEPTED_CAUSE──► Flood
    projection_id: claims-review-v3
    basis_finding: F-88
```

#### Why it matters

The graph can be fast and useful without becoming the system’s only semantic authority.

> **Rent the serving. Own the meaning.**

#### Use it when

Use it when a graph, search layer, dashboard, workflow, or model context needs efficient access to a governed relation.

#### Do not use it when

Do not use it if the convenience edge will become the sole representation or will be read back as canonical truth.

***

### P-11 — Projection Fidelity Contract
#### Declare what a projection preserves and loses

#### Purpose

Govern a derived graph, report, index, dashboard, API response, model context, or explanation.

#### The problem

A projection often simplifies a richer canonical record.

```text
The graph omits source spans.

The dashboard omits conflict.

The search index omits authority.

The customer explanation omits internal notes.

The model context omits protected information.

The RDF export omits application-specific workflow status.
```

Omission may be correct. Undeclared omission is a defect.

#### The minimum pattern

```text
Projection
  consumer
  purpose
  source basis
  preservation requirements
  declared loss
  validation
  rehydration path
```

#### Example

```text
Projection:
  Customer refund explanation

Consumer:
  Customer

Purpose:
  Explain Decision and appeal route

Preserves:
  Decision posture
  approved policy basis
  effective date
  authorized reason

Declares loss:
  internal legal notes
  competing draft assessments
  protected third-party material

Rehydrates to:
  Decision → Finding → evidence → source spans
```

#### Why it matters

A projection can be incomplete while still being honest.

It becomes dangerous when it appears complete, canonical, or stronger than the record from which it was derived.

#### Use it when

Use it for any consequential derived view, especially customer-facing output, external API payloads, graph exports, AI contexts, and workflow actions.

#### Do not use it when

Do not require a full fidelity contract for a transient local cache that neither changes meaning nor supports consequential action or disclosure.

***

### P-12 — Qualified Rehydration
#### Render an answer without erasing qualification

#### Purpose

Generate readable text, reports, summaries, or explanations from canonical structure while preserving stance, attribution, modality, and uncertainty.

#### The problem

A canonical record may preserve:

```text
The contractor believes flood caused the damage.

The technician reported possible overheating.

The lab measured resistance outside tolerance.

The reviewer found the evidence insufficient.

The board denied the request.
```

A weak renderer may produce:

```text
Flood caused the damage.

The product overheated.

The evidence proves the defect.

The request was invalid.
```

The output is more fluent. It is also stronger than the canonical basis.

#### The minimum pattern

```text
Canonical claim
  + stance
  + modality
  + attribution
  + source basis
  → qualified rendering
```

#### Example

```text
Canonical:
  BELIEVE(Contractor, CAUSE(Flood, Damage))

Qualified rehydration:
  “The contractor reported a belief that flood caused
  the lower-level damage.”
```

#### Why it matters

Qualified Rehydration makes language generation accountable.

It is the pattern that prevents a summary, dashboard caption, chatbot response, or customer explanation from laundering:

```text
reported → direct

possible → actual

denied → false

candidate → accepted

internal interpretation → public conclusion
```

#### Use it when

Use it whenever canonical semantic material becomes human-readable language.

#### Do not use it when

Do not use it for machine-only identifiers, internal primary keys, or transport payloads that do not make human-language claims.

***

## How the Core Twelve Work Together

The Core Twelve are not twelve unrelated tools.

They form a sequence.

```text
1. Synapse
   Gives the claim an identity.

2. Roles
   Preserves what each participant does.

3. Source Span
   Preserves where the claim came from.

4. Nested Content
   Preserves claims inside claims.

5. Ordered Stream
   Preserves sequence.

6. Recursive Group
   Preserves larger thought units.

7. Typed Beside Link
   Preserves relations among independent claims.

8. Candidate, Ghost, and Gap
   Preserves uncertainty and absence.

9. Evidence and Proof Trace
   Preserves support and derivation.

10. Convenience Relation Projection
    Makes the structure usable in a serving graph.

11. Projection Fidelity Contract
    Governs simplification for a consumer.

12. Qualified Rehydration
    Produces readable output without strengthening the basis.
```

In compact form:

```text
Preserve the claim.
Preserve its source.
Preserve its qualification.
Preserve uncertainty.
Preserve support.
Project carefully.
Render honestly.
```

### The first decision tree

Use this before selecting a pattern.

```text
Does the claim have a source, status, time, evidence,
dispute, scope, or audience-specific consequence?

No
  → direct edge or property may be sufficient.

Yes
  → Does the source contain one proposition inside another?

  Yes
    → P-04 Nested Content.

  No
    → Does the claim itself need identity?

    Yes
      → P-01 Canonical Synapse Card.

Then ask:

Does the claim need named participant roles?
  → P-02 Role-Bound Participant.

Does source wording matter?
  → P-03 Source-Span Anchor.

Does order matter?
  → P-05 Ordered Synapse Stream.

Do multiple claims form one argument, procedure, or bundle?
  → P-06 Recursive Synapse Group.

Do independent claims support, contradict, explain, or supersede each other?
  → P-07 Typed Beside Link.

Does ambiguity or missing information remain unresolved?
  → P-08 Candidate, Ghost, and Gap.

Does the claim need inspectable support?
  → P-09 Evidence and Proof Trace.

Does a consumer need a simplified graph or output?
  → P-10 Convenience Relation Projection
  → P-11 Projection Fidelity Contract
  → P-12 Qualified Rehydration.
```

### The central warning

The Core Twelve do not tell a team to make every edge a claim object.

They tell a team to notice when a simple representation has become too small for the question it is being asked to answer.

> **A simple relation should remain simple until a consequential question requires more. Then the question—not fashion—determines the pattern.**

These three scales establish the catalog’s public face:

```text
Pattern Compass:
  Why the catalog exists.

Pattern Map:
  How the pattern families fit together.

Core Twelve:
  The memorable canonical patterns that preserve meaning
  from source expression to accountable output.
```
---

*Part of [Knowledge Graph Design Patterns](README.md).*
