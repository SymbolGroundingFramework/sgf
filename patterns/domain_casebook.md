# Domain Casebook
### Four Consequential Systems, One Accountable Pattern Language

The catalog is not about warranty claims.

It is about preserving meaning when information moves from source material to an answer, assessment, action, or explanation that may affect people, money, access, safety, compliance, or trust.

The same failure repeats across domains:

```text
A source report becomes a fact.

A similarity match becomes an identity.

A model score becomes a conclusion.

A conclusion becomes an action.

An internal rationale becomes external disclosure.

A later correction rewrites what was known at the time.
```

This casebook shows how the same patterns prevent those failures in four settings:

```text
Case 1:
  Fraud review and account hold.

Case 2:
  Clinical triage and escalation recommendation.

Case 3:
  Cybersecurity incident containment.

Case 4:
  Compliance investigation and enforcement action.
```

Each case follows the same structure:

```text
1. Source packet.
2. Naive system failure.
3. Canonical semantic construction.
4. Evidence, uncertainty, conflict, and authority.
5. Finding and Decision.
6. Audience-specific output.
7. Correction or appeal.
8. Guard battery.
```

The domains differ. The architecture does not.

> **The system may change its vocabulary. It must not lose its accountability.**

***

## Case 1 — Fraud Review
### A Suspicion Is Not a Fraud Finding

### Scenario

A bank receives an unusual wire-transfer request.

```text
Customer account:
  Account A-1188.

Wire request:
  $18,500 to a new recipient.

Transaction metadata:
  New device.
  Unusual IP region.
  Beneficiary account created 2 days earlier.

Customer call transcript:
  “I did not authorize this transfer.”

Customer email, later:
  “Actually, my assistant may have initiated it for a supplier payment.”

Risk model:
  Fraud score: 0.91.

Analyst note:
  “Potential account takeover. Device and beneficiary patterns are concerning.”

Policy:
  Account hold may be placed when an authorized fraud reviewer finds
  reasonable grounds for suspected unauthorized activity.

Authority:
  Fraud Review Lead may place holds up to 72 hours.
```

### Naive system failure

A conventional fraud pipeline may produce:

```text
Fraud score = 0.91.

Graph:
  Account A-1188 ──FRAUDULENT_TRANSFER──► Wire W-77.

Workflow:
  Freeze account.

Customer notification:
  “Your account was frozen because you made a fraudulent transfer.”
```

The system has collapsed:

```text
Model score
→ fraud fact.

Customer denial
→ definitive unauthorized activity.

Analyst concern
→ formal Finding.

Finding
→ permanent account action.

Internal suspicion
→ accusatory customer statement.
```

### Canonical construction

#### Source-grounded claims

```text
S-1:
  REPORT
    AGENT → customer
    CONTENT → S-2

S-2:
  DENY
    AGENT → customer
    CONTENT → S-3

S-3:
  AUTHORIZE
    AGENT → customer
    THEME → wire-transfer W-77
```

This means:

```text
The customer denied authorizing the transfer.
```

It does not mean:

```text
The transfer was unauthorized.
```

The later email becomes a separate source-grounded claim.

```text
S-4:
  REPORT
    AGENT → customer
    CONTENT → S-5

S-5:
  POSSIBLE
    CONTENT → S-6

S-6:
  INITIATE
    AGENT → assistant mention
    THEME → supplier-payment transfer
```

The customer’s two communications create relevant tension. They do not automatically cancel each other.

#### Structured-record compilation

```text
S-7:
  INITIATE_TRANSFER
    AGENT → account A-1188
    RECIPIENT → beneficiary account B-900
    THEME → $18,500
    TIME → transaction timestamp
    INSTRUMENT → new device
    LOCATION → unusual IP region
```

#### Model output

```text
S-8:
  ESTIMATE
    AGENT → fraud-risk-model-v4.2
    CONTENT → S-9

S-9:
  ELEVATED_RISK
    THEME → wire-transfer W-77
    VALUE → 0.91
```

The model’s risk estimate remains a model output. It is not a fraud Finding.

