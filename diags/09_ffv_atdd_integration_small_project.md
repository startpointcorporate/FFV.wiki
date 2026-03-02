# FFV & ATDD Integration – Small Project Implementation Guide

## 1. Strategic Positioning

Acceptance Test-Driven Development (ATDD) is often presented as a collaborative testing practice between business and development. In many teams, however, ATDD remains informal, inconsistently applied, or disconnected from architectural governance.

The FFV operating model transforms ATDD from a practice into a structurally governed execution mechanism.

FFV does not simply "support" ATDD.
FFV institutionalizes ATDD.

This document explains:

1. How FFV structurally facilitates ATDD
2. Why ATDD becomes more robust under FFV
3. How to implement ATDD on a new small project (2 developers)
4. How to operationalize ATDD within Evidence, Invariants, and Governance

The target audience is a small team launching a new FFV-aligned project.

---

## 2. Why ATDD Often Fails in Small Projects

In small teams, ATDD commonly degrades because:

- Acceptance criteria are written after implementation
- Tests are treated as verification, not design
- Business and technical language diverge
- No structural enforcement blocks progress without tests
- AI-generated code bypasses structured scenario definition

ATDD requires discipline.

FFV provides the enforcement layer that makes discipline sustainable.

---

## 3. Structural Alignment Between FFV and ATDD

FFV naturally embeds ATDD across its CDP loop.

### Continuous Exploration (CE)

- Hypothesis defined
- KPI baseline declared
- Business scenario articulated

### Continuous Integration (CI)

- BDD/ATDD scenarios formalized
- Tests written before or alongside implementation
- Evidence updated with scenario traceability

### Continuous Deployment (CD)

- Acceptance tests must pass
- Invariants validated
- AI usage disclosed

### Release on Demand (RoD)

- Business validation aligned with acceptance tests

ATDD becomes structurally inseparable from state transitions.

---

## 4. ATDD Flow Under FFV

```mermaid
flowchart TD
    A[Hypothesis Defined] --> B[Acceptance Scenarios Written]
    B --> C[BDD Tests Implemented]
    C --> D[Code Implementation]
    D --> E[Invariant Validation]
    E --> F[Evidence Updated]
    F --> G[Gate Approval]
```

This flow ensures that implementation cannot outpace acceptance clarity.

---

## 5. ATDD as a Hypothesis Formalization Tool

In FFV, every FFV begins with a measurable hypothesis.

ATDD scenarios translate that hypothesis into executable business language.

Example:

Hypothesis:
"Reducing checkout friction will increase conversion rate by 5%."

ATDD Scenario:
Given a registered user with saved payment method
When the user confirms the cart
Then the purchase completes within 2 steps
And the system records successful transaction

This scenario links business value to observable behavior.

---

## 6. ATDD Integration with Evidence

Evidence must include:

- Hypothesis statement
- KPI baseline
- List of acceptance scenarios
- Traceability between scenarios and tests
- Confirmation of test execution

Evidence without acceptance scenarios is incomplete.

ATDD strengthens the quality of Evidence documentation.

---

## 7. ATDD and Invariants

Acceptance tests validate functional behavior.

Invariants validate structural behavior.

They operate at different layers but complement each other.

Example:

ATDD ensures checkout works.
Invariant ensures authentication middleware is not bypassed.

Both must pass before ReadyCD.

ATDD does not replace invariants.

---

## 8. ATDD in a Small 2-Developer Project – Implementation Steps

### Step 1 – Define the First FFV Hypothesis

The project must begin with a clearly measurable hypothesis.

Example:

"Users can create an account in under 60 seconds."

Baseline measurement must be defined.

---

### Step 2 – Write Acceptance Scenarios Before Code

Both developers collaborate to write:

- Given / When / Then scenarios
- Edge cases
- Negative cases

Scenarios must be:

- Business-readable
- Deterministic
- Testable

No implementation begins before scenario agreement.

---

### Step 3 – Integrate BDD Framework

Select lightweight tooling:

- Cucumber
- SpecFlow
- Behave
- Playwright BDD

Tooling choice is secondary.

Discipline is primary.

---

### Step 4 – Connect Scenarios to CI Pipeline

Pipeline must:

- Fail if acceptance tests fail
- Block ReadyCD transition
- Report coverage status

No manual bypass allowed.

---

### Step 5 – Link Scenarios to Evidence

Evidence must reference:

- Scenario IDs
- Test results
- Business validation confirmation

This creates traceability.

---

## 9. AI Usage Within ATDD

AI may assist in:

- Generating initial scenario drafts
- Suggesting edge cases
- Producing test skeletons

However:

- AI cannot define business acceptance alone
- Human validation mandatory
- AI-generated tests must be reviewed

AI supports ATDD.
AI does not replace stakeholder intent.

---

## 10. Weekly ATDD Review Ritual (Small Team)

For 2 developers, introduce a 30-minute weekly ritual:

Agenda:

- Review upcoming FFV hypothesis
- Refine acceptance scenarios
- Review failed tests
- Evaluate AI influence on tests
- Confirm Evidence completeness

This replaces heavy governance boards.

---

## 11. Common ATDD Anti-Patterns in Small Projects

### Anti-Pattern 1 – Writing Tests After Implementation

Destroys design intent.

### Anti-Pattern 2 – Overly Technical Scenarios

Scenarios must describe behavior, not implementation.

### Anti-Pattern 3 – Ignoring Edge Cases

