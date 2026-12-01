# The Minimal Viable Semantic System
### The Smallest System That Can Still Defend Its Answers

A minimal viable semantic system is not the smallest database that can hold entities and edges. It is the smallest system that can preserve the distinctions required to defend one consequential output.

The goal is not to implement all thirty patterns on day one.

The goal is to prevent the first dangerous collapses:

```text
A source report becoming a fact.

A likely identity match becoming a person.

Evidence becoming an institutional conclusion.

A conclusion becoming an action without authority or policy.

An internal record becoming an external explanation.

A current correction rewriting what the system knew at the time.
```

> **Build the smallest path from source to answer that can explain what it did, why it did it, who authorized it, what it omitted, and how it can be corrected.**

This guide defines three implementation tiers:

```text
Tier A:
  Traceable Knowledge

Tier B:
  Governed Assessment

Tier C:
  Accountable Decision
```

The tiers are cumulative. A system should move upward only when its use case needs the additional standing.

***

## Start With One Output
### Define the Consequential Moment

Before selecting tables, graphs, models, or tools, define one output that must be defensible.

Examples:

```text
“Show an internal analyst the evidence supporting a case hypothesis.”

“Tell a customer why a refund was approved or denied.”

“Place an account on a fraud-review hold.”

“Recommend a clinical triage path to a licensed reviewer.”

“Explain why a compliance case was escalated.”

“Provide an AI answer grounded in policy and source material.”
```

Then complete this sentence:

> **The system may produce [output] only when [required basis] exists, [authorized actor or system] is permitted to act, [policy or profile] allows it, and [audience contract] permits disclosure.**

Example:

```text
The system may issue a refund-approval explanation only when:

- an issued refund Decision exists;
- the Decision has policy basis, authority, and effective time;
- the customer is entitled to receive the explanation;
- the output preserves the Decision’s standing and required qualification;
- restricted internal material is excluded.
```

This single statement determines the minimum architecture.

### Do not start with these questions

```text
Which graph database should we buy?

Which embedding model should we use?

How do we load all our data?

What universal ontology should we adopt?

Can an LLM extract everything automatically?
```

Those questions matter later.

First answer:

```text
What output matters?

What must be true before the system may issue it?

What must the system preserve to defend it?
```

***

## The Three Tiers
### Choose the Minimum Standing You Need

| Tier | System purpose | What it may do | What it must not do |
|---|---|---|---|
| Tier A | Traceable Knowledge | Preserve and retrieve source-grounded claims | Present reports, candidates, or retrieval results as institutional conclusions |
| Tier B | Governed Assessment | Organize evidence, uncertainty, authority, and accepted Findings | Issue consequential actions without explicit policy and Decision structure |
| Tier C | Accountable Decision | Issue or support governed actions and audience-specific explanations | Bypass authority, policy, time, appeal, projection, or correction controls |

A team can begin at Tier A and advance. It should not pretend that Tier A retrieval is a Tier C decision system.

> **A system’s tier is determined by the standing of its outputs, not by its technology.**

A graph plus LLM may still be Tier A.

A spreadsheet plus controlled review and receipts may be Tier C.

***

## Tier A — Traceable Knowledge
### Preserve What the Sources Actually Say

Tier A is appropriate for:

```text
Internal research.

Document intelligence.

Knowledge discovery.

Low-risk internal RAG.

Source-grounded search.

Analyst briefing.

Technical documentation retrieval.

Exploratory evidence collection.
```

Its central promise is:

> **Every source-derived claim and generated answer can return to a recoverable source basis, and the system does not silently strengthen source standing.**

### Tier A minimum patterns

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

Not every Tier A deployment needs full implementation of every listed pattern. But it must preserve the underlying distinctions.

### Minimum data model

```text
SourceArtifact
  What source version entered the system?

SourceSpan or FieldLineage
  Where exactly did the claim come from?

Synapse
  What claim did the source express?

ParticipantBinding
  Who or what plays each role?

TermOccurrence and Grounding
  What does a meaningful term appear to refer to?

UncertaintyRecord
  What remains unresolved?

TransitionReceipt
  How did the source become canonical material?

ProjectionFidelityContract
  What does the search, graph, or AI projection preserve and omit?
```

