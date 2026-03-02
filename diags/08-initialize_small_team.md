# Small Team Initialization Procedure (2 Developers) – FFV Operating Model

## 1. Strategic Context

The initialization of an FFV project within a small team (2 developers) requires a structurally disciplined yet operationally lightweight approach. The objective is not to dilute FFV principles, but to compress governance, role distribution, and enforcement layers without weakening architectural integrity.

In small teams, fragility emerges faster because:

* Role boundaries blur naturally
* Informal decisions replace documented authority
* AI usage can dominate implementation
* Governance is perceived as overhead

Therefore, this procedure defines the Minimum Viable Governance (MVG) configuration for a 2-developer FFV team.

FFV principles remain intact:

* Evidence-driven execution
* Invariant protection
* AI zero-authority doctrine
* Entropy awareness
* Non-bypassable governance

The difference lies in structural compression, not principle reduction.

---

## 2. Structural Constraints of a 2-Developer Team

Small teams operate under specific constraints:

* Limited redundancy of authority
* Higher cognitive load per individual
* Faster informal coordination
* Greater risk of implicit decisions

Without explicit structure, small teams accumulate hidden entropy rapidly.

The purpose of this initialization is to prevent that accumulation from day one.

---

## 3. Initialization Flow – Small Team

```mermaid
flowchart TD
    A[Sponsor Validation] --> B[Architect Role Assigned]
    B --> C[Driver Role Rotation Defined]
    C --> D[Minimal Module Map Declared]
    D --> E[Core Invariants Registered]
    E --> F[Governance Files Created]
    F --> G[Pipeline Enforcement Activated]
    G --> H[First FFV Pilot Defined]
```

This flow compresses enterprise initialization into a deterministic lightweight sequence.

---

## 4. Step 1 – Sponsor Validation

Even in a small team, executive or sponsor alignment is required.

Validation must clarify:

* KPI expectation
* Risk tolerance
* AI usage boundaries
* Escalation contact

Without sponsor clarity, evidence discipline weakens quickly.

---

## 5. Step 2 – Architect Assignment

In a 2-developer team, one developer must formally assume the Architect role.

This role:

* Owns invariant validation
* Approves ReadyCD transitions
* Arbitrates structural disagreements
* Monitors entropy

Even if both developers are senior, authority must be explicit.

Architect authority must be documented in the repository README.

---

## 6. Step 3 – Driver Role Rotation

To avoid structural stagnation and cognitive bias:

* The Driver role rotates per FFV
* Architect remains structural authority

This preserves:

* Implementation agility
* Shared ownership
* Reduced burnout

Rotation schedule should be predefined.

---

## 7. Step 4 – Minimal Module Map

Even if the system starts as a single codebase, declare modules explicitly.

For example:

* API Layer
* Domain Logic
* Persistence Layer

Each module must define:

* Owner (initially Architect)
* Contract surface
* Invariant mapping

Hidden coupling must be avoided from inception.

---

## 8. Step 5 – Core Invariants Definition

A small team must define a compact invariant registry.

Minimum set:

1. Authentication required on all endpoints
2. Structured logging mandatory
3. No hardcoded secrets
4. Versioned external contracts
5. Mandatory telemetry for releases
6. Standard error handling format

These invariants must be written in invariants.yaml.

They are non-negotiable.

---

## 9. Step 6 – Governance Files (Minimal Set)

The repository must include:

* governance.yaml
* invariants.yaml
* states-gates.yaml
* ai-policy.yaml
* entropy.yaml

Files may be simplified but must exist.

Protected branches must prevent direct main merges.

---

## 10. Step 7 – Pipeline Enforcement (Minimal Viable)

CI pipeline must validate:

* Evidence file existence
* State transition validity
* Invariant scanning (basic level)
* AI disclosure field presence

Manual override is prohibited.

Automation prevents informal shortcuts.

---

## 11. Entropy Configuration for Small Team

Entropy model can be simplified.

Suggested inputs:

* Cross-module change frequency
* Contract modification count
* AI density in business logic
* Parallel FFV count

Threshold model:

Green: stable
Yellow: caution
Orange: mandatory DAL
Red: freeze new FFVs

Small teams must monitor entropy weekly.

---

## 12. AI Policy – Lightweight but Strict

AI policy must define:

* No secret exposure
* No direct production credential use
* AI cannot modify governance files
* AI-generated code requires human validation
* AI density disclosure mandatory

Even in small teams, AI zero-authority doctrine applies fully.

---

## 13. First FFV Pilot

The first FFV must be:

* Limited in scope
* Low invariant sensitivity
* Clearly measurable

Objective:

* Validate Evidence discipline
* Validate pipeline
