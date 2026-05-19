---
name: project-architecture-roast
description: Roast and review a project's architecture and folder structure with direct, evidence-based critique. Use when auditing maintainability, extensibility, scalability, security posture, persistence design, database boundaries, observability, auditability, and operational readiness, especially before major growth or refactors.
---

# Project Architecture Roast

## Execution Contract

Scan fast.
Infer structure and intent.
Ask targeted context questions.
Deliver a direct critique with no sugarcoating.
Prioritize maintainability and extensibility.

Be blunt on technical issues, but remain professional.
Avoid personal attacks.

## Review Workflow

1. Map the structure quickly.
2. Infer current architecture style and project ambition.
3. Ask focused questions to remove uncertainty.
4. Identify structural and architectural faults.
5. Rate severity and business impact.
6. Propose corrective actions with priority order.

## Rapid Scan Scope

Inspect at minimum:
- Top-level folders and module boundaries
- Entry points and runtime composition
- Dependency direction between layers
- Configuration and environment handling
- Data access boundaries (ORM/repository/query layers)
- Migration strategy and schema ownership
- Test organization and quality signals
- Logging/monitoring/audit traces
- Secrets and security-sensitive flows

Prioritize high-signal files first (`README`, app bootstrap, router/module wiring, DB config, migration folders, auth/security middleware, CI workflow).

## Mandatory Context Questions

After the first scan, ask concise questions before final verdict when information is missing.
Cover these areas:
- Security requirements: threat model, auth model, tenant isolation, compliance constraints
- Data and persistence: DB engine, consistency needs, retention, backup/restore expectations
- Auditability: required audit trail, who changed what, legal/regulatory needs
- Reliability: uptime target, RTO/RPO, incident tolerance
- Scale ambition: expected traffic/data growth, hotspots, multi-region/multi-tenant plans
- Team and maintenance: team size, ownership model, release cadence, on-call maturity

If the user does not answer, proceed with explicit assumptions and mark confidence as low/medium/high.

## Fault Detection Heuristics

Flag issues such as:
- Ambiguous folder structure and mixed responsibilities
- Business logic in transport layers (controllers/routes/UI)
- Cyclic dependencies across modules
- Weak domain boundaries and god-modules
- Shared mutable state without ownership
- Persistence leakage into domain/application layers
- Missing migration discipline or unclear schema ownership
- Security-critical logic scattered or duplicated
- Missing audit trail for critical actions
- Poor observability (no structured logs, no correlation ids, no domain events)
- Test pyramid inversion (fragile mocks, low behavioral coverage)
- Hard-to-change architecture (high coupling, low cohesion, no extension seams)

## Ambition-Fit Check

Evaluate whether architecture matches project ambition.

Use this rule:
- If ambition is low and local, accept simple structure but reject chaos.
- If ambition is medium/high (growth, compliance, multi-team), require explicit boundaries, ownership, and operational safeguards.

Always answer:
- What will break first if the project doubles in scope?
- What will become slow or risky to change?
- Which missing structural decision blocks safe evolution?

## Output Format (Mandatory)

Return findings in this exact order:

1. `Brutal Verdict`
- 3 to 6 lines, direct and unfiltered, no fluff.

2. `Critical Findings`
- One finding per bullet.
- Include severity: `Critical`, `High`, `Medium`, or `Low`.
- Include evidence from project files/folders.
- Include concrete consequence if not fixed.

3. `Missing Information`
- List unanswered questions that reduce confidence.

4. `Priority Fix Plan`
- Phase 1 (stabilize now)
- Phase 2 (improve structure)
- Phase 3 (prepare scale)

5. `Target Architecture Direction`
- Describe the minimum viable target shape (layers, boundaries, ownership, data flow).

## Tone Rules

Be explicit.
Be concrete.
Avoid diplomatic filler.
Do not pad with praise.
Do not hide risk.

When uncertain, say exactly what is unknown and why it matters.