### Tier A minimum schema

```sql
canonical_resource
source_artifact
source_span
synapse
participant_binding
claim_source_basis
term_occurrence
concept_reference
grounding
uncertainty_record
transition_receipt
receipt_input
receipt_output
projection_fidelity_contract
```

### Tier A required guards

#### 1. No source-derived claim without basis

```text
Every source-derived claim must point to:
- a recoverable source span, or
- a structured record and field-lineage record.
```

#### 2. No silent promotion

```text
A report, belief, denial, question, candidate, or inferred claim
must not be rendered as a direct assertion unless another governed
record establishes that stronger standing.
```

#### 3. No accepted grounding without active vocabulary

```text
A grounding marked accepted must point to an active concept in the
approved vocabulary version for the active profile.
```

#### 4. No projection without declared loss

```text
A shared graph, search index, RAG context, or report must state
what it preserves, what it omits, and how a reviewer can rehydrate
its canonical basis.
```

### Tier A allowed outputs

```text
“According to the technician report, scorch marks were observed
near the heating element.”

“The source uses ‘flood’; the system has not yet accepted a
policy-specific interpretation of that term.”

“Two possible referents remain for ‘J. Morgan.’”

“Retrieved material includes a report of possible overheating,
not an accepted diagnosis.”

“The available source material does not resolve the question.”
```

### Tier A prohibited outputs

```text
“The heating element failed.”

“Flood caused the damage.”

“J. Morgan approved the refund.”

“This customer is the same person as the CRM record.”

“The policy applies.”

“This is the correct answer.”
```

unless a stronger canonical basis exists outside Tier A.

### Tier A example

#### Input

```text
Technician note:
  “The technician believes the heating element may have failed
  before delivery.”
```

#### Canonical representation

```text
BELIEVE
  EXPERIENCER → technician
  CONTENT → POSSIBLE(FAIL(heating element, before delivery))

Source span:
  exact sentence in technician note.
```

#### Good answer

> “The technician reported a belief that the heating element may have failed before delivery.”

#### Bad answer

> “The heating element failed before delivery.”

### Tier A exit criteria

Move to Tier B when the system begins to do any of the following:

```text
Rank evidence.

Resolve conflicts.

Accept an institutional conclusion.

Route a case based on assessed risk.

Create a reviewer conclusion.

Use source material to influence eligibility, safety, fraud, or compliance.
```

***

## Tier B — Governed Assessment
### Distinguish Evidence from Accepted Conclusion

Tier B is appropriate for:

```text
Investigations.

Internal claims review.

Risk assessment.

Fraud analysis.

Compliance review.

Clinical decision support for licensed review.

Security incident triage.

Quality and manufacturing review.
```

Its central promise is:

> **The system can preserve uncertainty, evidence, conflict, authority, and accepted Findings without automatically turning Findings into actions.**

### Tier B minimum patterns

Tier B includes Tier A, plus:

```text
P-02 Role-Bound Participant
P-05 Ordered Synapse Stream
P-06 Recursive Synapse Group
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

### Tier B minimum data model

In addition to Tier A:

```text
CanonicalEntity
Alias
AliasAssignment
ResolutionCase
ResolutionCandidate

EvidenceItem
TypedLink
ConflictRecord or ConflictSet

AuthorityGrant
Finding
FindingBasis
FindingAuthority

TemporalAnchor
CorrectionSupersession

SynapseGroup
OrderedRelation
ExplanationLadder
```

### Tier B required distinctions

A Tier B system must distinguish:

```text
Claim:
  What a source said.

Evidence:
  What supports, qualifies, or contradicts a proposition.

Candidate:
  What might be true or refer to an entity.

Finding:
  What an authorized reviewer or institution accepts.

Conflict:
  What remains contested.

