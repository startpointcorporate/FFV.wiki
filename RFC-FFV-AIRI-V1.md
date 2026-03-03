---
document: RFC-FFV-AIRI-V1
title: FFV Adaptive Integrated Risk Index (AIRI) – Detailed Specification
status: Standards Track
version: 1.0.0
category: Quantitative Governance Model
author: FFV Architecture Board
---

# RFC-FFV-AIRI-V1  
# Adaptive Integrated Risk Index (AIRI) – Detailed Specification

---

# 1. Executive Overview

The Adaptive Integrated Risk Index (AIRI) is the quantitative risk computation model of the FFV Operating Model.

AIRI provides:

- Pre-execution risk projection
- Execution-time risk measurement
- Sandbox drift evaluation
- Calibration capability
- Cross-repository comparability
- Governance gate input

AIRI is:

- Deterministic
- Configurable via Governance-as-Code
- Transparent
- Version-controlled
- Non-autonomous

AIRI is NOT:

- A machine-learning black box
- A probabilistic simulation engine
- An automatic deployment authority

It is a structured, weighted risk aggregation model designed to control systemic entropy in AI-assisted engineering.

---

# 2. Design Objectives

AIRI must satisfy:

1. Interpretability
2. Configurability
3. Traceability
4. Comparability across epics
5. Compatibility with CLI and Engine modes
6. Support for Sandbox recalibration
7. Governance override supremacy

AIRI is designed to be auditable and explainable.

---

# 3. Conceptual Model

AIRI is defined as a weighted aggregation of structured risk dimensions.

AIRI = Σ (Wi × Di)

Where:

Wi = governance-defined weight  
Di = normalized dimension score ∈ [0,1]

Each dimension represents a structural risk vector.

---

# 4. Risk Dimensions (v1)

AIRI v1 defines eight core dimensions:

A – Architectural Impact  
V – Business Value Volatility  
C – Cross-System Coupling  
S – Security & Data Sensitivity  
R – Regulatory Exposure  
P – Production Criticality  
H – Human Oversight Risk  
D – AI Density / Automation Depth  

These dimensions are mandatory in v1.

---

# 5. Dimension Definitions

## 5.1 A – Architectural Impact

Measures:

- Core module modification
- Invariant proximity
- Dependency graph centrality
- Refactoring depth

Scale:

0.0 → isolated extension  
1.0 → core architectural rewrite

---

## 5.2 V – Value Volatility

Measures:

- Business requirement instability
- KPI uncertainty
- Stakeholder alignment variance

High volatility increases change risk.

---

## 5.3 C – Cross-System Coupling

Measures:

- External API dependencies
- Integration points
- Upstream/downstream blast radius

High coupling increases systemic propagation risk.

---

## 5.4 S – Security & Data Sensitivity

Measures:

- PII involvement
- Credential handling
- Encryption requirements
- Access control complexity

Aligned with regulatory classification.

---

## 5.5 R – Regulatory Exposure

Measures:

- Legal domain sensitivity
- Industry regulation
- Compliance audit likelihood

Examples:

Healthcare, Finance, Critical Infrastructure.

---

## 5.6 P – Production Criticality

Measures:

- SLA impact
- Downtime tolerance
- User base exposure
- Revenue dependency

---

## 5.7 H – Human Oversight Risk

Measures:

- Decision autonomy level
- Explainability requirements
- Manual review feasibility
- Operator training dependency

High autonomy → higher oversight risk.

---

## 5.8 D – AI Density / Automation Depth

Measures:

- Percentage of logic AI-generated
- AI decision loops
- Autonomous reasoning depth
- Prompt-driven execution risk

High AI density increases unpredictability.

---

# 6. Normalization Rules

Each dimension must produce a value Di ∈ [0,1].

Scoring methods may include:

- Structured questionnaires
- Static analysis
- Dependency graph metrics
- Issue metadata classification
- Manual override