### Identity and grounding

The customer refers to “my assistant.”

```text
Resolution case:
  Is the assistant a known delegated user on the account?

Candidates:
  authorized delegate D-12
  former assistant record D-03
  unknown person

Status:
  unresolved.
```

The term `assistant` does not establish an authorized delegation.

### Evidence structure

```text
E-1:
  New-device event.

E-2:
  Unusual IP region.

E-3:
  New beneficiary account.

E-4:
  Customer denial of authorization.

E-5:
  Later customer statement about possible assistant involvement.

E-6:
  Risk model output.

E-7:
  Account delegation records.
```

Typed links:

```text
E-1 ──SUPPORTS──► suspected-account-takeover hypothesis.

E-2 ──SUPPORTS──► suspected-account-takeover hypothesis.

E-3 ──SUPPORTS──► suspected-account-takeover hypothesis.

E-4 ──SUPPORTS──► suspected-unauthorized-activity hypothesis.

E-5 ──QUALIFIES──► suspected-unauthorized-activity hypothesis.

E-6 ──SUPPORTS──► elevated-risk assessment.

E-7 ──SUPPORTS or CONTRADICTS──► authorized-delegation hypothesis.
```

### Finding

An authorized fraud reviewer evaluates the record.

```text
Finding:
  F-FRAUD-77

Conclusion:
  Reasonable grounds exist to suspect unauthorized activity
  related to wire-transfer W-77.

Qualification:
  Possible authorized delegation remains unresolved.

Basis:
  Customer denial.
  Device and beneficiary anomalies.
  Model risk estimate.
  Account delegation records.

Authority:
  Fraud reviewer under fraud-review mandate.

Time:
  Accepted at 11:15 CDT.

Status:
  accepted.
```

The Finding does not say:

```text
Fraud occurred.

The customer lied.

The assistant initiated the transfer.

The transfer must be reversed.
```

### Decision

```text
Decision:
  D-HOLD-77

Type:
  PLACE_TEMPORARY_ACCOUNT_HOLD

Target:
  Account A-1188.

Policy:
  Fraud Response Policy FR-2.1.

Basis:
  Finding F-FRAUD-77.

Authority:
  Fraud Review Lead, valid for 72-hour holds.

Effective:
  Immediately.

Remedy:
  Hold outbound transfers pending verification.

Appeal or review:
  Customer verification channel and urgent review process.

Status:
  issued.
```

### Customer projection

#### Allowed output

> “We have temporarily limited outbound transfers on your account while we verify a recent wire transfer. Please contact us through the secure verification channel to complete the review.”

#### Prohibited output

```text
“You committed fraud.”

“Your assistant is suspected of fraud.”

“We know your account was compromised.”

“Your transfer was definitely unauthorized.”
```

### Correction path

Suppose account records later show that the assistant was an active, authorized delegate and the customer confirms the supplier payment.

```text
Finding F-FRAUD-78:
  Available information supports authorized delegation.

Supersession:
  F-FRAUD-78 SUPERSEDES F-FRAUD-77.

Decision D-RELEASE-77:
  Release temporary account hold.

Reason:
  Delegation evidence and customer verification resolved prior uncertainty.

Projection impact:
  Fraud-risk graph edges update.
  Customer explanation refreshes.
  Hold workflow receives release action.
```

The system does not pretend the original suspicion never existed. It records:

```text
What was known then.

Why a temporary hold was justified.

What new evidence changed the standing.

Who authorized the release.
```

### Guard battery

```text
No-Fraud-Fact-From-Score:
  A model score cannot become a fraud fact.

No-Candidate-Delegate:
  Candidate assistant identity cannot be treated as authorized delegate.

No-Hold-Without-Authority:
  Account hold requires a valid, in-scope authority grant.

No-Permanent-Action-From-Temporary-Finding:
  A temporary suspicion Finding cannot justify permanent closure
  without separate policy and Decision basis.

No-Accusatory-Customer-Output:
  Customer output cannot render suspicion as guilt.

No-Stale-Hold:
  A superseded Finding must trigger review or release of
  dependent temporary restrictions.
```