Authority:
  Who may accept a Finding and within what scope.

Time:
  When material occurred, was asserted, was received, and was accepted.

Correction:
  How and why standing changed.
```

### Tier B required guards

#### 1. No candidate identity as accepted identity

```text
An unresolved match cannot be used as a canonical entity,
authority holder, or accepted case participant.
```

#### 2. No Finding without evidence and authority

```text
An accepted Finding must have:
- scope,
- evidence or permitted rule basis,
- active authority,
- acceptance time,
- profile conformance.
```

#### 3. No conflict erasure

```text
Competing active claims cannot be silently overwritten.
They must be linked as support, qualification, contradiction,
alternative, correction, or supersession.
```

#### 4. No future basis

```text
A Finding cannot claim to rely on evidence that was unavailable
at its acceptance time unless the record explicitly models
a retrospective review.
```

#### 5. No unsupported explanation

```text
An internal explanation must rehydrate to the Finding,
evidence, authority, time, and source basis.
```

### Tier B allowed outputs

```text
“The available evidence supports a likely manufacturing defect.”

“Water exposure remains a possible contributing factor.”

“The identity of the alleged approver remains unresolved.”

“This Finding was accepted by the quality reviewer on April 22,
based on the identified evidence bundle.”

“The record contains conflicting explanations that require review.”
```

### Tier B prohibited outputs

```text
“Refund approved.”

“Account access revoked.”

“Treatment must begin.”

“Compliance violation established and penalty issued.”
```

unless the system implements Tier C Decision controls.

### Tier B example

#### Inputs

```text
Technician observation:
  Scorch marks near heating element.

Lab measurement:
  Winding resistance at 0.4 ohm.

Engineering assessment:
  Water exposure cannot be excluded.
```

#### Evidence structure

```text
Observation ──SUPPORTS──► defect hypothesis.

Measurement ──SUPPORTS──► defect hypothesis.

Engineering assessment ──QUALIFIES──► defect hypothesis.

Defect hypothesis ──ALTERNATIVE_TO──► water-exposure hypothesis.
```

#### Finding

```text
Finding:
  Available evidence supports a likely manufacturing defect.

Qualifier:
  Water exposure remains possible but is not accepted as primary
  cause on the current record.

Authority:
  Active quality-review grant.

Time:
  Accepted April 22.
```

#### Good internal output

> “An authorized quality reviewer accepted that the current evidence supported a likely manufacturing defect, while preserving water exposure as a possible contributing factor.”

#### Bad output

> “The product definitely had a manufacturing defect, so issue a refund.”

The first is a governed assessment. The second is an unauthorized action.

### Tier B exit criteria

Move to Tier C when the system begins to:

```text
Approve or deny a claim.

Place a fraud hold.

Grant or revoke access.

Issue a compliance disposition.

Trigger payment, treatment, enforcement, or other consequence.

Send a customer-facing explanation of an institutional action.

Automate a workflow that changes rights, money, access, safety,
or formal case status.
```

***

## Tier C — Accountable Decision
### Turn Accepted Findings into Governed Actions

Tier C is appropriate for:

```text
Refund approval or denial.

Fraud hold or release.

Access grant or revocation.

Clinical action under delegated protocols.

Compliance action.

Supplier release or quarantine.

Safety escalation.

Benefit eligibility.

Customer communication of a formal disposition.
```

Its central promise is:

> **Every issued Decision has a basis, policy, authority, time, remedy, correction path, audience contract, and explanation route.**

### Tier C minimum patterns

Tier C includes Tier A and Tier B, plus:

```text
P-18 Decision Record
P-21 Retraction, Deletion, and Redaction Split
P-23 Convenience Relation Projection
P-25 ProjectionContract
```

In practice, a Tier C system will usually use most of the thirty patterns because action requires the entire source-to-answer path to remain intact.

### Tier C minimum data model

In addition to Tier B:

```text
Decision
DecisionBasis
DecisionAuthority
PolicyResource
EligibilityRecord
Remedy or ActionPayload
AppealPath

