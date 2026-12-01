# Volume IV — Time and Lifecycle

*Pattern Card Library — volume 4 of 6*


This volume preserves the distinctions that disappear when a system treats “time” as one field and “change” as overwrite.

A consequential record can have several valid times:

```text
When did the event occur?

When did a source assert it?

When did the system receive it?

When was it valid?

When did an authority accept it?

When was a Decision issued?

When did the system revise or correct it?

When was it visible to a particular audience?
```

A later record can also mean several different things:

```text
Correction.

Supersession.

Retraction.

Deletion.

Redaction.

Expiration.

Reclassification.

Change in policy applicability.

Change in projection eligibility.
```

These are not interchangeable.

> **A system cannot reconstruct accountable history if it overwrites the distinction between what happened, what was known, what was accepted, and what was later changed.**

This volume covers:

```text
P-19 Multi-Clock Time Anchor
P-20 Correction and Supersession Row
P-21 Retraction, Deletion, and Redaction Split
P-22 Transition Receipt
```

***

## In this volume

- [P-19 — Multi-Clock Time Anchor](#p-19--multi-clock-time-anchor)
- [P-20 — Correction and Supersession Row](#p-20--correction-and-supersession-row)
- [P-21 — Retraction, Deletion, and Redaction Split](#p-21--retraction-deletion-and-redaction-split)
- [P-22 — Transition Receipt](#p-22--transition-receipt)

## P-19 — Multi-Clock Time Anchor
### Record Which “When” You Mean

#### Classification

```text
Family:
  Time and Lifecycle

Pattern type:
  Temporal semantics pattern

Primary transition protected:
  Time-bearing source material → explicitly typed temporal record

Unauthorized transition refused:
  One timestamp → answer to every temporal question
```

### One-line purpose

Represent the distinct clocks that govern an event, claim, record, Finding, Decision, revision, and projection.

### Trigger

Use this pattern when a reader may ask any of the following:

```text
When did this happen?

When did someone say it happened?

When did the system receive the information?

When was it valid?

When did the institution accept it?

When did the Decision take effect?

When was the claim corrected?

What did the system know at the time?

Which policy version was active then?

What did a customer see at that date?
```

### Problem

A claim has:

```text
timestamp = 2026-04-14
```

That value may mean:

```text
Event occurred April 14.

Report authored April 14.

Report ingested April 14.

Reviewer accepted April 14.

Decision became effective April 14.

Record was corrected April 14.

Projection was generated April 14.
```

The field looks complete. It is semantically ambiguous.

### Why the simple model fails

A single `created_at` or `updated_at` field collapses several clocks that answer different questions.

```text
Event time:
  When something occurred in the world.

Assertion time:
  When a source made a claim.

Transaction time:
  When the system recorded or learned it.

Valid time:
  When the record is intended to apply.

Finding time:
  When an authority accepted a conclusion.

Decision time:
  When an action was issued or became effective.

Revision time:
  When the canonical record changed.

Projection time:
  When a view was generated or disclosed.
```

A system that uses one clock for all of them eventually makes historically impossible claims.

### Minimum semantic form

```text
TemporalAnchor
  target resource
  time kind
  value or interval
  precision
  timezone
  source or basis
  uncertainty status where needed
```

Common time kinds:

```text
EVENT_TIME

ASSERTION_TIME

TRANSACTION_TIME

VALID_TIME

FINDING_TIME

DECISION_TIME

EFFECTIVE_TIME

REVISION_TIME

PROJECTION_TIME

EXPIRY_TIME
```

### Canonical example

```text
Damage event:
  EVENT_TIME:
    2026-04-02, approximate

Contractor report:
  ASSERTION_TIME:
    2026-04-05

System ingestion:
  TRANSACTION_TIME:
    2026-04-06 14:22 CDT

Finding F-88:
  FINDING_TIME:
    2026-04-22

Decision D-11:
  DECISION_TIME:
    2026-04-23 09:14 CDT

Refund authority:
  EFFECTIVE_TIME:
    2026-04-23

Engineering correction:
  REVISION_TIME:
    2026-04-30
```

### What it preserves

```text
Temporal type.

Instant versus interval.

Precision.

Timezone.

Source basis.

Uncertainty.

Difference between past event and later knowledge.

Historical policy applicability.

As-of reconstruction.

Bitemporal and multitemporal analysis.
```

### What it does not establish

A time anchor does not establish:

```text
That the time is accurate.

That an asserted event time equals actual event time.

That a later correction changes what was known earlier.

That a current policy applied historically.

That an event caused another merely because it came first.
```

### Why it matters

Time controls accountability.

Without typed time, a system can accidentally claim:

```text
A Decision relied on evidence that arrived later.

A reviewer acted under a policy not yet active.

An authority was valid outside its mandate period.

A corrected fact was known before correction.

A customer received an explanation before it existed.
```

> **The system must know not only what it knows, but when it knew it—and which kind of knowing is at issue.**

### Cost

```text
More temporal fields or anchor records.

Interval handling.

Timezone discipline.

As-of query complexity.

Policy and authority versioning.

Data migration from legacy timestamp fields.

User-interface explanation complexity.
```

### When not to use

Do not over-model time for a genuinely immutable, low-consequence record with one clearly defined timestamp.

Even then, name the timestamp semantically.

```text
Better:
  measurement_recorded_at

Not:
  timestamp
```

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE temporal_anchor (
  temporal_anchor_id TEXT PRIMARY KEY,
  target_resource_id TEXT NOT NULL,
  time_kind TEXT NOT NULL,
  start_time TEXT NOT NULL,
  end_time TEXT,
  time_precision TEXT,
  timezone_name TEXT,
  certainty_status TEXT,
  basis_resource_id TEXT,
  recorded_at TEXT NOT NULL
);
```

#### Property graph

```cypher
(:Decision {id: "D-11"})
  -[:HAS_TIME {
    kind: "DECISION_TIME",
    value: "2026-04-23T09:14:00-05:00",
    precision: "minute",
    certainty: "confirmed"
  }]->
(:TemporalAnchor {id: "TA-Decision-11"})
```

For simple property-graph use, typed time fields can be properties, but the time kind must remain explicit:

```cypher
(:Decision {
  id: "D-11",
  decidedAt: "2026-04-23T09:14:00-05:00",
  effectiveAt: "2026-04-23T09:14:00-05:00"
})
```

#### RDF / semantic graph

```turtle
:decision11 sgf:hasTemporalAnchor :taDecision11 .

:taDecision11 a sgf:TemporalAnchor ;
  sgf:timeKind sgf:DecisionTime ;
  time:inXSDDateTime "2026-04-23T09:14:00-05:00"^^xsd:dateTime ;
  sgf:timePrecision sgf:Minute ;
  sgf:certaintyStatus sgf:Confirmed .
```

#### TypeDB

```typeql
define
temporal-anchor sub entity,
  owns temporal-anchor-id,
  owns time-kind,
  owns start-time,
  owns end-time,
  owns time-precision,
  owns timezone-name,
  owns certainty-status;

has-temporal-anchor sub relation,
  relates temporal-resource,
  relates temporal-anchor;
```

### Good-case query

```sql
SELECT
  target_resource_id,
  time_kind,
  start_time,
  end_time,
  time_precision,
  certainty_status
FROM temporal_anchor
WHERE target_resource_id IN ('F-88', 'D-11')
ORDER BY target_resource_id, time_kind;
```

Expected result:

```text
F-88 | FINDING_TIME  | 2026-04-22T15:20:00-05:00 | null | minute | confirmed
D-11 | DECISION_TIME | 2026-04-23T09:14:00-05:00 | null | minute | confirmed
D-11 | EFFECTIVE_TIME| 2026-04-23T09:14:00-05:00 | null | minute | confirmed
```

### Guard

```text
Guard:
  A Decision cannot rely on evidence, policy, authority, or Finding
  that was not available, valid, or effective at the Decision time,
  unless the Decision explicitly records a retrospective legal or
  procedural basis that permits it.
```

Illustrative SQL:

```sql
SELECT
  d.decision_id,
  d.decided_at,
  db.resource_id AS basis_resource_id,
  ta.start_time AS basis_available_at
FROM decision d
JOIN decision_basis db
  ON db.decision_id = d.decision_id
JOIN temporal_anchor ta
  ON ta.target_resource_id = db.resource_id
 AND ta.time_kind IN ('TRANSACTION_TIME', 'FINDING_TIME', 'EFFECTIVE_TIME')
WHERE ta.start_time > d.decided_at
  AND NOT EXISTS (
    SELECT 1
    FROM retrospective_basis_permission rbp
    WHERE rbp.decision_id = d.decision_id
      AND rbp.resource_id = db.resource_id
  );
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Create a denial Decision dated April 13.

2. Add a laboratory report received April 14 as if it were
   a basis for that April 13 Decision.

3. Run the guard.

4. Expect a violation.

5. Either:
   - remove the lab report from the original Decision basis, or
   - create a later reconsideration, Finding, and revised Decision.

6. Run the guard again.

7. Expect zero violations.
```

### Round-trip test

```text
Out:    the temporal_anchor rows, each carrying its time_kind, interval,
        precision, timezone, certainty status, and the recorded_at of
        the assertion itself.
Back:   rehydration answers "when did this happen, when did we learn it,
        and when did the institution accept it" from three rows instead
        of one column.
Result: same claim
Lost:   nothing in the ledger, and the load-bearing field is time_kind.
        Collapse DECISION_TIME and EFFECTIVE_TIME into one "date"
        property and the rows still match while the claim changes:
        rehydration returns "the refund took effect when the approval
        was issued", a sentence this card's own example separates by
        nothing but a label. The same holds downward — an approximate
        EVENT_TIME read back through an instant-typed edge becomes a date
        the source never asserted with that precision. Drop the anchor's
        own recorded_at and the as-of question loses its reference point,
        because a typed clock states when a thing happened, never when
        the system came to hold the statement about it.
```

### Provenance requirement

```text
Minimum:   time_kind, start_time, end_time where the claim is an
           interval, time_precision, and a basis for the value
Source:    the record that carried the time — a source document, an
           ingest, or a procedure that accepted a Finding. A clock the
           system read is the basis for a TRANSACTION_TIME and never
           for an EVENT_TIME.
Time:      recorded_at on the anchor, which is the transaction time of
           the assertion and not the time being asserted; the gap between
           the two is what an as-of query has to traverse
Identity:  target_resource_id resolves to the record the clock is
           about, and two anchors on different targets never share a
           time by implication
Absent ->  a record carrying one untyped timestamp degrades into a row
           whose date answers every temporal question at once. It is not
           a weakly timed record; it is a record asserting that its
           event time, its receipt time, and its acceptance time are the
           same instant, and the guard in this card has nothing to
           compare because both sides of the comparison are the same
           column.
```

### Common failure modes

1. Decision basis attached where the basis anchor time falls after the
   Decision's own DECISION_TIME, with no retrospective permission -> the
   Decision is recorded as having relied on material that did not yet
   exist -> the guard in this card returns the row
2. Time kinds collapsed into a single timestamp column -> the guard's
   join on time_kind matches nothing, so an impossible Decision returns
   zero rows and reads as compliant -> the guard in this card returns no
   row at all, which is the failure that looks like success
3. Timezone dropped on either side of the comparison -> a basis received
   at 21:00 CDT on April 12 is stored as 21:00 and a Decision taken at
   09:00 the next morning as 09:00 -> the guard in this card returns the
   row, five hours early

### Canonical objects

```text
Creates:   temporal_anchor, one row per clock per target
Requires:  the target record — a source document, an ingest event, a
           Finding, a Decision, or an authority grant — and the basis
           that carries the time; this pattern types a clock and never
           invents one
Touches:   the target's own date fields, which it annotates rather than
           replaces; and the retrospective basis permission rows the
           guard excepts, which it reads and does not grant
```

### Walkthrough

#### Input timeline

```text
April 2:
  Damage occurs.

April 5:
  Contractor reports flood as likely cause.

April 6:
  System ingests report.

April 12:
  Reviewer accepts Finding that water exposure is likely.

April 13:
  Denial Decision issued.

April 14:
  Laboratory result indicates manufacturing defect.

April 22:
  Appeals reviewer accepts revised Finding.

April 23:
  Refund Decision issued.
```

#### Pattern-based treatment

```text
1. Record each time with its kind.

2. Preserve that the April 13 denial could not rely on the
   April 14 laboratory result.

3. Preserve that the April 22 revised Finding is a later
   institutional acceptance, not a fact known on April 13.

4. Preserve the April 23 refund as a new Decision with its own
   policy and authority validation.

5. Answer historical questions correctly:
   “What was the basis of the original denial?”
   “What changed during appeal?”
   “What did the institution know at each point?”
```

### FAQ

#### Is valid time the same as event time?

No. Event time is when something happened. Valid time is when a claim, policy, authority, or record is intended to apply. For example, a policy can be issued on January 1 but be effective from February 1.

#### Do all resources need every clock?

No. Use the minimum sufficient time kinds for the resource and its consequences. A Decision often needs decision and effective time; a source report often needs assertion and transaction time; a correction needs revision time.

#### Can time be uncertain?

Yes. Preserve approximate, interval, estimated, unknown, or disputed time. Do not fabricate precision.

### Related patterns

```text
Required by:
  P-15 Conflict and Supersession
  P-16 Authority Reference
  P-17 Finding Record
  P-18 Decision Record
  P-20 Correction and Supersession Row

Often paired with:
  P-21 Retraction, Deletion, and Redaction Split
  P-22 Transition Receipt
```

***

## P-20 — Correction and Supersession Row
### Change the Record Without Rewriting the Past

#### Classification

```text
Family:
  Time and Lifecycle

Pattern type:
  Correction and historical-continuity pattern

Primary transition protected:
  Prior resource → governed successor resource

Unauthorized transition refused:
  Update-in-place → erased semantic history
```

### One-line purpose

Record a correction, revision, replacement, or supersession as an explicit transition between addressable resources.

### Trigger

Use this pattern when:

```text
A claim is corrected.

A Finding is revised.

A Decision is reversed or amended.

A source document version changes.

A policy interpretation is updated.

An identity assignment changes.

A grounding is re-evaluated.

A record was entered incorrectly.

A new authoritative source replaces an earlier one.

A model output is recomputed under a new version.
```

### Problem

A system stores:

```text
Finding:
  Water exposure likely.
```

Later evidence changes the conclusion.

A weak system edits the Finding:

```text
Finding:
  Manufacturing defect likely.
```

The database is now current, but the system has lost:

```text
What the original Finding said.

When it was accepted.

Why it changed.

Who authorized the change.

What evidence caused the revision.

What Decision relied on the older Finding.

Which projections must be updated.

Whether the old record was wrong, incomplete, expired, or merely superseded.
```

### Why the simple model fails

Mutable updates are operationally convenient but semantically destructive.

A historical system needs to distinguish:

```text
Source correction:
  The source author corrects a statement.

Data correction:
  The system transcribed or parsed something incorrectly.

Finding supersession:
  An authority accepts a new institutional conclusion.

Decision amendment:
  An action changes or is reversed.

Policy revision:
  The governing rule changes.

Projection refresh:
  A derived output is regenerated without changing the canonical basis.
```

These transitions have different consequences and must not all be represented as `updated_at`.

### Minimum semantic form

```text
SupersessionRecord
  prior resource
  successor resource
  transition type
  reason
  basis
  authority
  effective time
  transaction time
  status
  scope
  affected projections or downstream dependencies
```

### Canonical example

```text
Prior Finding:
  F-01
  Water exposure likely.
  accepted April 12.

Successor Finding:
  F-02
  Manufacturing defect likely.
  accepted April 22.

Supersession record:
  SR-14

Type:
  FINDING_SUPERSESSION

Reason:
  Newly reviewed laboratory measurement and appeals review.

Basis:
  E-02 laboratory result
  appeals procedure AP-3

Authority:
  Appeals Board AB-1

Effective:
  April 22.

Scope:
  Warranty claim WC-44.

Status:
  active.
```

### What it preserves

```text
Prior state.

Successor state.

Transition type.

Reason.

Authority.

Evidence or policy basis.

Time.

Scope.

Current and historical standing.

Downstream impact.
```

### What it does not establish

A Correction and Supersession Row does not establish:

```text
That the prior resource was fraudulent or unreasonable.

That the successor applies outside its stated scope.

That all past Decisions are automatically invalid.

That a corrected source changes what was known before correction.

That all projections have been refreshed.
```

### Why it matters

This pattern makes history reconstructable.

It allows the system to answer:

```text
What did we believe then?

Why did that change?

Who changed it?

What evidence was newly available?

Which Decision was amended?

Which customer notice was generated under the older basis?

Which current outputs must be regenerated?
```

### Cost

```text
Append-only or versioned storage.

Dependency tracking.

Current-state resolution logic.

Supersession chain queries.

Migration discipline.

Operational processes for correction authority.
```

### When not to use

Do not create correction rows for purely technical cache refreshes or regenerated indexes that do not alter semantic content or standing.

Use a Transition Receipt for those operational changes.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE correction_supersession (
  supersession_id TEXT PRIMARY KEY,
  prior_resource_id TEXT NOT NULL,
  successor_resource_id TEXT NOT NULL,
  transition_type TEXT NOT NULL,
  reason_text TEXT NOT NULL,
  basis_resource_id TEXT,
  authority_grant_id TEXT,
  effective_at TEXT NOT NULL,
  recorded_at TEXT NOT NULL,
  scope_description TEXT,
  transition_status TEXT NOT NULL
);

CREATE TABLE supersession_impact (
  supersession_id TEXT NOT NULL REFERENCES correction_supersession(supersession_id),
  affected_resource_id TEXT NOT NULL,
  impact_type TEXT NOT NULL,
  impact_status TEXT NOT NULL,
  PRIMARY KEY (supersession_id, affected_resource_id)
);
```

#### Property graph

```cypher
(:Finding {id: "F-02"})
  -[:SUPERSEDES {
    id: "SR-14",
    transitionType: "FINDING_SUPERSESSION",
    reason: "New laboratory measurement and appeals review",
    effectiveAt: "2026-04-22",
    authorityGrantId: "AG-Appeals-1"
  }]->
(:Finding {id: "F-01"})
```

#### RDF / semantic graph

```turtle
:supersession14 a sgf:CorrectionSupersession ;
  sgf:priorResource :finding01 ;
  sgf:successorResource :finding02 ;
  sgf:transitionType sgf:FindingSupersession ;
  sgf:reasonText "New laboratory measurement and appeals review" ;
  sgf:basedOn :evidence02 ;
  sgf:authorizedBy :appealsGrant1 ;
  sgf:effectiveAt "2026-04-22"^^xsd:dateTime ;
  sgf:transitionStatus sgf:Active .
```

#### TypeDB

```typeql
define
correction-supersession sub relation,
  relates prior-resource,
  relates successor-resource,
  relates authority-grant,
  relates basis-resource,
  owns transition-type,
  owns reason-text,
  owns effective-at,
  owns recorded-at,
  owns transition-status;
```

### Good-case query

```sql
SELECT
  cs.supersession_id,
  cs.transition_type,
  cs.prior_resource_id,
  cs.successor_resource_id,
  cs.reason_text,
  cs.effective_at,
  cs.transition_status
FROM correction_supersession cs
WHERE cs.prior_resource_id = 'F-01'
ORDER BY cs.effective_at;
```

### Guard

```text
Guard:
  Every correction or supersession must identify a prior resource,
  successor resource, transition type, reason, basis, authority,
  effective time, and status. The prior and successor may not be
  the same resource, and the graph may not contain cycles.
```

```sql
SELECT supersession_id
FROM correction_supersession
WHERE prior_resource_id IS NULL
   OR successor_resource_id IS NULL
   OR prior_resource_id = successor_resource_id
   OR transition_type IS NULL
   OR reason_text IS NULL
   OR basis_resource_id IS NULL
   OR authority_grant_id IS NULL
   OR effective_at IS NULL
   OR transition_status <> 'active';
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Update Finding F-01 in place without creating a successor.
2. Run a change-detection fixture that compares historical snapshots.
3. Expect a failure because the accepted conclusion changed without
   an explicit supersession record.

Then:

1. Create F-02 and a supersession record that omits reason.
2. Run the completeness guard.
3. Expect a violation.
4. Add the documented reason and basis.
5. Run the guard again.
6. Expect zero violations.
```

### Round-trip test

```text
Out:    the correction_supersession row and its supersession_impact rows,
        each link carrying prior, successor, type, reason, basis,
        authority, effective_at, recorded_at, and scope.
Back:   rehydration walks successor-to-prior and reconstructs what was in
        force on any date inside the chain.
Result: same claim
Lost:   nothing, and the load-bearing field is effective_at. Project the
        edge carrying recorded_at alone and the round trip returns a
        change that took force when the paperwork was filed. The two can
        be far apart — a board that decides in April and records in June,
        a policy revision effective in January and published the previous
        December — and that gap is exactly the period an as-of query has
        to get right. With only recorded_at, a query for the intervening
        date returns the successor's position on a day the institution
        still held the prior one, and the projected rows show nothing
        that would let a reader see the substitution.
```

### Provenance requirement

```text
Minimum:   prior_resource_id, successor_resource_id, transition_type,
           reason_text, basis_resource_id, authority_grant_id,
           effective_at, and transition_status — the eight the guard
           above enumerates
Source:    the reviewer who wrote the reason and the principal holding
           the grant. These are two writers, and the successor's author
           is neither of them: a correction is a claim about why the
           institution moved, not a claim about the new content
Time:      effective_at, when standing changed, and recorded_at, when
           the row was written. Neither derives from the other, and the
           first is the only one an as-of query can use
Identity:  both endpoints resolve to canonical ids, and the grant
           resolves to a principal rather than to a role title
Absent ->  a correction with no impact rows degrades into a change whose
           reach is unknown. It does not degrade to "a change with no
           downstream effect"; that is an assertion, and the projections
           still serving the prior Finding under the successor's
           authority are the reason these rows have to be written. A
           correction with no basis is a second absence with a different
           shape: the institution moved for a reason no one recorded, and
           the successor's own grant cannot repair it, because a grant
           says who may accept and never why.
```

### Common failure modes

1. Reason omitted -> the institution's position changes and no one can
   say what caused it, which is the whole content of a correction
   -> the guard in this card returns the row
2. Authority omitted -> the successor takes over current standing with
   no principal who accepted the move -> the guard in this card returns
   the row
3. A finding reinstated after a later finding supersedes it, closing
   A -> B -> A -> the chain has no starting point and no date resolves
   -> the cycle prohibition in this card's guard returns the row
4. The record edited in place, so that no supersession row exists at all
   -> the accepted conclusion changes with no transition to walk back
   -> the guard in this card has no row to return, which is how this
      defect presents as compliance

### Canonical objects

```text
Creates:   correction_supersession, and the supersession_impact rows
           that declare what the change reached
Requires:  the prior and successor records, and an authority grant whose
           permitted action covers the transition; this pattern may cite
           a grant and may never mint or extend one
Touches:   the prior resource's current standing, and the projections
           named in supersession_impact, which it declares and does not
           regenerate
```

### Walkthrough

#### Input

```text
Original Finding:
  “Water exposure likely.”

New evidence:
  Laboratory measurement indicates internal electrical fault.

Appeals review:
  Finds original review did not consider lab result.
```

#### Pattern-based treatment

```text
1. Leave the original Finding intact.

2. Create the new evidence record and source basis.

3. Create a new appeals Finding.

4. Record a correction/supersession transition:
   original Finding → appeals Finding.

5. Record:
   reason,
   evidence basis,
   authority,
   effective time,
   scope.

6. Identify impacted Decisions:
   original denial,
   customer explanation,
   payment workflow.

7. Create a new Decision or Decision amendment rather than
   editing the prior denial in place.

8. Regenerate governed projections where policy requires.
```

### FAQ

#### Is supersession always one-to-one?

No. One Finding may be superseded by several scoped successors, or several earlier claims may be consolidated into one successor. The transition record must clearly state the scope.

#### Can a source version supersede an earlier document without changing every extracted claim?

Yes. Version the source artifact and analyze impact claim by claim. Do not assume a newer document invalidates all prior extractions.

#### Does correction delete the old record?

No. Correction changes current standing; it should preserve the old record and its historical use unless a separate deletion rule applies.

### Related patterns

```text
Requires:
  P-19 Multi-Clock Time Anchor
  P-15 Conflict and Supersession

Often paired with:
  P-21 Retraction, Deletion, and Redaction Split
  P-22 Transition Receipt
  P-24 Projection Fidelity Contract

Impacts:
  P-17 Finding Record
  P-18 Decision Record
  P-27 Progressive Explanation Ladder
```

***

## P-21 — Retraction, Deletion, and Redaction Split
### Do Not Treat Withdrawal, Erasure, and Withholding as the Same Act

#### Classification

```text
Family:
  Time and Lifecycle

Pattern type:
  Lifecycle and disclosure-separation pattern

Primary transition protected:
  Record lifecycle event → semantically distinct disposition

Unauthorized transition refused:
  “Remove it” → one irreversible, ambiguous operation
```

### One-line purpose

Distinguish a claim being withdrawn, a record being deleted, and content being withheld from a particular audience or projection.

### Trigger

Use this pattern when a user, source, policy, legal process, retention rule, or security requirement says:

```text
Remove this.

Correct this.

Withdraw this statement.

Delete this record.

Hide this from the customer.

Redact personal information.

Do not expose this evidence.

Purge this after retention expires.

Revoke access.

Suppress this result.
```

### Problem

“Delete” is often used for several fundamentally different actions.

```text
A witness retracts a statement.

A parser created an invalid duplicate record.

A customer-facing explanation must hide protected third-party data.

A legal retention rule requires deletion after a period.

A source document must be removed from an index but retained in audit storage.

A policy clause expires.

A Finding is superseded.
```

If the system uses one flag:

```text
deleted = true
```

it cannot tell what happened or what remains relevant.

### Why the simple model fails

A single deletion state collapses:

```text
Retraction:
  The source or actor withdraws a claim, but the claim and withdrawal
  history remain relevant.

Deletion:
  The canonical record must be removed or rendered irrecoverable
  according to a legitimate deletion policy.

Redaction:
  The record remains canonical, but certain content must not be
  shown in a particular projection or context.

Suppression:
  A result is not returned in a search or output due to policy,
  scope, or workflow state.

Expiration:
  A rule, authority, or value is no longer active after a date.

Supersession:
  A record remains historical but no longer governs current use.
```

These are different transitions with different audit, privacy, and projection effects.

### Minimum semantic form

```text
LifecycleDisposition
  target resource
  disposition type
  reason
  authority or policy basis
  effective time
  scope
  retention or recoverability condition
  projection impact
  status
```

Disposition types:

```text
RETRACT

DELETE

REDACT

SUPPRESS

EXPIRE

ARCHIVE

QUARANTINE

RESTRICT_ACCESS
```

### Canonical example

```text
Claim:
  C-77
  Customer alleges delivery damage.

Retraction:
  Customer later states:
  “I withdraw the allegation; I found the damage occurred after delivery.”

Disposition:
  type: RETRACT
  target: C-77
  reason: source withdrew claim
  source basis: later customer statement
  effective: 2026-05-02
  status: active

Result:
  C-77 remains in history.
  It is not used as an active basis without considering retraction.
```

A separate redaction example:

```text
Internal engineering note:
  Contains third-party employee names.

Disposition:
  type: REDACT
  scope: customer-facing explanation
  reason: privacy policy PR-9
  target: employee-name spans
  canonical record: retained
```

### What it preserves

```text
Lifecycle act type.

Reason.

Authority or policy basis.

Scope.

Effective time.

Historical record.

Disclosure impact.

Retention condition.

Difference between canonical removal and projection withholding.
```

### What it does not establish

This pattern does not establish:

```text
That a retracted claim was false.

That deletion is legally justified.

That redacted material cannot be disclosed under another authorized scope.

That a superseded claim is erased.

That expiration invalidates historical Decisions.
```

### Why it matters

This pattern prevents two dangerous errors:

```text
1. Destroying evidence of what was said when only a display
   restriction was needed.

2. Continuing to expose or act on material after it was withdrawn,
   expired, or restricted.
```

It also enables a system to explain:

```text
“This source claim was withdrawn on May 2.”

“This material is not shown in this customer view because it contains
protected third-party information.”

“This record was deleted under retention policy R-8.”

These explanations are not interchangeable.
```

### Cost

```text
Lifecycle policy modeling.

Projection-specific redaction logic.

Retention workflows.

Audit versus privacy balancing.

Encryption and deletion capabilities.

Access-control integration.

Legal and regulatory review.
```

### When not to use

Do not introduce a lifecycle disposition for every minor presentation edit or harmless cache invalidation.

Use it when the act changes semantic standing, canonical existence, access, retention, or disclosure.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE lifecycle_disposition (
  disposition_id TEXT PRIMARY KEY,
  target_resource_id TEXT NOT NULL,
  disposition_type TEXT NOT NULL,
  reason_text TEXT NOT NULL,
  policy_resource_id TEXT,
  authority_grant_id TEXT,
  effective_at TEXT NOT NULL,
  scope_description TEXT,
  recoverability_status TEXT,
  disposition_status TEXT NOT NULL
);

CREATE TABLE disposition_projection_impact (
  disposition_id TEXT NOT NULL REFERENCES lifecycle_disposition(disposition_id),
  projection_id TEXT NOT NULL,
  impact_type TEXT NOT NULL,
  PRIMARY KEY (disposition_id, projection_id)
);
```

#### Property graph

```cypher
(:LifecycleDisposition {
  id: "LD-77",
  type: "REDACT",
  reason: "Protected third-party personal information",
  scope: "customer-facing-explanation",
  effectiveAt: "2026-05-02",
  status: "active"
})
  -[:APPLIES_TO]->
(:SourceSpan {id: "SP-InternalNote-4"})
```

#### RDF / semantic graph

```turtle
:disposition77 a sgf:LifecycleDisposition ;
  sgf:dispositionType sgf:Redact ;
  sgf:targetResource :internalNoteSpan4 ;
  sgf:reasonText "Protected third-party personal information" ;
  sgf:scopeDescription "customer-facing explanation" ;
  sgf:effectiveAt "2026-05-02"^^xsd:date ;
  sgf:dispositionStatus sgf:Active .
```

#### TypeDB

```typeql
define
lifecycle-disposition sub relation,
  relates target-resource,
  relates policy,
  relates authority-grant,
  owns disposition-type,
  owns reason-text,
  owns effective-at,
  owns scope-description,
  owns disposition-status;
```

### Good-case query

```sql
SELECT
  ld.target_resource_id,
  ld.disposition_type,
  ld.reason_text,
  ld.scope_description,
  ld.effective_at,
  ld.recoverability_status,
  ld.disposition_status
FROM lifecycle_disposition ld
WHERE ld.target_resource_id = 'C-77'
ORDER BY ld.effective_at;
```

### Guard

```text
Guard:
  A redaction must not delete canonical source history; a deletion must
  identify a valid deletion basis; a retraction must preserve the prior
  claim and link to the withdrawing source; and a restricted resource
  must not appear in a projection outside its authorized scope.
```

Illustrative checks:

```sql
-- Redaction cannot be modeled as canonical deletion.
SELECT ld.disposition_id
FROM lifecycle_disposition ld
JOIN resource r
  ON r.resource_id = ld.target_resource_id
WHERE ld.disposition_type = 'REDACT'
  AND r.canonical_status = 'deleted';

-- Retraction requires source basis.
SELECT disposition_id
FROM lifecycle_disposition
WHERE disposition_type = 'RETRACT'
  AND policy_resource_id IS NULL
  AND authority_grant_id IS NULL;

-- Restricted material must not surface in a prohibited projection.
SELECT p.resource_id, p.projection_id
FROM projection_membership p
JOIN lifecycle_disposition ld
  ON ld.target_resource_id = p.resource_id
WHERE ld.disposition_type IN ('REDACT', 'SUPPRESS', 'RESTRICT_ACCESS')
  AND ld.disposition_status = 'active'
  AND p.projection_id = ld.scope_description;
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Mark an internal note as REDACT for customer-facing output.

2. Generate a customer projection that still includes the note.

3. Run the projection guard.

4. Expect a violation.

5. Apply the redaction rule in the ProjectionContract.

6. Regenerate the projection.

7. Run the guard again.

8. Expect zero violations.
```

### Round-trip test

```text
Out:    the lifecycle_disposition row, its disposition_type, reason,
        policy or authority basis, effective_at, scope, and
        recoverability_status, plus the disposition_projection_impact rows
        naming the projections the act reaches.
Back:   rehydration reconstructs the act — what was withdrawn, erased, or
        withheld, from whom, and under which rule.
Result: same claim
Lost:   nothing, and the load-bearing fields are disposition_type and
        scope. A projection that returns "this note is restricted" as a
        single flag round-trips to a note that never contained the
        sentence, and a reader cannot tell a withheld span from a span
        that was never written. That difference is the whole content of a
        redaction: one is a canonical record carrying a disclosure limit,
        the other is an erasure wearing a record's address. The reverse
        projection has to return the span boundaries, and a DELETE has to
        return recoverability_status, because a tombstone and an erasure
        are different guarantees and a round trip that returns the first
        as the second overstates the deletion that actually occurred.
```

### Provenance requirement

```text
Minimum:   target_resource_id, disposition_type, reason_text, a policy
           or authority basis, effective_at, and disposition_status, with
           recoverability_status wherever the type is DELETE
Source:    the actor whose act it is — the source that withdrew the claim,
           the retention or privacy policy that compelled the act, or the
           principal who ordered it. For a RETRACT this is the withdrawing
           source, which is a different record from the one withdrawn
Time:      effective_at, the moment standing, access, or retention
           changed, and not the moment the disposition was written
Identity:  the target resolves to a canonical id, and a REDACT names the
           spans it covers rather than the document that contains them
Absent ->  a RETRACT with neither a policy nor a grant degrades into a
           claim withdrawn by an unrecorded hand. It does not become
           "withdrawn informally" or "withdrawn by the claimant": the link
           to the withdrawing source is what distinguishes a retraction
           from a deletion, and without it the record is an erasure that
           kept its text. A DELETE with no deletion basis is a different
           absence again, and this card's guard names it separately.
```

### Common failure modes

1. REDACT recorded and the target's canonical_status set to deleted ->
   a privacy display limit executed as an erasure, taking the evidence
   behind an accepted Finding with it -> the redaction check in this
   card's guard returns the row
2. RETRACT written with no policy and no grant -> a claim leaves current
   use and no record says who withdrew it or under what authority
   -> the retraction check in this card's guard returns the row
3. Scope recorded as the containing document rather than the projection
   the restriction governs -> the check compares membership against a
   projection that does not exist, so the redacted note keeps appearing
   in the customer view -> the projection check in this card's guard
   returns no row at all, which is the failure that looks like success

### Canonical objects

```text
Creates:   lifecycle_disposition, and disposition_projection_impact rows
           naming the projections each act reaches
Requires:  the target resource, and a policy or authority grant covering
           the disposition; this pattern may cite a grant and may never
           create one
Touches:   the target's canonical_status and its projection membership,
           which it annotates; and the source span a REDACT names, whose
           text it never edits
```

### Walkthrough

#### Input

```text
Internal engineering note:
  “Employee R. Smith observed that the customer may have stored
  the product in standing water.”

Customer explanation is required.
```

#### Weak path

```text
Delete the entire engineering note.
```

This destroys potentially relevant evidence and audit history.

#### Pattern-based path

```text
1. Preserve the canonical engineering note and source span.

2. Determine whether the note is evidence, an assessment,
   or an unresolved allegation.

3. Create a REDACT disposition for employee identity and protected
   internal material in customer-facing projections.

4. Allow authorized internal reviewers to inspect the canonical note.

5. Generate customer language that reflects only permitted,
   qualified content.

6. Preserve a projection receipt showing that the restricted
   content was omitted under the applicable contract.
```

### FAQ

#### Is redaction reversible?

Potentially, depending on policy and authorization. The canonical record may remain intact while different projections have different visibility rules.

#### Is a retraction a deletion request?

Not usually. A retraction changes the standing of a statement; it does not necessarily remove the historical fact that the statement was made.

#### Can a deleted record remain in audit logs?

This depends on legal, privacy, security, and retention rules. The architecture should distinguish cryptographic erasure, tombstones, minimal deletion receipts, and restricted audit metadata rather than assuming one universal answer.

### Related patterns

```text
Requires:
  P-19 Multi-Clock Time Anchor
  P-24 Projection Fidelity Contract
  P-25 ProjectionContract

Often paired with:
  P-20 Correction and Supersession Row
  P-22 Transition Receipt
  P-27 Progressive Explanation Ladder
```

***

## P-22 — Transition Receipt
### Leave a Verifiable Trace of Every Consequential Change

#### Classification

```text
Family:
  Time and Lifecycle

Pattern type:
  Operational accountability pattern

Primary transition protected:
  Semantic or institutional change → inspectable execution record

Unauthorized transition refused:
  State change → unexplained history
```

### One-line purpose

Record what consequential transformation occurred, what it consumed, what it produced, under which profile and rules, at what time, with what validation result and declared loss.

### Trigger

Use this pattern when a process:

```text
Compiles source text into canonical claims.

Imports structured records.

Resolves identity.

Accepts a grounding.

Applies ontology inference.

Creates a Finding.

Issues a Decision.

Supersedes a record.

Generates a projection.

Redacts output.

Migrates semantic data.

Executes an automated policy rule.

Runs a model that affects a consequential record.
```

### Problem

A system state changes.

```text
A claim appears.

A candidate becomes accepted.

A Finding is created.

A Decision changes.

A customer output is generated.

A graph projection updates.
```

A reviewer asks:

```text
What process created this?

Which inputs did it use?

What profile and vocabulary version were active?

Which model or rules ran?

What validations passed or failed?

What semantic loss occurred?

What output was generated for whom?

Can this be reproduced or challenged?
```

Without a receipt, the system can show current state but not the accountable transition that produced it.

### Why the simple model fails

Application logs are often insufficient.

They may be:

```text
Ephemeral.

Unstructured.

Incomplete.

Separated from canonical data.

Unavailable to reviewers.

Unable to link inputs, outputs, rules, and validation.

Focused on technical events rather than semantic consequence.
```

An `updated_at` field shows that something changed. It does not show the governed act that changed it.

### Minimum semantic form

```text
TransitionReceipt
  receipt_id
  transition type
  initiator: person, system, or workflow
  input resources
  output resources
  active profile and versions
  method, rule, model, or code version
  time
  authority where required
  validation results
  declared loss
  status
  error or exception references
```

### Canonical example

```text
Receipt:
  TR-2026-04-22-17

Transition:
  CREATE_FINDING

Inputs:
  Evidence E-01, E-02, E-03
  Profile WarrantyClaimsProfile v3.0
  Procedure Q-17

Outputs:
  Finding F-88

Initiator:
  Quality reviewer A. Rao

Authority:
  AG-42

Validation:
  Evidence trace present
  Authority active
  Required roles valid
  No unresolved mandatory conflict

Result:
  succeeded

Loss:
  none at canonical stage

Time:
  2026-04-22 15:20 CDT
```

### What it preserves

```text
Transition identity.

Inputs and outputs.

Initiator.

Profile and vocabulary version.

Method or model version.

Authority.

Validation outcomes.

Errors and exceptions.

Declared loss.

Execution time.

Reproducibility path.
```

### What it does not establish

A Transition Receipt does not establish:

```text
That the transition was substantively correct.

That the inputs were true.

That all possible evidence was considered.

That the output is permitted for every audience.

That a validation suite is complete.

That a successful technical run is a valid institutional act
without authority and profile basis.
```

### Why it matters

The receipt turns a system from:

```text
Here is the current record.
```

into:

```text
Here is how this record came to exist, under which rules,
from which inputs, with which checks, at which time,
and with what declared information loss.
```

That is the operational form of semantic accountability.

### Cost

```text
Receipt storage.

Input-output lineage capture.

Version discipline.

Validation instrumentation.

Potential volume at high throughput.

Retention and access controls.

Operational design for failed or partial transitions.
```

### When not to use

Do not create full receipts for trivial, non-consequential UI state changes or local caches.

Use them for transitions that change semantic standing, institutional status, disclosure, or action.

### Implementation shape

#### UMS / relational schema

```sql
CREATE TABLE transition_receipt (
  receipt_id TEXT PRIMARY KEY,
  transition_type TEXT NOT NULL,
  initiator_resource_id TEXT,
  profile_id TEXT,
  profile_version TEXT,
  method_reference TEXT,
  authority_grant_id TEXT,
  started_at TEXT NOT NULL,
  completed_at TEXT,
  receipt_status TEXT NOT NULL,
  declared_loss TEXT,
  error_reference TEXT
);

CREATE TABLE receipt_input (
  receipt_id TEXT NOT NULL REFERENCES transition_receipt(receipt_id),
  resource_id TEXT NOT NULL,
  input_role TEXT,
  PRIMARY KEY (receipt_id, resource_id)
);

CREATE TABLE receipt_output (
  receipt_id TEXT NOT NULL REFERENCES transition_receipt(receipt_id),
  resource_id TEXT NOT NULL,
  output_role TEXT,
  PRIMARY KEY (receipt_id, resource_id)
);

CREATE TABLE receipt_validation (
  receipt_id TEXT NOT NULL REFERENCES transition_receipt(receipt_id),
  validation_name TEXT NOT NULL,
  validation_result TEXT NOT NULL,
  details TEXT,
  PRIMARY KEY (receipt_id, validation_name)
);
```

#### Property graph

```cypher
(:TransitionReceipt {
  id: "TR-2026-04-22-17",
  type: "CREATE_FINDING",
  profile: "WarrantyClaimsProfile-v3",
  method: "Procedure-Q-17",
  status: "succeeded",
  startedAt: "2026-04-22T15:14:00-05:00",
  completedAt: "2026-04-22T15:20:00-05:00",
  declaredLoss: "none"
})
  -[:INPUT {role: "evidence"}]->
(:Evidence {id: "E-02"})

(:TransitionReceipt {id: "TR-2026-04-22-17"})
  -[:OUTPUT {role: "finding"}]->
(:Finding {id: "F-88"})
```

#### RDF / semantic graph

```turtle
:receipt17 a sgf:TransitionReceipt ;
  sgf:transitionType sgf:CreateFinding ;
  sgf:usedProfile :warrantyClaimsProfileV3 ;
  sgf:methodReference "Procedure-Q-17" ;
  sgf:usedAuthority :authorityGrant42 ;
  prov:used :evidence01, :evidence02, :evidence03 ;
  prov:generated :finding88 ;
  sgf:receiptStatus sgf:Succeeded ;
  sgf:declaredLoss "none" ;
  prov:endedAtTime "2026-04-22T15:20:00-05:00"^^xsd:dateTime .
```

#### TypeDB

```typeql
define
transition-receipt sub entity,
  owns receipt-id,
  owns transition-type,
  owns profile-id,
  owns profile-version,
  owns method-reference,
  owns receipt-status,
  owns declared-loss,
  owns started-at,
  owns completed-at;

receipt-input sub relation,
  relates receipt,
  relates input-resource,
  owns input-role;

receipt-output sub relation,
  relates receipt,
  relates output-resource,
  owns output-role;
```

### Good-case query

```sql
SELECT
  tr.receipt_id,
  tr.transition_type,
  tr.profile_id,
  tr.profile_version,
  tr.method_reference,
  tr.receipt_status,
  ri.resource_id AS input_resource,
  ro.resource_id AS output_resource
FROM transition_receipt tr
LEFT JOIN receipt_input ri
  ON ri.receipt_id = tr.receipt_id
LEFT JOIN receipt_output ro
  ON ro.receipt_id = tr.receipt_id
WHERE tr.receipt_id = 'TR-2026-04-22-17';
```

### Guard

```text
Guard:
  Every consequential output—accepted grounding, Finding, Decision,
  supersession, or governed projection—must have a successful receipt
  naming its inputs, output, active profile, method or procedure,
  validation result, and any declared loss.
```

```sql
SELECT r.resource_id, r.resource_type
FROM consequential_resource r
LEFT JOIN receipt_output ro
  ON ro.resource_id = r.resource_id
LEFT JOIN transition_receipt tr
  ON tr.receipt_id = ro.receipt_id
WHERE tr.receipt_id IS NULL
   OR tr.receipt_status <> 'succeeded'
   OR tr.profile_id IS NULL
   OR tr.method_reference IS NULL;
```

Expected result:

```text
0 rows
```

### Prove it can fire

```text
1. Insert an accepted Finding directly into the canonical store
   without a transition receipt.

2. Run the guard.

3. Expect one violation.

4. Create a receipt that identifies:
   inputs,
   reviewer,
   authority,
   profile,
   procedure,
   validations,
   output Finding.

5. Run the guard again.

6. Expect zero violations.
```

### Round-trip test

```text
Out:    the transition_receipt row together with its receipt_input,
        receipt_output, and receipt_validation rows — the whole set, not
        the output edges alone.
Back:   rehydration reconstructs the act: what went in, what came out,
        under which profile and method, and which checks ran.
Result: same claim
Lost:   the inputs, if the projection carries the receipt as a single
        node on the output. The Finding rehydrates and the evidence that
        produced it does not, and the round trip returns an accepted
        institutional conclusion with nothing under it — well-formed,
        attributable, and unexplained, which is the current state with no
        accountable transition that this card's Problem section names.
        The same applies to declared_loss. A projection receipt that
        drops it rehydrates a customer explanation as carrying the whole
        record when it in fact carried a governed subset, and the
        omission stops being inspectable.
```

### Provenance requirement

```text
Minimum:   receipt_id, transition_type, the input and output resource
           rows, profile_id with profile_version, method_reference,
           started_at, receipt_status, and declared_loss — the last
           recorded as an explicit value in either direction, since "no
           loss declared" and "loss not recorded" are different states
Source:    the governed transition that emitted it. Human approval,
           review, and authority appear as initiators and inputs inside
           the receipt; the reviewer who later reads it never authors it
Time:      started_at and completed_at, which bracket the act and are the
           only basis for ordering two transitions that touch the same
           record
Identity:  every input and output resolves to a canonical id, so the
           receipt joins to records rather than to names
Absent ->  a consequential output with no receipt degrades into a record
           that exists without a history. It does not degrade to "trusted
           by convention"; it is a current state that cannot be walked
           back, and this card's guard exists to keep that state from
           becoming a Finding with nothing behind it.
```

### Common failure modes

1. Accepted Finding written directly into the canonical store with no
   receipt -> an institutional conclusion whose basis, profile, and
   method are all unrecoverable -> the guard in this card returns the row
2. Receipt present but profile_id null, because the transition ran
   outside any profile and was recorded anyway -> the act is governed by
   nothing while the receipt reads as though a profile applied
   -> the guard in this card returns the row
3. Receipt_status written as 'succeeded' before the validations are
   known, because the same process both performs and reports the
   transition -> a run whose checks never completed is recorded as one
   whose checks passed -> the guard in this card returns no row at all,
   which is the failure that looks like success

### Canonical objects

```text
Creates:   transition_receipt, and its receipt_input, receipt_output, and
           receipt_validation rows
Requires:  the resources named as inputs and outputs, and an active
           profile with a version; this pattern records which profile
           governed a transition and may never supply one
Touches:   the output resource, by reference — the receipt describes the
           act and does not own the record the act produced
```

### Walkthrough

#### Input

```text
A new laboratory result enters the system and changes an appeal outcome.
```

#### Pattern-based treatment

```text
1. Create receipt for structured-record compilation:
   laboratory record → evidence item.

2. Create receipt for evidence review:
   evidence bundle → appeals Finding.

3. Create receipt for supersession:
   original Finding → revised Finding.

4. Create receipt for Decision:
   revised Finding + policy + authority → refund approval.

5. Create receipt for customer projection:
   Decision + disclosure rules → customer explanation.

6. Use receipts to answer:
   Which step changed the disposition?
   Which profile governed the output?
   Which checks passed?
   Which inputs were used?
   What content was intentionally omitted?
```

### FAQ

#### Are receipts the same as audit logs?

Receipts are structured, semantic, and linked to canonical inputs and outputs. They can be implemented using audit-log infrastructure, but ordinary logs rarely provide the semantic lineage and governance context required.

#### Must a human create every receipt?

No. Receipts should be generated automatically by governed transitions. Human approval, review, or authority can be captured as inputs or signatures within the receipt.

#### Can a failed transition have a receipt?

Yes. Failed and partial transitions should often have receipts, particularly when they create review obligations, attempted outputs, or security-relevant events.

### Related patterns

```text
Requires:
  P-11 Semantic Profile
  P-19 Multi-Clock Time Anchor

Often paired with:
  P-20 Correction and Supersession Row
  P-21 Retraction, Deletion, and Redaction Split
  P-24 Projection Fidelity Contract
  P-30 Semantic CI and Guard Battery

Provides operational proof for:
  P-01 through P-30
```

***

## Volume IV integration walkthrough
### Correcting a Decision Without Rewriting History

Consider a warranty claim.

#### Original timeline

```text
April 5:
  Contractor report says water exposure likely caused damage.

April 6:
  The report is ingested.

April 12:
  Reviewer accepts Finding F-01:
  water exposure likely.

April 13:
  Decision D-01:
  refund denied under policy exclusion.
```

#### New information

```text
April 14:
  Laboratory evidence arrives:
  winding resistance is outside expected tolerance.

April 20:
  Appeals review begins.

April 22:
  Appeals Finding F-02:
  manufacturing defect likely.

April 23:
  Decision D-02:
  refund approved.
```

### How the four patterns work

#### P-19 — Multi-Clock Time Anchor

The system records:

```text
Contractor assertion:
  April 5.

Original Finding:
  April 12.

Original Decision:
  April 13.

Lab evidence availability:
  April 14.

Appeals Finding:
  April 22.

Refund Decision:
  April 23.
```

This prevents an impossible reconstruction in which the April 13 denial is described as considering evidence that arrived on April 14.

#### P-20 — Correction and Supersession Row

The system does not overwrite F-01.

```text
F-02 SUPERSEDES F-01
  reason:
    New laboratory evidence and appeals review.
  authority:
    Appeals board.
  effective:
    April 22.
```

The same rule applies to Decisions.

```text
D-02 supersedes or amends D-01
  within the stated claim and remedy scope.
```

#### P-21 — Retraction, Deletion, and Redaction Split

Suppose the contractor later withdraws their report.

```text
The report is retracted.

It is not silently deleted.

The original report remains part of the historical basis for F-01 and D-01,
but its active standing changes.

Customer-facing output may exclude protected internal notes without
deleting them from the canonical record.
```

#### P-22 — Transition Receipt

Each consequential step gets a receipt:

```text
Receipt 1:
  Source compilation created contractor claim.

Receipt 2:
  Review created F-01.

Receipt 3:
  Decision process created D-01.

Receipt 4:
  Structured compiler created laboratory evidence.

Receipt 5:
  Appeals review created F-02 and supersession record.

Receipt 6:
  Refund decision process created D-02.

Receipt 7:
  Projection process generated the customer explanation.
```

The result is an accountable timeline rather than a mutable current state.

> **Time tells the system what was possible to know. Supersession tells it what changed. Lifecycle disposition tells it what remains active or visible. Receipts tell it how the change occurred.**
---

*Part of [Knowledge Graph Design Patterns](README.md).*