### Transfer lesson

```text
Score:
  Evidence input, not conclusion.

Suspicion:
  Finding with scope and authority, not fact.

Hold:
  Time-bounded Decision, not indefinite punishment.

Customer language:
  Verification-focused, not accusatory.

Correction:
  New evidence supersedes standing without deleting history.
```

***

## Case 2 — Clinical Triage
### Observation, Assessment, Recommendation, and Treatment Are Different Acts

### Scenario

An urgent-care service receives a patient intake.

```text
Patient report:
  “I have chest tightness and shortness of breath.”

Nurse intake:
  Elevated heart rate.
  Oxygen saturation 93%.

Prior record:
  Asthma history.

Triage model:
  Elevated risk score for acute cardiopulmonary condition.

Clinician note:
  “Cannot rule out serious cardiopulmonary cause.
  Needs urgent in-person evaluation.”

Clinical protocol:
  Escalate to emergency evaluation when an authorized clinician
  finds symptoms and observations meet the escalation threshold.

Authority:
  Licensed clinician may issue triage escalation recommendations.
```

### Naive system failure

A weak clinical assistant might write:

```text
Diagnosis:
  Heart attack.

Action:
  Send patient to emergency department.

Patient message:
  “You are having a heart attack.”
```

This collapses:

```text
Patient report
→ diagnosis.

Vital signs
→ cause.

Risk model
→ clinical judgment.

Triage recommendation
→ confirmed condition.

Clinical escalation
→ treatment order.
```

The output may be dangerous even if the system’s intent is protective.

### Canonical construction

#### Patient-reported symptoms

```text
S-CLIN-1:
  REPORT
    AGENT → patient
    CONTENT → S-CLIN-2

S-CLIN-2:
  EXPERIENCE
    EXPERIENCER → patient
    THEME → chest-tightness

S-CLIN-3:
  REPORT
    AGENT → patient
    CONTENT → S-CLIN-4

S-CLIN-4:
  EXPERIENCE
    EXPERIENCER → patient
    THEME → shortness-of-breath
```

The system preserves patient report rather than treating symptoms as independently measured facts.

#### Nurse observations

```text
S-CLIN-5:
  MEASURE
    AGENT → nurse
    THEME → patient
    ATTRIBUTE → heart-rate
    VALUE → elevated
    TIME → intake-time

S-CLIN-6:
  MEASURE
    AGENT → nurse
    THEME → patient
    ATTRIBUTE → oxygen-saturation
    VALUE → 93%
    TIME → intake-time
```

#### Model estimate

```text
S-CLIN-7:
  ESTIMATE
    AGENT → triage-model-v3
    CONTENT → S-CLIN-8

S-CLIN-8:
  ELEVATED_RISK
    THEME → acute-cardiopulmonary-condition
    VALUE → model score
```

#### Clinician assessment

```text
S-CLIN-9:
  ASSESS
    AGENT → licensed-clinician
    CONTENT → S-CLIN-10

S-CLIN-10:
  CANNOT_RULE_OUT
    THEME → serious-cardiopulmonary-cause
```

### Evidence and uncertainty

```text
E-1:
  Patient report of chest tightness.

E-2:
  Patient report of shortness of breath.

E-3:
  Elevated heart rate observation.

E-4:
  Oxygen saturation measurement.

E-5:
  Asthma history.

E-6:
  Triage model elevated-risk output.

E-7:
  Clinician assessment.
```

The record may contain several possible explanations:

```text
Hypothesis A:
  Acute cardiopulmonary cause.

Hypothesis B:
  Asthma exacerbation.

Hypothesis C:
  Anxiety-related symptoms.

Status:
  Diagnostic cause unresolved.
```

The triage system does not need to resolve diagnosis in order to make a safer escalation recommendation.

### Finding