LifecycleDisposition
ProjectionFidelityContract
ProjectionContract
ProjectedRelation
GeneratedOutput
ExplanationLadder
```

### Tier C decision precondition

A Decision is permitted only when the system can demonstrate:

```text
1. Target:
   What case, person, account, product, or event is affected?

2. Decision type:
   What action is being taken?

3. Basis:
   Which Finding, evidence, eligibility record, or required rule applies?

4. Policy:
   Which active policy authorizes the action?

5. Authority:
   Who or what has standing to issue this Decision?

6. Scope:
   Is the actor/system authorized for this case, amount, geography,
   action type, and time?

7. Time:
   Were policy, authority, and basis valid or available at Decision time?

8. Remedy:
   What exactly will happen?

9. Appeal or correction:
   How can the result be reviewed, corrected, or superseded?

10. Projection:
   What may each audience receive?

11. Receipt:
   Which transition created the Decision, from which inputs,
   under which validations?
```

### Tier C required guards

#### 1. No issued Decision without policy

```text
Every issued Decision must identify an active policy or
rule basis applicable at its Decision time.
```

#### 2. No issued Decision without valid authority

```text
Every issued Decision must cite an active, in-scope authority grant.
```

#### 3. No issued Decision without required basis

```text
Every issued Decision must cite the Finding, evidence, eligibility,
or other required basis defined by the active profile.
```

#### 4. No Decision without time integrity

```text
The Decision cannot rely on evidence, authority, or policy
that was unavailable or inactive at the relevant time.
```

#### 5. No external output without contract

```text
Every consequential external output must have an active:
- Projection Fidelity Contract,
- ProjectionContract,
- qualified rendering rule,
- output receipt.
```

#### 6. No restricted-content leakage

```text
Redacted, restricted, internal, third-party, or candidate-only
material may not appear in a projection outside its authorized scope.
```

#### 7. No stale serving edge or output

```text
When the canonical basis is superseded, retracted, expired, or deleted,
dependent projections must be invalidated or regenerated.
```

#### 8. No execution without Decision

```text
A workflow may execute a consequential action only from an issued,
effective, valid Decision payload—not from raw evidence, a graph edge,
a model score, or a dashboard status.
```

### Tier C allowed outputs

```text
“Your refund of $249.99 was approved under warranty clause 4.2.”

“Your account has been placed under review because an authorized
fraud-review Decision was issued. You may request review through
the listed process.”

“Access has been granted under policy AC-7, effective immediately.”

“The supplier batch is quarantined pending review under quality
Decision QD-44.”
```

Each output must preserve only the standing appropriate to the basis and audience.

### Tier C example

#### Finding

```text
F-88:
  Available evidence supports a likely manufacturing defect.

Authority:
  Quality reviewer.

Accepted:
  April 22.
```

#### Decision

```text
D-11:
  APPROVE_REFUND

Target:
  Warranty claim WC-44.

Policy:
  Clause 4.2.

Authority:
  A. Rao, active refund authority under $5,000.

Basis:
  F-88 plus eligibility record.

Remedy:
  Refund $249.99.

Effective:
  April 23.

Appeal:
  Customer review request within 30 days.
```

#### Customer contract

```text
May disclose:
  Decision.
  Remedy.
  Policy clause.
  Customer-safe reason.
  Appeal route.

May not disclose:
  Internal engineering notes.
  Candidate identities.
  Draft assessments.
  Third-party data.
```

#### Customer output

> “Your refund of $249.99 was approved under warranty clause 4.2. After review, the available evidence supported a likely manufacturing defect. You may request a review within 30 days.”

### Tier C prohibited shortcuts

```text
Issue a refund because a graph edge says APPROVED.

Deny a claim because an embedding search retrieved a policy exclusion.

Use a high model score as a Decision.

Send a customer all internal evidence because the support agent can view it.

Change a Decision status in place without correction or supersession.