Normalization MUST be deterministic.

---

# 7. Weight Configuration

Weights are defined in governance.yaml:

airi_weights:
  A: 0.15
  V: 0.10
  C: 0.15
  S: 0.15
  R: 0.10
  P: 0.15
  H: 0.10
  D: 0.10

Weights MUST sum to 1.0.

Weight changes require:

- Explicit governance update
- Commit history traceability

---

# 8. AIRI Computation

AIRI = (A × WA) +
       (V × WV) +
       (C × WC) +
       (S × WS) +
       (R × WR) +
       (P × WP) +
       (H × WH) +
       (D × WD)

Result ∈ [0,1]

AIRI is rounded to 3 decimal places for reporting.

---

# 9. Risk Zone Classification

Green: < 0.30  
Yellow: 0.30 – 0.55  
Orange: 0.55 – 0.75  
Red: ≥ 0.75  

Zone classification feeds:

- Sandbox recommendation
- Gate enforcement
- Architectural review depth

---

# 10. Pre-Execution Projection

Projected AIRI is calculated at intake stage.

It uses:

- Metadata inference
- Business classification
- Expected AI density
- Dependency estimation

Projected AIRI does not authorize execution.

It informs Sandbox recommendation.

---

# 11. Execution-Time Measurement

During execution, AIRI may be recalculated:

- After Feature refinement
- After decomposition
- At release candidate stage

Observed AIRI may differ from projected AIRI.

Drift is recorded.

---

# 12. Sandbox Drift Evaluation

Drift = |Observed AIRI – Projected AIRI|

Drift categories:

Low: < 0.05  
Moderate: 0.05 – 0.15  
High: > 0.15  

High drift may trigger:

- Weight recalibration proposal
- Governance review
- Structural instability alert

---

# 13. Calibration Mechanism

Calibration report proposes updated weights.

Calibration uses:

- Historical drift
- Sandbox cycles
- Repeated misprojection patterns
- Cross-epic variance

Calibration is advisory.

Governance must approve changes.

---

# 14. CLI vs Engine Behavior

CLI Mode:

- Snapshot AIRI computation
- Manual recalibration command
- No historical cross-repo trend analysis

Engine Mode:

- Longitudinal AIRI trend analysis
- Cross-repository normalization
- Drift pattern detection
- Portfolio-level risk heatmaps

Both must remain deterministic.

---

# 15. AI Assistance Boundaries

AI may:

- Suggest dimension scoring
- Detect hidden coupling
- Estimate volatility patterns
- Propose calibration

AI must not:

- Modify weights automatically
- Approve gates
- Change governance mode

All AI output is advisory.

---

# 16. Failure Modes Mitigated

AIRI mitigates:

- Underestimated architectural risk
- Silent regulatory exposure
- AI overconfidence bias
- Entropy acceleration
- Production fragility

Without AIRI, risk becomes qualitative and inconsistent.

With AIRI, risk becomes measurable and comparable.

---

# 17. Compliance Criteria

An AIRI implementation is compliant if:

- All eight dimensions are implemented
- Scores are normalized ∈ [0,1]
- Weights sum to 1.0
- Risk zones are enforced consistently
- Calibration requires explicit governance approval
- FRS reports include AIRI details

---

# 18. Strategic Impact

AIRI transforms FFV into:

- A quantifiable governance model
- A measurable engineering risk system
- A portfolio-level risk comparator
- A controlled AI-assisted execution framework

It creates:

Risk transparency  
Risk comparability  
Risk accountability  

---

# 19. Conclusion

RFC-FFV-AIRI-V1 formalizes the quantitative risk foundation of FFV.

It ensures:

- Predictable Sandbox experimentation
- Controlled Live deployment
- Structured recalibration
- Enterprise comparability
- Governance supremacy over AI

AIRI is the stabilizing quantitative core of the FFV Operating Model.

---

End of RFC-FFV-AIRI-V1