```text
Finding:
  F-TRIAGE-01

Conclusion:
  Symptoms and observed vital signs meet the clinical protocol
  threshold for urgent in-person emergency evaluation.

Scope:
  Triage and escalation only.

Not a Finding of:
  Heart attack.
  Pulmonary embolism.
  Asthma exacerbation.
  Final diagnosis.

Authority:
  Licensed clinician.

Time:
  Current encounter.

Status:
  accepted.
```

### Decision

Depending on organizational protocol, the system may create a recommendation or a workflow Decision.

```text
Decision:
  D-TRIAGE-01

Type:
  RECOMMEND_EMERGENCY_EVALUATION

Target:
  Current patient encounter.

Basis:
  Finding F-TRIAGE-01.

Policy:
  Acute-symptom escalation protocol.

Authority:
  Licensed clinician.

Effective:
  immediate.

Remedy:
  Emergency evaluation referral and emergency warning guidance.

Status:
  issued.
```

The Decision is a triage action. It is not a diagnosis or treatment order.

### Patient projection

#### Allowed output

> “Based on your reported symptoms and the measurements taken during intake, a clinician recommends urgent in-person emergency evaluation now. This recommendation is made to assess potentially serious causes that cannot be safely ruled out through remote triage.”

#### Prohibited output

```text
“You are having a heart attack.”

“The model diagnosed a cardiopulmonary emergency.”

“You definitely have a serious condition.”

“Your asthma history is the cause.”
```

### Correction path

Suppose later testing identifies an asthma exacerbation and no acute cardiac condition.

```text
Later clinical record:
  Diagnoses asthma exacerbation after in-person evaluation.

This does not rewrite:
  The triage Finding.

The triage Finding remains:
  At the time of remote assessment, urgent evaluation was warranted.

A new diagnosis record may:
  Qualify or supersede a provisional assessment,
  but should not invalidate the historical safety rationale
  for escalation.
```

### Guard battery

```text
No-Diagnosis-From-Triage-Score:
  Model score cannot create diagnosis.

No-Treatment-From-Assessment:
  Clinician assessment cannot become treatment order without
  authorized treatment Decision.

No-Unqualified-Patient-Language:
  Output cannot state a suspected condition as confirmed.

No-Loss-of-Patient-Report:
  Patient-reported symptoms remain attributed to patient.

No-Remote-Protocol-Overreach:
  Triage Decision scope cannot exceed escalation protocol.

No-Future-Diagnosis-in-Past-Triage:
  Later diagnostic results cannot be represented as basis for
  earlier triage recommendation.
```

### Transfer lesson

```text
Urgency can be justified without diagnostic certainty.

A safety recommendation can be appropriate even when the cause is unresolved.

Patient reports, clinical observations, model estimates,
clinical Findings, and treatment Decisions have different standing.

Correctness includes avoiding both under-escalation and overstatement.
```

***

## Case 3 — Cybersecurity Incident
### Detection Is Not Attribution, and Containment Is Not Proof

### Scenario

A security operations center detects suspicious activity.

```text
Alert:
  A service account downloaded an unusual volume of files.

Log data:
  Login occurred from a new IP address.
  Access occurred outside normal business hours.
  Large archive file created before download.

Threat-intelligence feed:
  IP address has been associated with known malicious infrastructure.

Analyst note:
  “Possible credential compromise and data exfiltration.
  Attribution remains uncertain.”

Employee response:
  “I was traveling and used a hotel network. The archive was created
  for an approved migration.”

Policy:
  Security Incident Response Policy allows temporary credential
  revocation and containment when an authorized incident commander
  finds reasonable grounds for active compromise.

Authority:
  Incident commander may revoke service-account credentials,
  isolate endpoints, and initiate investigation.
```

### Naive system failure

A weak system could create:

```text
Service account ──COMPROMISED_BY──► Threat actor.

Employee ──EXFILTRATED_DATA──► External system.

Workflow:
  terminate access,
  notify legal,
  accuse employee.

Report:
  “Data breach caused by known threat actor.”
```

The evidence supports concern. It does not establish:

```text
Credential compromise.

Threat-actor attribution.

Data exfiltration.

Employee misconduct.

Confirmed breach scope.
```