Treat a generated summary as the authoritative explanation without
a canonical basis and output contract.
```

***

## Tier Comparison
### What Each System Must Preserve

| Requirement | Tier A: Traceable Knowledge | Tier B: Governed Assessment | Tier C: Accountable Decision |
|---|---:|---:|---:|
| Source artifacts and spans | Required | Required | Required |
| Canonical claims and roles | Required | Required | Required |
| Nested belief/report/denial | Required when present | Required when present | Required when present |
| Controlled grounding | Required when meaningful | Required | Required |
| Candidate uncertainty | Required | Required | Required |
| Evidence relationships | Optional | Required | Required |
| Conflict representation | Optional | Required when relevant | Required when relevant |
| Authority grants | Usually optional | Required for Findings | Required for Findings and Decisions |
| Findings | Optional | Required for accepted conclusions | Required where policy requires |
| Decisions | Not allowed as system output | Not allowed as system output | Required for consequential actions |
| Typed time | Basic assertion/transaction time | Required | Required |
| Correction/supersession | Basic if history matters | Required | Required |
| Audience contracts | Basic fidelity contract | Internal-output contract where needed | Required for consequential outputs |
| Qualified rendering | Required for generated language | Required | Required |
| Explanation ladder | Optional | Recommended | Required for consequential outputs |
| Transition receipts | Required for ingestion | Required | Required |
| Semantic CI | Required core guards | Required | Required blocking suite |

***

## The Minimum Schema by Tier
### Build Only What You Need, But Do Not Remove Critical Boundaries

### Tier A tables

```text
canonical_resource
source_artifact
source_span
synapse
participant_binding
claim_source_basis
term_occurrence
concept_reference
grounding
uncertainty_record
transition_receipt
receipt_input
receipt_output
projection_fidelity_contract
semantic_invariant
semantic_fixture
semantic_guard_run
```

### Tier B adds

```text
canonical_entity
alias
alias_assignment
resolution_case
resolution_candidate
evidence_item
typed_link
synapse_group
ordered_relation
authority_grant
finding
finding_basis
finding_authority
temporal_anchor
correction_supersession
explanation_ladder
explanation_level
```

### Tier C adds

```text
decision
decision_basis
decision_authority
lifecycle_disposition
projection_contract
projected_relation
generated_output
output_content_class
appeal_record
execution_receipt
```

***

## Build Sequence
### The Smallest Safe Order of Work

A team should not implement by pattern-number order. It should implement by the transition path required by the chosen output.

### Step 1 — Define the prohibited failures

For one output, write five to ten sentences that begin:

```text
“The system must never…”
```

Example:

```text
The system must never describe a reported cause as an accepted cause.

The system must never issue a refund without active policy and authority.

The system must never use evidence received after a Decision as if it
supported that earlier Decision.

The system must never expose internal reviewer notes to a customer.

The system must never leave an active graph edge based on a superseded Finding.
```

These become the first semantic invariants.

### Step 2 — Build source-to-claim traceability

Implement:

```text
SourceArtifact.

SourceSpan or field lineage.

Synapse.

ParticipantBinding.

TransitionReceipt.
```

Exit condition:

```text
Every source-derived claim can rehydrate to exact source basis.
```

### Step 3 — Add uncertainty before automation

Implement:

```text
Candidate identity resolution.

Candidate grounding.

Uncertainty records.

Conflict links.
```

Exit condition:

```text
The system can say “unresolved” without creating a false direct answer.
```

### Step 4 — Add evidence and authority

Implement:

```text
Evidence items.

Typed support/qualification links.

Authority grants.

Finding workflow.
```

Exit condition:

```text
Every accepted Finding has evidence, authority, profile, time, and receipt.
```

### Step 5 — Add Decisions only when needed

Implement:

```text
Policy resources.

Decision records.

Decision authority validation.

Eligibility basis.

Appeal path.

Decision receipt.
```

Exit condition:

```text
No issued Decision lacks target, policy, authority, basis, time, remedy,
and correction path.
```

### Step 6 — Add projections last

Implement:

```text
Fidelity contracts.

Audience contracts.

