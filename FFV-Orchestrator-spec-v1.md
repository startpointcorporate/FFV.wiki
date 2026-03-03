# FFV Orchestrator Module – Specification V1

**Status:** Draft – Normative Candidate  
**Aligned With:**  
- RFC-FFV-CORE-V1  
- RFC-FFV-ORCH-V1  
- RFC-FFV-AIRI-V1  
- RFC-FFV-ENTROPY-V1  
- RFC-FFV-FRS-V1  
- RFC-FFV-GAC-V1  
- RFC-FFV-BIG-V1  
- RFC-FFV-AIP-V1  
- RFC-FFV-AIRISK-V1  

---

# 1. Structural Role

The FFV Orchestrator is the deterministic execution engine of the FFV Operating Model.

It is responsible for:

- Interpreting Governance-as-Code
- Computing AIRI (risk index)
- Measuring Entropy
- Validating Gates
- Producing FRS-compliant governance artifacts
- Enforcing explicit governance validation (when invoked)

The Orchestrator is **NOT**:

- A CI/CD platform
- A project management tool
- A SaaS control plane
- An autonomous AI execution system

It operates under:

- Explicit human authority  
- Deterministic computation  
- Zero implicit automation  
- Repository-bound state  

---

# 2. Action Classification

The Orchestrator exposes actions grouped into six structural domains:

1. Intake & Structuring
2. Risk Computation
3. Entropy & Health Monitoring
4. Governance Gate Validation
5. Sandbox Operations
6. Calibration & Drift Management

Each action defines:

- Inputs
- Outputs
- Impacted flow stage
- Execution surface (CLI / Pipeline / GitHub Action / Engine)

---

# 3. Detailed Actions

---

## A1 — Intake Analyze

### Objective
Validate business intake and structure Epics according to BIG governance.

### Inputs

- Issue tracker metadata (Jira / ADO / GitHub)
- `governance.yaml`
- `invariants.yaml`
- `concurrency.yaml`

### Outputs

- FRS report: `intake_analysis`
- Projected AIRI
- Sandbox recommendation (if applicable)
- Structured clarification questions (if required)

### Flow Impact

Business → Continuous Exploration (CE)

### Execution Surface

| Surface         | Supported |
|----------------|------------|
| CLI            | ✅ Primary |
| ADO Pipeline   | ❌         |
| GitHub Action  | ❌         |
| Engine         | ✅ Polling mode |

This action is **never automatic**.

---

## A2 — AIRI Compute

### Objective
Compute deterministic AIRI score for an Epic or Feature.

### Inputs

- Epic / Feature metadata
- AI usage logs
- Data classification
- Governance weights (`governance.yaml`)

### Outputs

- AIRI value ∈ [0,1]
- Risk Zone classification
- Dimension breakdown vector
- FRS report: `airi_snapshot`

### Flow Impact

CE → CI

### Execution Surface

| Surface         | Supported |
|----------------|------------|
| CLI            | ✅         |
| ADO Pipeline   | ✅         |
| GitHub Action  | ✅         |
| Engine         | ✅         |

---

## A3 — Entropy Snapshot

### Objective
Measure systemic instability using the Entropy Model.

### Inputs

- Active FFVs
- AIRI values
- Invariant breach logs
- AI density metrics
- Drift data
- `entropy.yaml`

### Outputs

- Entropy Index
- Zone classification
- Concurrency recommendation
- FRS report: `entropy_snapshot`

### Flow Impact

Multi-FFV scaling governance

### Execution Surface

| Surface         | Supported |
|----------------|------------|
| CLI            | ✅ Snapshot |
| ADO Pipeline   | ❌         |
| GitHub Action  | ❌         |
| Engine         | ✅ Continuous |

---

## A4 — Gate Validate

### Objective
Validate state transitions according to Governance-as-Code.

### Inputs

- `states-gates.yaml`
- Evidence Note
- Current AIRI
- Current Entropy
- Invariant validation status