### Canonical construction

#### Detection claims

```text
S-SEC-1:
  OBSERVE
    AGENT → monitoring system
    THEME → service account
    ATTRIBUTE → unusual file-download volume

S-SEC-2:
  OBSERVE
    AGENT → log system
    THEME → authentication event
    ATTRIBUTE → new IP address

S-SEC-3:
  OBSERVE
    AGENT → log system
    THEME → account activity
    ATTRIBUTE → outside-normal-hours

S-SEC-4:
  OBSERVE
    AGENT → endpoint system
    THEME → archive file
    ATTRIBUTE → created-before-download
```

#### Threat-intelligence claim

```text
S-SEC-5:
  REPORT
    AGENT → threat-intelligence feed
    CONTENT → S-SEC-6

S-SEC-6:
  ASSOCIATE
    THEME → IP address
    RELATED_ENTITY → known malicious infrastructure
```

The feed reports an association. It does not establish that this incident was conducted by that infrastructure.

#### Analyst assessment

```text
S-SEC-7:
  ASSESS
    AGENT → security analyst
    CONTENT → S-SEC-8

S-SEC-8:
  POSSIBLE
    CONTENT → S-SEC-9

S-SEC-9:
  COMPROMISE
    THEME → service account
```

```text
S-SEC-10:
  ASSESS
    AGENT → security analyst
    CONTENT → S-SEC-11

S-SEC-11:
  UNRESOLVED
    THEME → threat-actor attribution
```

#### Employee explanation

```text
S-SEC-12:
  REPORT
    AGENT → employee
    CONTENT → S-SEC-13

S-SEC-13:
  APPROVED_MIGRATION
    AGENT → employee
    THEME → archive activity
```

This explanation becomes evidence to evaluate, not a truth or a dismissal.

### Evidence and conflict

```text
E-1:
  Unusual file volume.

E-2:
  New IP address.

E-3:
  Off-hours activity.

E-4:
  Archive creation.

E-5:
  Threat-intelligence association.

E-6:
  Analyst assessment.

E-7:
  Employee travel explanation.

E-8:
  Change-management records.

E-9:
  Approved migration ticket, if present.
```

Typed links:

```text
E-1 ──SUPPORTS──► possible-data-exfiltration hypothesis.

E-2 ──SUPPORTS──► possible-compromise hypothesis.

E-3 ──SUPPORTS──► possible-compromise hypothesis.

E-4 ──SUPPORTS──► possible-data-exfiltration hypothesis.

E-5 ──QUALIFIES──► infrastructure-risk hypothesis.

E-7 ──ALTERNATIVE_TO──► malicious-activity hypothesis.

E-8 and E-9 ──SUPPORT or CONTRADICT──► approved-migration explanation.
```

### Finding

```text
Finding:
  F-SEC-01

Conclusion:
  Reasonable grounds exist to suspect service-account compromise
  or unauthorized data movement requiring immediate containment.

Scope:
  Containment and investigation.

Not a Finding of:
  Confirmed breach.
  Threat-actor attribution.
  Employee misconduct.
  Specific exfiltrated dataset.

Authority:
  Incident commander.

Time:
  02:15 CDT.

Status:
  accepted.
```

### Decision

```text
Decision:
  D-SEC-01

Type:
  REVOKE_SERVICE_ACCOUNT_AND_INITIATE_CONTAINMENT

Target:
  Service account SA-44.

Policy:
  Security Incident Response Policy IR-2.4.

Basis:
  F-SEC-01.

Authority:
  Incident commander.

Effective:
  immediate.

Remedy:
  Revoke credentials.
  Preserve logs.
  Isolate affected endpoint.
  Initiate forensic review.

Status:
  issued.
```

The containment Decision may be urgent, but it remains bounded.

### Executive projection

#### Allowed output

> “Security monitoring identified activity that warranted temporary containment of a service account while the incident is investigated. Attribution and impact remain under review.”

#### Prohibited output

