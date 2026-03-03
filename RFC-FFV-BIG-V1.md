---
document: RFC-FFV-BIG-V1
title: FFV Business Intake Governance
status: Standards Track
version: 1.0.0
category: Governance Specification
author: FFV Architecture Board
---

# RFC-FFV-BIG-V1  
# FFV Business Intake Governance

---

# 1. Executive Overview

The Business Intake Governance (BIG) specification defines how business demand enters the FFV Operating Model.

It formalizes:

- What the Business is allowed to create
- What the Orchestrator must validate
- How risk is projected before development
- How Sandbox activation may be recommended
- How epics become governed execution units

BIG prevents a critical systemic failure:

Poorly structured demand entering a governed engineering system.

This RFC defines a structured intake protocol that preserves:

- Architectural coherence
- Risk predictability
- Entropy control
- Traceability
- Human authority

---

# 2. Structural Problem

In traditional agile environments:

- Business creates Epics.
- PM decomposes into Features.
- Teams create User Stories.
- Quality of stories varies dramatically.

The systemic issue:

Business and PM often believe they can produce high-quality user stories because they were trained in Scrum.

Empirical observation:

User stories are frequently:

- Over-scoped
- Underspecified
- Architecturally unaware
- Risk-blind
- Non-measurable
- AI-overreliant

This creates:

- Entropy growth
- Rework loops
- Risk underestimation
- Governance instability

BIG formalizes structured intake to mitigate this.

---

# 3. Governance Principle

The Business MAY:

- Create Epics
- Optionally define Features

The Business SHALL NOT:

- Directly define executable governance units
- Override architectural constraints
- Define AIRI classification
- Activate Live mode

The Orchestrator SHALL:

- Retrieve intake items
- Validate structural completeness
- Challenge insufficient specification
- Generate structured clarification questions
- Estimate projected AIRI
- Recommend Sandbox if required

---

# 4. Intake Scope Levels

BIG defines three intake levels:

Level 1: Epic  
Level 2: Feature  
Level 3: Execution Unit (FFV-controlled)

Only Level 1 and optionally Level 2 are business-originated.

Level 3 is generated or validated by the Orchestrator.

---

# 5. Epic Intake Requirements

An Epic MUST include:

- Clear business objective
- Defined success criteria
- Identified stakeholder
- Expected value hypothesis
- Regulatory sensitivity flag
- Data sensitivity classification
- External system dependencies (if any)

If missing, Orchestrator MUST:

- Generate structured clarification questions
- Attach them to the Epic
- Prevent governance progression

---

# 6. Intake Validation Workflow

Step 1: Business creates Epic in Jira / ADO / GitHub.

Step 2: Orchestrator CLI retrieves items in a defined state.

Example:

ffv intake analyze --state "Draft"

Step 3: Structural validation performed.

Step 4: Questions appended to Epic if insufficient.

Step 5: Projected AIRI computed.

Step 6: Risk classification assigned.

Step 7: If thresholds exceeded, Sandbox recommendation generated.

---

# 7. Projected AIRI (Pre-Execution)

Before decomposition, Orchestrator estimates:

Projected AIRI = f(
  Regulatory sensitivity,
  Data exposure,
  Cross-module impact,
  AI density expectation,
  Invariant proximity,
  Deployment complexity,
  Transformation risk
)

Projected AIRI does not authorize execution.

It informs:

- Sandbox recommendation
- Architectural review priority
- Validation depth requirement

---

# 8. Sandbox Recommendation Logic

If projected AIRI exceeds governance-defined threshold:

The Orchestrator SHALL:

- Recommend Sandbox mode
- Attach risk explanation
- Identify primary risk factors
- Log classification

The Orchestrator SHALL NOT:

- Automatically switch modes

Activation requires:

Architect + Client validation.

---

# 9. Structured Question Engine

When intake quality is insufficient, Orchestrator generates structured challenges:

Examples:

- What invariant categories may be impacted?
- What data classification applies?
- What measurable KPI defines success?
- What rollback strategy exists?
- Is AI-generated logic expected?

Questions MUST:

- Be attached to the Epic
- Be traceable
- Not block drafting phase in Sandbox

In Live mode, missing critical fields MAY block progression.

---

# 10. Intake State Machine

BIG requires defined states in governance.yaml.

Example states:

Draft  
Under Review  
Intake Challenged  
Validated  
Sandbox  
Live  

State transitions MUST be governance-driven.

---

# 11. Intake Quality Scoring

Orchestrator MAY compute Intake Quality Score (IQS):

IQS = weighted completeness score of:

- Business objective clarity
- KPI measurability
- Risk classification clarity
- Dependency identification
- Regulatory awareness

Low IQS triggers:

- Automatic clarification prompts
- Elevated validation depth
- Potential Sandbox recommendation

IQS does not authorize rejection.

---

# 12. Role Responsibilities

Business:

- Defines value hypothesis
- Owns business outcome
- Clarifies missing fields

Product Manager:

- Coordinates clarification
- Refines Feature decomposition

Architect:

- Validates structural feasibility
- Approves Sandbox ↔ Live transition
- Validates AIRI recalibration

Orchestrator:

- Computes risk
- Generates structured challenges
- Produces FRS intake reports

AI:

- Assists in pattern recognition
- Generates question prompts
- Estimates projection risk
- Never approves intake

---

# 13. CLI vs Engine Behavior

CLI Mode:

- Snapshot intake validation
- On-demand analysis
- No historical learning beyond repository

Engine Mode:

- Cross-project intake pattern analysis
- Risk trend identification
- Historical drift projection
- Multi-epic risk correlation

Both MUST produce FRS-compliant intake reports.

---

# 14. Intake Reporting

Upon validation, Orchestrator MUST generate:

ffv_report: intake_analysis

Containing:

- Projected AIRI
- Intake Quality Score
- Risk zone
- Sandbox recommendation
- Missing fields summary
- Question list

Report stored in repository under:

/ffv-reports/intake/

---

# 15. Failure Scenarios Prevented

BIG prevents:

1. Business-defined technical architecture.
2. Risk underestimation at intake.
3. Early entropy explosion.
4. AI-driven uncontrolled decomposition.
5. Live execution of immature demand.

---

# 16. Governance Invariants

BIG enforces:

- No execution without validated intake
- No Live mode without structured review
- No AI authority over intake
- No hidden risk projection

---

# 17. Compliance Criteria

An implementation complies with BIG if:

- Epics are validated before execution
- Intake quality is assessed
- Risk projection occurs pre-decomposition
- Sandbox recommendation logic is implemented
- FRS intake reports are generated
- No automatic governance transition occurs

---

# 18. Strategic Impact

Business Intake Governance transforms FFV into:

- A demand-gated execution model
- A risk-aware intake system
- A measurable value hypothesis engine
- A structurally stable development pipeline

Without BIG, FFV collapses under uncontrolled demand entropy.

With BIG, demand becomes governable.

---

# 19. Conclusion

RFC-FFV-BIG-V1 establishes a structured intake governance layer that:

- Filters structural ambiguity
- Projects systemic risk
- Activates controlled experimentation
- Preserves architectural coherence
- Protects Live environments from immature demand

Business may initiate value.

Only governed intake may initiate execution.

BIG is the upstream stabilizer of the FFV Operating Model.

---

End of RFC-FFV-BIG-V1