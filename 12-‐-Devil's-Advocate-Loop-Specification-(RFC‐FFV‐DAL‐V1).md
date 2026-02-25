# Devil's Advocate Loop Specification (RFC-FFV-DAL-V1)

Status: Normative\
Category: Standards Track\
Authoritative Source: Governance.md\
Version: 1.0.0

------------------------------------------------------------------------

# 1. Abstract

This document defines the normative specification of the Devil's
Advocate Loop (DAL) within the Fast First Value (FFV) Operating System.

The Devil's Advocate Loop is a structured anti-bias and anti-entropy
validation mechanism designed to:

-   Challenge implicit assumptions
-   Detect hidden architectural shortcuts
-   Expose AI over-reliance
-   Stress-test KPI realism
-   Prevent confirmation bias
-   Reduce systemic fragility under scale

The Devil's Advocate Loop is mandatory under defined risk conditions.

The key words MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD
NOT, and MAY are to be interpreted as described in RFC 2119.

------------------------------------------------------------------------

# 2. Purpose

The Devil's Advocate Loop exists to counter structural cognitive bias
introduced by:

-   Delivery pressure
-   AI-assisted acceleration
-   Optimism bias in KPI projection
-   Local architectural convenience
-   Authority asymmetry
-   Scaling complexity

The DAL SHALL function as an explicit systemic friction mechanism.

Velocity without friction SHALL produce entropy.

The DAL introduces controlled friction to preserve long-term stability.

------------------------------------------------------------------------

# 3. Design Principles

The Devil's Advocate Loop is governed by the following principles:

1.  Independence of reviewer SHALL be preserved.
2.  Assumptions SHALL be explicit.
3.  Evidence SHALL be stress-tested.
4.  AI output SHALL be challenged.
5.  Architectural shortcuts SHALL be surfaced.
6.  Business optimism SHALL be validated against measurable constraints.
7.  No authority SHALL be immune to challenge.

------------------------------------------------------------------------

# 4. Activation Conditions

The Devil's Advocate Loop SHALL be activated under the following
conditions:

## 4.1 Mandatory Activation

DAL MUST be executed when:

-   FFV Unit is classified as High or Critical entropy risk
-   Invariant-sensitive modules are modified
-   Contract-breaking changes are proposed
-   Multi-FFV concurrency index exceeds threshold
-   AI Code Density exceeds Governance threshold
-   Estimated KPI delta exceeds defined optimism threshold
-   System Health Score enters Orange or Red state

## 4.2 Optional Activation

DAL MAY be activated voluntarily by:

-   Architect
-   Module Owner
-   Client
-   Governance escalation decision

------------------------------------------------------------------------

# 5. Role Assignment

The Devil's Advocate Reviewer SHALL:

-   Be independent from primary Driver
-   Not be direct author of implementation
-   Not benefit from approval outcome
-   Have sufficient architectural literacy

The Reviewer MAY be:

-   Architect
-   Senior Module Owner (from unrelated module)
-   Domain Expert (if business-risk oriented)
-   Rotating independent reviewer

The Reviewer SHALL NOT be AI.

------------------------------------------------------------------------

# 6. DAL Lifecycle

``` mermaid
flowchart TD
    EvidenceNote --> DALReview
    DALReview --> ChallengeReport
    ChallengeReport --> Resolution
    Resolution --> GateDecision
```

DAL SHALL occur after Evidence Note creation and before Gate approval.

No ReadyCD or Production Gate SHALL proceed if DAL is required but
incomplete.

------------------------------------------------------------------------

# 7. Review Scope

The Devil's Advocate Loop SHALL evaluate:

## 7.1 Hypothesis Realism

-   Is KPI measurable?
-   Is baseline validated?
-   Is delta realistic?
-   Is causality assumption valid?

## 7.2 Architectural Integrity

-   Are invariants fully respected?
-   Are boundary assumptions implicit?
-   Is coupling introduced?
-   Are performance budgets violated?

## 7.3 Contract Stability