```text
“A known threat actor breached the system.”

“The employee stole data.”

“Data exfiltration is confirmed.”

“The IP proves compromise.”
```

### Correction path

Suppose a later investigation verifies an approved migration and no unauthorized data access.

```text
Finding F-SEC-02:
  Available evidence supports approved migration activity;
  compromise not established.

Supersession:
  F-SEC-02 supersedes F-SEC-01 for current incident disposition.

Decision:
  Restore credentials under controlled conditions.

Historical preservation:
  D-SEC-01 remains valid as a time-bounded containment action
  justified by the evidence available at the time.
```

The architecture supports both truths:

```text
Containment was justified then.

Compromise was not established later.
```

### Guard battery

```text
No-Attribution-From-Indicator:
  Threat-intelligence association cannot become actor attribution.

No-Confirmed-Breach-From-Containment:
  Containment Decision cannot render as confirmed breach.

No-Employee-Accusation-From-Logs:
  Technical anomalies cannot become misconduct conclusion
  without appropriate Finding and process.

No-Credential-Reactivation-Without-Decision:
  Recovery action requires separate authorized Decision.

No-Stale-Incident-Status:
  Superseded incident Finding must refresh executive,
  customer, regulator, and operational projections.
```

### Transfer lesson

```text
Detection supports investigation.

Containment can be authorized without attribution certainty.

Operational urgency does not erase uncertainty.

A later benign explanation may revise current standing without
making prior containment irrational or invisible.
```

***

## Case 4 — Compliance Investigation
### A Witness Statement Is Not an Enforcement Outcome

### Scenario

A company receives a report of possible procurement misconduct.

```text
Anonymous hotline report:
  “A procurement manager directed contracts to a vendor owned by
  a relative.”

Vendor records:
  Vendor V-91 was awarded three contracts.

Corporate registry:
  Vendor ownership information lists a person with a similar surname
  to the procurement manager.

Expense records:
  Manager attended two events hosted by the vendor.

Manager response:
  “The vendor was selected through standard procurement.
  I have no ownership interest and no role in their management.”

Policy:
  Conflicts of interest must be disclosed.
  Procurement misconduct may result in suspension after an authorized
  investigation Finding and HR/legal Decision.

Authority:
  Compliance investigator may conduct investigation and issue Findings.
  HR/legal panel may issue suspension Decisions.
```

### Naive system failure

A weak system may produce:

```text
Manager ──HAS_CONFLICT_OF_INTEREST──► Vendor.

Manager ──COMMITTED_PROCUREMENT_MISCONDUCT──► Contracts.

Workflow:
  suspend manager.

Internal announcement:
  “Manager engaged in misconduct.”
```

The raw material does not establish:

```text
Family relationship.

Ownership.

Undisclosed conflict.

Improper influence.

Misconduct.

Appropriate employment action.
```

### Canonical construction

#### Hotline report

```text
S-COMP-1:
  REPORT
    AGENT → anonymous reporter
    CONTENT → S-COMP-2

S-COMP-2:
  ALLEGE
    AGENT → procurement manager
    CONTENT → S-COMP-3

S-COMP-3:
  DIRECT_CONTRACTS
    AGENT → procurement manager
    RECIPIENT → vendor V-91
    PURPOSE → benefit relative
```

The hotline report contains an allegation. It does not establish the allegation.

#### Vendor and registry data

```text
S-COMP-4:
  AWARD_CONTRACT
    AGENT → procurement system
    RECIPIENT → vendor V-91
    THEME → contract C-1

S-COMP-5:
  LIST_OWNER
    AGENT → corporate registry
    THEME → vendor V-91
    VALUE → owner-name mention
```

#### Candidate identity relation

```text
Resolution case:
  Is owner-name mention the procurement manager’s relative?

Signals:
  Same surname.
  Regional address overlap.
  No verified familial linkage.

Status:
  unresolved.
```

Same surname is not relationship proof.

#### Manager response

```text
S-COMP-6:
  DENY
    AGENT → procurement manager
    CONTENT → S-COMP-7

S-COMP-7:
  OWNERSHIP_INTEREST
    AGENT → procurement manager
    THEME → vendor V-91
```