### Outputs

- Gate validation result
- Blocking conditions (if any)
- Escalation trigger (if required)

### Flow Impact

- ReadyCI
- ReadyCD
- Production

### Execution Surface

| Surface         | Supported |
|----------------|------------|
| CLI            | ✅         |
| ADO Pipeline   | ✅         |
| GitHub Action  | ✅         |
| Engine         | ❌         |

State transitions are never automatic.

---

## A5 — Sandbox Evaluate

### Objective
Evaluate readiness for Sandbox → Live transition.

### Inputs

- Projected AIRI
- Observed AIRI
- Entropy Index
- Health Score
- Invariant breach log

### Outputs

- FRS report: `sandbox_exit`
- Drift measurement
- Blocking flags

### Flow Impact

Sandbox → Live candidate

### Execution Surface

| Surface         | Supported |
|----------------|------------|
| CLI            | ✅         |
| ADO Pipeline   | ❌         |
| GitHub Action  | ❌         |
| Engine         | ❌         |

This action never switches governance mode automatically.

---

## A6 — AIRI Recalibrate

### Objective
Propose adjustment of AIRI dimension weights.

### Inputs

- Historical AIRI values
- Drift analysis
- Sandbox variance
- Governance override flag

### Outputs

- FRS report: `airi_calibration`
- Proposed new weight matrix

### Flow Impact

Governance refinement

### Execution Surface

| Surface         | Supported |
|----------------|------------|
| CLI            | ✅         |
| Engine         | ✅         |
| Pipeline       | ❌         |

Recalibration proposals never modify governance files automatically.

---

## A7 — Engine Drift Analysis

### Objective
Perform multi-repository longitudinal drift analysis.

### Inputs

- Cross-repository AIRI history
- Entropy time-series
- Invariant breach history
- Escalation logs

### Outputs

- FRS report: `engine_drift_analysis`
- Trend analysis
- Executive summary

### Execution Surface

| Surface | Supported |
|----------|------------|
| CLI      | ❌         |
| Engine   | ✅ Only    |

---

# 4. Execution Surface Matrix

| Action               | CLI | Pipeline | GitHub Action | Engine |
|----------------------|------|----------|----------------|--------|
| Intake Analyze       | ✅   | ❌       | ❌             | ✅     |
| AIRI Compute         | ✅   | ✅       | ✅             | ✅     |
| Entropy Snapshot     | ✅   | ❌       | ❌             | ✅     |
| Gate Validate        | ✅   | ✅       | ✅             | ❌     |
| Sandbox Evaluate     | ✅   | ❌       | ❌             | ❌     |
| AIRI Recalibrate     | ✅   | ❌       | ❌             | ✅     |
| Engine Drift         | ❌   | ❌       | ❌             | ✅     |

---

# 5. Flow Alignment

## Continuous Exploration (CE)
- Intake Analyze
- Projected AIRI Compute

## Continuous Integration (CI)
- Observed AIRI Compute
- Entropy Snapshot
- Gate Validate (ReadyCD)

## Continuous Deployment (CD)
- Gate Validate (Production)

## Sandbox
- Sandbox Evaluate
- AIRI Recalibrate (if drift detected)

## Enterprise Mode
- Engine Drift Analysis

---

# 6. Structural Positioning

### AI Tooling Adoption
Local AI usage for implementation support.

### AI-Assisted Development
Risk modeling and controlled code generation.

### AI-Orchestrated Engineering Governance
Entropy regulation, AIRI computation, Gate validation, FRS artifact production.

The Orchestrator belongs exclusively to the third layer.

---

# 7. Next Specification Layer

Next logical steps:

1. Define formal CLI command syntax
2. Define internal JSON schemas for outputs
3. Define Engine API contract
4. Define pipeline hook integration points (pre-merge, post-merge, release)
5. Define escalation trigger automation schema

The Orchestrator is not a tool wrapper.

It is the governed execution layer of the FFV Operating Model.