Happy-path only testing increases production fragility.

### Anti-Pattern 4 – AI-Generated Tests Without Understanding

Illusion of coverage.

---

## 12. Measuring ATDD Maturity Under FFV

Indicators:

- Percentage of FFVs with scenarios defined before code
- Ratio of business-readable scenarios
- Test failure rate during CI
- Defect rate post-release
- Scenario coverage trend

ATDD maturity improves structural predictability.

---

## 13. Benefits of FFV-Governed ATDD

Under FFV, ATDD becomes:

- Measurable (through Evidence)
- Enforceable (through gates)
- Traceable (through scenario linkage)
- Audit-ready
- AI-contained

This transforms ATDD from a good intention into a structural discipline.

---

## 14. Minimal ATDD Configuration for a New Small Project

Minimum setup:

- One FFV hypothesis
- At least 3 acceptance scenarios
- Automated BDD execution in CI
- Evidence referencing scenario IDs
- Invariant scanning enabled
- AI disclosure field active

No additional ceremony required.

---

## 15. Strategic Recommendations

- Start ATDD from the very first FFV
- Keep scenarios concise and business-focused
- Automate enforcement early
- Link scenarios directly to Evidence
- Never allow ReadyCD without passing acceptance tests

ATDD under FFV is not documentation.

It is executable business intent.

For a small team, this discipline ensures that speed does not replace clarity, and that AI acceleration does not bypass stakeholder alignment.

FFV makes ATDD durable by embedding it into governance.

Without FFV, ATDD depends on team willpower.

With FFV, ATDD becomes structurally enforced.

---

## 16. Integrating Infrastructure as Code (IaC – Terraform)

ATDD under FFV must not stop at application behavior. In modern systems, infrastructure behavior directly affects business outcomes. Therefore, Infrastructure as Code (IaC) must be governed under the same Evidence and invariant discipline.

Terraform (or equivalent IaC tooling) must be treated as:

- Versioned code
- Subject to invariants
- Covered by validation pipelines
- Traceable in Evidence

### 16.1 Terraform Within FFV Structure

Infrastructure changes must:

- Be linked to an FFV hypothesis
- Declare operational KPI impact (latency, availability, cost)
- Define rollback strategy
- Respect security invariants

Example:

Hypothesis:
"Auto-scaling configuration will reduce average API latency by 20%."

ATDD Scenario (Infrastructure-Level):
Given production load above threshold
When auto-scaling policy triggers
Then new instance is provisioned within 60 seconds
And average latency decreases below defined SLA

Infrastructure becomes testable intent, not manual configuration.

### 16.2 Terraform Invariants

Terraform must respect invariants such as:

- No public exposure without explicit approval
- Mandatory tagging standards
- Encryption enabled for storage resources
- RBAC roles explicitly declared
- No hardcoded secrets in tf files

Invariant scanning tools (e.g., tfsec, checkov) must run in CI.

Terraform plans must be validated before apply.

---

## 17. CI/CD Integration – Azure DevOps and GitHub Actions

ATDD enforcement under FFV requires automated pipeline integration.

Whether using Azure DevOps (ADO) or GitHub Actions, the structural principles remain identical.

Pipelines must enforce:

- Acceptance test execution
- Invariant scanning
- AI disclosure presence
- Terraform validation
- Entropy metric update
- Evidence completeness verification

Manual override must be impossible.

---

### 17.1 Example – GitHub Actions Structure

Typical workflow stages:

1. Checkout
2. Install dependencies
3. Run BDD / ATDD tests
4. Run unit tests
5. Run invariant scanners
6. Run Terraform validate + plan
7. Upload artifacts
8. Block merge if failure

Branch protection must require successful workflow completion.

---

### 17.2 Example – Azure DevOps (ADO) Pipeline Structure

Pipeline stages:

- Build
- Test (BDD + Unit)
- Invariant Scan
- Terraform Validate
- Terraform Plan (non-prod)
- Manual approval gate (if required)
- Deploy

ADO Environments should enforce:

- Approval gates
- Security checks
- Required test completion

State transitions (ReadyCI → ReadyCD) must depend on pipeline success.

---

## 18. Unified Flow – Application + Infrastructure + Governance

```mermaid
flowchart TD
    A[Hypothesis] --> B[ATDD Scenarios]
    B --> C[Application Code]
    B --> D[Terraform Code]
    C --> E[BDD Tests]
    D --> F[Terraform Validate]
    E --> G[Invariant Scan]
    F --> G
    G --> H[Evidence Update]
    H --> I[Pipeline Gate]
```

This unified flow ensures that:

- Business behavior
- Infrastructure behavior
- Structural invariants
- AI containment

are validated before deployment.

---

## 19. Operational Recommendations for Small Teams

For a 2-developer project:

- Keep Terraform modules simple and explicit
- Use remote state with locking
- Automate plan review in pull requests
- Require both developers to review infrastructure changes
- Link Terraform changes to Evidence ID
- Never apply Terraform manually in production

CI/CD must remain lightweight but strict.

---

## 20. Strategic Conclusion

When ATDD, IaC, and CI/CD are integrated under FFV:

- Business intent becomes executable
- Infrastructure becomes testable
- Governance becomes automated
- AI remains contained
- Entropy remains observable

For a small team, this integration creates enterprise-grade structural discipline without enterprise-scale bureaucracy.

FFV does not add ceremony.

It connects behavior, infrastructure, and governance into one deterministic execution system.