```text
S-COMP-8:
  REPORT
    AGENT → procurement manager
    CONTENT → S-COMP-9

S-COMP-9:
  STANDARD_PROCUREMENT_PROCESS
    THEME → vendor selection
```

The manager’s statements are preserved as claims. They do not settle the investigation.

### Evidence and conflict

```text
E-1:
  Anonymous hotline allegation.

E-2:
  Contract award records.

E-3:
  Corporate registry ownership listing.

E-4:
  Candidate relationship-resolution record.

E-5:
  Hosted-event expense records.

E-6:
  Manager denial and explanation.

E-7:
  Procurement evaluation records.

E-8:
  Conflict-disclosure forms.

E-9:
  Communications or approval trail.
```

Typed links:

```text
E-1 ──INITIATES──► investigation.

E-2 ──SUPPORTS──► vendor-selection factual record.

E-3 ──SUPPORTS──► ownership record for vendor.

E-4 ──QUALIFIES──► familial-relationship hypothesis.

E-5 ──SUPPORTS──► relationship-risk hypothesis.

E-6 ──CONTRADICTS──► undisclosed-conflict hypothesis.

E-7 and E-8 ──SUPPORT or CONTRADICT──► misconduct hypothesis.
```

### Finding

Suppose the investigation finds no verified familial relationship but identifies undisclosed event attendance that should have been reported.

```text
Finding:
  F-COMP-01

Conclusion:
  Evidence does not establish that the procurement manager
  directed contracts to a relative.

Additional Finding:
  F-COMP-02

Conclusion:
  The manager failed to disclose vendor-hosted events required
  under the conflict-of-interest policy.

Scope:
  Disclosure-policy compliance.

Authority:
  Compliance investigator.

Basis:
  Expense records.
  Disclosure forms.
  Procurement records.
  Manager response.

Time:
  Investigation conclusion date.

Status:
  accepted.
```

This is a crucial example of a system becoming more useful because it preserves uncertainty.

The system can state:

```text
Serious allegation:
  not established.

Policy violation:
  established within narrower scope.
```

### Decision

```text
Decision:
  D-COMP-01

Type:
  ISSUE_FORMAL_WARNING_AND_REQUIRE_CONFLICT_TRAINING

Target:
  Procurement manager.

Policy:
  Conflict-of-interest policy COI-3.1.

Basis:
  Finding F-COMP-02.

Authority:
  HR/legal panel.

Effective:
  stated date.

Remedy:
  Formal warning.
  Required training.
  Future disclosure monitoring.

Appeal:
  Available through HR review process.

Status:
  issued.
```

The organization does not suspend the manager for procurement misconduct because that broader allegation was not established.

### Employee projection

#### Allowed output

> “Following review, the investigation did not establish the reported allegation of directing contracts to a relative. The review did find that certain vendor-hosted events were not disclosed as required by the conflict-of-interest policy. A formal warning and required training have been issued. You may request review through the HR process.”

#### Prohibited output

```text
“You engaged in corruption.”

“You directed contracts to your relative.”

“We proved you had a financial interest in the vendor.”

“The anonymous report was false.”
```

The first three overstate the record. The last one incorrectly treats an unsubstantiated allegation as proven false.

### Correction path

Suppose later records establish a verified familial relationship and previously unavailable communications show procurement interference.

```text
New evidence:
  Corporate relationship documentation.
  Communication records.
  Procurement override logs.

Finding F-COMP-03:
  Procurement conflict and undue influence established.

Supersession:
  F-COMP-03 supersedes F-COMP-01 within the new evidence scope.

Decision D-COMP-02:
  HR/legal panel issues a new employment action under applicable policy.

Historical integrity:
  Original narrower warning remains part of the record.
  The new Decision does not pretend that the earlier investigation
  had evidence it did not possess.
```

### Guard battery