Graph edges.

Workflow payloads.

Customer explanations.

RAG context.
```

Exit condition:

```text
Every consequential output identifies its contract, basis, loss, and
rehydration route.
```

***

## Minimal Commands
### Prefer Governed Operations Over Raw Writes

A minimal semantic system should expose commands that encode transitions.

### Tier A commands

```text
register_source()

add_source_span()

compile_prose()

compile_structured_record()

create_candidate_grounding()

record_uncertainty()

create_projection()

render_qualified_summary()
```

### Tier B commands

```text
create_entity()

add_alias()

create_resolution_case()

add_evidence()

link_evidence()

create_conflict()

grant_authority()

create_finding()

supersede_finding()
```

### Tier C commands

```text
create_decision()

validate_decision_authority()

validate_policy_basis()

issue_decision()

generate_customer_output()

apply_redaction()

execute_decision_payload()

request_appeal()

supersede_decision()
```

Every command should return:

```text
Canonical resource ID.

Transition receipt ID.

Validation result.

Any unresolved candidate or conflict state.

Projection IDs, if an output was generated.
```

***

## The Minimum Guard Battery
### Start With Seven Blocking Tests

A minimal viable semantic system should not launch without these guards.

### Guard 1 — Source basis required

```text
No source-derived claim without:
- a source span, or
- structured field lineage.
```

### Guard 2 — No silent promotion

```text
No reported, believed, denied, possible, candidate, or inferred
claim may become a direct assertion, Finding, Decision basis,
or customer statement without an authorized transition.
```

### Guard 3 — No candidate identity as authority

```text
No unresolved identity candidate may issue, approve, or authorize
a consequential Finding or Decision.
```

### Guard 4 — Finding requires basis and authority

```text
No accepted Finding without required evidence, scope, authority,
profile, time, and receipt.
```

### Guard 5 — Decision requires policy and authority

```text
No issued Decision without target, policy basis, required Finding or
evidence basis, valid authority, Decision time, and remedy.
```

### Guard 6 — No future evidence in past action

```text
No Finding or Decision may rely on evidence not available at the
relevant time unless a retrospective rule explicitly permits it.
```

### Guard 7 — No unauthorized output

```text
No customer, partner, workflow, or AI output without:
- active audience contract,
- fidelity contract,
- allowed standing,
- restricted-content filtering,
- output receipt.
```

A Tier A system may use Guards 1, 2, and 7 in a lighter form.

A Tier B system needs Guards 1 through 6.

A Tier C system needs all seven, plus projection staleness and correction guards.

***

## Example: The Same Case at Three Tiers

### Tier A

#### Input

```text
“The technician believes the heating element may have failed
before delivery.”
```

#### Output

> “The technician reported a belief that the heating element may have failed before delivery.”

#### System does not do

```text
Accept manufacturing defect.

Approve refund.

Identify cause.

Send a customer a formal explanation.
```

### Tier B

#### Additional evidence

```text
Technician observed scorch marks.

Lab measured resistance outside tolerance.

Engineering note says water exposure cannot be excluded.
```

#### Output

> “An authorized reviewer accepted that the current evidence supported a likely manufacturing defect. Water exposure remains a possible contributing factor.”

#### System does not do

```text
Issue payment.

Deny claim.

Notify customer of formal disposition.
```

### Tier C

#### Additional basis

```text
Warranty policy clause 4.2.

Eligibility record.

Refund authority grant.

Decision workflow.
```

#### Output

> “Your refund of $249.99 was approved under warranty clause 4.2. After review, the available evidence supported a likely manufacturing defect. You may request a review within 30 days.”

#### System must preserve

```text
Decision.

Finding.

Evidence.

Authority.

Policy.

Time.

Appeal path.

Customer contract.

Output receipt.

Correction and supersession path.
```

***

## Common Mistakes
### How Teams Underbuild or Overbuild

### Underbuild: “We have citations, so we have provenance”

A document link is not enough when the system must preserve:

```text
Exact wording.

Attribution.