-   Is backward compatibility ensured?
-   Is versioning appropriate?
-   Is contract drift cumulative?

## 7.4 AI Risk Evaluation

-   Is AI-generated logic verified?
-   Is hallucination possible?
-   Is AI code overly trusted?
-   Is AI density proportional to review depth?

## 7.5 Entropy Amplification Risk

-   Does change cluster with other FFVs?
-   Does concurrency amplify impact?
-   Is rollback feasible?
-   Is blast radius acceptable?

------------------------------------------------------------------------

# 8. Challenge Report Structure

The DAL SHALL produce a Challenge Report containing:

1.  Identified assumption list
2.  Risk classification (Low/Moderate/High/Critical)
3.  Architectural risk statement
4.  KPI realism assessment
5.  AI reliance assessment
6.  Entropy amplification estimate
7.  Recommendation: Approve / Revise / Escalate

The Challenge Report SHALL be stored alongside Evidence Note.

------------------------------------------------------------------------

# 9. Resolution Mechanisms

If DAL identifies risks:

-   Driver SHALL respond in writing
-   Evidence Note SHALL be updated
-   Architect MAY intervene
-   Escalation SHALL occur if unresolved

DAL SHALL NOT directly block authority; it SHALL inform Gate decision.

------------------------------------------------------------------------

# 10. Bias Categories Addressed

The DAL explicitly addresses:

-   Confirmation Bias
-   Authority Bias
-   AI Automation Bias
-   Optimism Bias
-   Local Optimization Bias
-   Scaling Blindness

DAL SHALL document which bias categories were evaluated.

------------------------------------------------------------------------

# 11. Entropy Classification Model

Entropy risk SHALL be classified as:

Low → Local impact, reversible\
Moderate → Cross-module but contained\
High → Contract-impacting or invariant-sensitive\
Critical → Multi-FFV systemic risk

High or Critical SHALL require Architect acknowledgment.

------------------------------------------------------------------------

# 12. Multi-FFV Interaction

When multiple FFVs operate concurrently:

-   DAL SHALL evaluate interaction matrix
-   Shared modules SHALL trigger deeper review
-   Contract concurrency SHALL trigger Architect review

Parallel high-risk DAL results SHALL trigger systemic escalation.

------------------------------------------------------------------------

# 13. Observability Linkage

DAL SHALL reference:

-   Current Health Score
-   Flow Efficiency trend
-   Invariant breach history
-   Contract churn metrics

DAL SHALL use system signals, not intuition.

------------------------------------------------------------------------

# 14. Escalation Conditions

Escalation SHALL occur when:

-   DAL classifies risk as Critical
-   Reviewer and Driver disagreement persists
-   Architectural invariant breach risk detected
-   AI authority misuse suspected
-   KPI realism unsupported by baseline

Escalation MUST occur within 24 hours.

------------------------------------------------------------------------

# 15. Compliance Criteria

A system SHALL be DAL-compliant if:

-   Activation conditions enforced
-   Independent reviewer assigned
-   Challenge Report mandatory
-   Resolution documented
-   Escalation protocol operational
-   DAL logged and auditable

Failure to execute DAL when required SHALL invalidate FFV compliance.

------------------------------------------------------------------------

# 16. Security and Governance Considerations

DAL SHALL NOT be weaponized for:

-   Political blocking
-   Personal bias
-   Authority abuse
-   Delivery sabotage

Governance SHALL monitor DAL misuse.

------------------------------------------------------------------------

# 17. Versioning

Major version increments SHALL modify activation rules.

Minor version increments MAY clarify review scope.

All changes SHALL require Architect + Client approval.

------------------------------------------------------------------------

# 18. Conclusion

The Devil's Advocate Loop is systemic self-critique formalized.

It SHALL:

-   Introduce controlled friction
-   Reduce entropy amplification
-   Challenge AI over-reliance
-   Expose hidden architectural risk
-   Protect long-term scalability
-   Preserve decision integrity

Without structured dissent, systems drift.

The Devil's Advocate Loop institutionalizes constructive dissent.