```text
No-Relationship-From-Surname:
  Similar surname cannot become family relation.

No-Misconduct-From-Allegation:
  Hotline report cannot become misconduct Finding.

No-Suspension-Without-Authorized-Decision:
  Investigation Finding cannot directly trigger employment action.

No-Disclosure-Leakage:
  Investigation details cannot be exposed beyond employee,
  HR/legal, regulator, or authorized audience contracts.

No-Retroactive-Basis:
  Later communications cannot be represented as basis for
  earlier disciplinary Decision.

No-False-From-Unproven:
  Unsubstantiated allegation cannot be rendered as proven false.
```

### Transfer lesson

```text
An allegation can be investigated without becoming a conclusion.

A narrower policy violation can be established even when a broader
misconduct allegation remains unproven.

Fairness requires preserving both adverse evidence and exculpatory
or qualifying evidence.

Decision scope must match Finding scope.
```

***

## Cross-Case Comparison
### The Same Distinctions Recur

| Distinction | Fraud | Clinical triage | Cybersecurity | Compliance |
|---|---|---|---|---|
| Report versus fact | Customer denies transfer | Patient reports symptoms | Threat feed reports association | Hotline reports allegation |
| Candidate identity | Possible delegated assistant | Patient identity or prior-record match | Possible actor attribution | Possible family relationship |
| Model output | Fraud score | Triage risk score | Detection/risk score | Screening or conflict score |
| Evidence | Device, IP, transfer pattern | Symptoms, vitals, history | Logs, alerts, endpoint data | Records, disclosures, registry data |
| Conflict | Denial versus possible delegation | Multiple possible causes | Compromise versus approved migration | Allegation versus response and records |
| Finding | Suspicion sufficient for review | Escalation threshold met | Containment warranted | Disclosure violation established |
| Decision | Temporary hold | Emergency evaluation recommendation | Credential revocation | Formal warning or suspension |
| Audience risk | Avoid accusing customer | Avoid false diagnosis | Avoid false attribution | Avoid defamatory conclusion |
| Correction | Release hold | Later diagnosis qualifies triage | Benign explanation revises incident | New evidence changes scope |
| Core warning | Score is not fraud | Triage is not diagnosis | Containment is not proof | Allegation is not misconduct |

***

## Patterns Most Used by Domain

| Pattern family | Fraud | Clinical triage | Cybersecurity | Compliance |
|---|---:|---:|---:|---:|
| Claim Structure | High | High | High | High |
| Identity and Grounding | High | Medium | High | High |
| Evidence, Uncertainty, Authority | High | Very high | Very high | Very high |
| Time and Lifecycle | High | High | Very high | High |
| Projection and Explanation | High | Very high | High | Very high |
| Operation and Proof | High | Very high | Very high | High |

The catalog scales because it is built around transitions, not around a single industry.

```text
Fraud:
  suspicion → temporary restriction.

Clinical:
  symptoms → safe escalation.

Cybersecurity:
  anomaly → containment.

Compliance:
  allegation → investigation → proportionate action.
```

The same question governs all four:

> **What may the system responsibly say or do at this point, given its source, evidence, uncertainty, authority, time, policy, and audience?**

***

## Casebook Conclusion
### The General Pattern

Each case began with incomplete, mixed-quality material.

```text
Reports.

Measurements.

Logs.

Model scores.

Human assessments.

Policies.

Authority assignments.

Conflicting explanations.

Later corrections.
```

Each could have been flattened into a simple graph or model output.

```text
Fraudulent.

Heart attack.

Breach.

Misconduct.
```

That would be faster, clearer, and often wrong.

The accountable alternative preserves the path:

```text
Source expression
→ claim
→ candidate reference
→ evidence and conflict
→ authorized Finding
→ policy-backed Decision
→ audience-specific output
→ correction and appeal
```

The patterns do not make systems indecisive.

They make systems precise about:

```text
What they know.

What they do not know.

What they have accepted.

What they are authorized to do.

What they may tell a particular audience.

What changed and why.
```

That precision is the difference between a system that merely connects information and a system that can be trusted with consequences.
---

*Part of [Knowledge Graph Design Patterns](README.md).*