Modality.

Nested content.

Source version.

Claim-level support.
```

**Correction:** Add SourceSpan and source-grounded Synapses.

### Underbuild: “The highest score is the answer”

A match score is not an accepted identity or term meaning.

**Correction:** Add candidate resolution and explicit acceptance transitions.

### Underbuild: “Our model has a confidence score”

Confidence does not explain:

```text
What evidence mattered.

What evidence conflicted.

Who accepted the conclusion.

What policy permitted the action.
```

**Correction:** Add Evidence and Proof Trace, Finding, and Authority.

### Underbuild: “The dashboard says approved”

A dashboard status is not a Decision.

**Correction:** Add policy-backed, authority-backed Decision records.

### Underbuild: “We only need to hide that field”

Hiding a field may be redaction, not deletion.

**Correction:** Model lifecycle dispositions and ProjectionContracts.

### Overbuild: “Every direct relation must be a Synapse”

Not every edge needs claim-level lifecycle.

**Correction:** Use the consequence test:

```text
Will a later reader need to ask about this assertion’s source,
stance, evidence, authority, time, conflict, or audience?
```

If not, a direct edge or property may be sufficient.

### Overbuild: “We need a universal ontology first”

A universal ontology can delay useful work and create premature commitments.

**Correction:** Start with a local Semantic Profile and a controlled vocabulary for one accountable output.

### Overbuild: “We need every pattern before a pilot”

No.

A Tier A pilot can be useful and safe if it does not claim Tier B or Tier C standing.

***

## Readiness Checklists
### Know When a Tier Is Real

### Tier A readiness

```text
[ ] Every source-derived claim has source basis.
[ ] Nested reports, beliefs, denials, and modality are preserved.
[ ] Candidate groundings remain candidates until accepted.
[ ] Search/RAG outputs identify source and standing.
[ ] Generated language does not strengthen source material.
[ ] Projections declare loss and rehydration path.
[ ] No-silent-promotion fixture fails as expected.
```

### Tier B readiness

```text
[ ] Evidence support, qualification, and contradiction are explicit.
[ ] Identity and grounding uncertainty can remain unresolved.
[ ] Findings have evidence, authority, scope, time, and receipt.
[ ] Conflicts are preserved rather than overwritten.
[ ] Corrections create successors rather than edit history in place.
[ ] Internal explanation ladder rehydrates to evidence and source.
[ ] Finding-without-authority fixture fails as expected.
[ ] Future-evidence fixture fails as expected.
```

### Tier C readiness

```text
[ ] Every issued Decision has policy, authority, basis, scope,
    time, remedy, and appeal route.
[ ] Workflow execution consumes issued Decision payloads only.
[ ] Customer or external output has a ProjectionContract.
[ ] Projection declares preservation and loss.
[ ] Output retains required qualification.
[ ] Restricted content cannot leak.
[ ] Projections invalidate when their basis changes.
[ ] Decision-without-policy fixture fails as expected.
[ ] Candidate-as-authority fixture fails as expected.
[ ] Output-leakage fixture fails as expected.
```

***

## The Minimal Viable Principle
### Build the First Defensible Path

The smallest viable semantic system is not defined by a technology stack or a table count.

It is defined by this question:

> **Can the system defend the consequential output it produces?**

For an internal source-grounded research tool, the answer may require:

```text
Source.

Claim.

Span.

Uncertainty.

Qualified summary.
```

For a governed assessment system, it may require:

```text
Source.

Claim.

Evidence.

Conflict.

Authority.

Finding.

Time.

Correction.
```

For an action system, it may require:

```text
Source.

Claim.

Evidence.

Authority.

Finding.

Policy.

Decision.

Time.

Projection contract.

Explanation.

Appeal.

Receipt.

Guards.
```

The system should grow only as its claims and consequences grow.

> **Do not build a universal semantic monument. Build one complete, accountable path from source to answer—then extend that path without breaking its distinctions.**
---

*Part of [Knowledge Graph Design Patterns](README.md).*
