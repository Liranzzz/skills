---
name: outcome-first-delivery
description: Plan or steer a new software product with AI builders and reviewers, keeping the primary user outcome tied to feasibility checks, a working end-to-end slice, and explicit release gates. Use for project kickoff, phase planning, or correcting scope drift; not for a routine isolated code edit.
---

# Outcome-first delivery

Use a lightweight product-and-development cycle, not Scrum ceremony by default. Adapt the depth to the project's risk and size. The user's explicit scope, tool choices, and authorization take precedence over this workflow.

## 1. Establish the product contract

State, briefly:

- the user's primary job and the real-world trigger;
- one observable end-to-end outcome that would prove the product helps;
- evidence from actual examples or workflows, separating observed facts from assumptions;
- non-goals and constraints, including the devices, accounts, data ownership, and integrations that matter.

Ask only for a missing answer that would materially change the approach. Do not treat a long feature list or polished PRD as proof that the primary job is understood.

## 2. Find the riskiest assumption before sequencing work

Identify the dependency most likely to invalidate the product promise, especially external-platform capabilities, permissions, data ownership, or a write path. Verify current capabilities from authoritative sources and, where practical, with a small disposable test in the user's actual environment. Label each claim as verified, inferred, or untested. Never describe a mock, prototype, or documentation claim as a working integration.

If the critical path cannot be tested yet, propose the smallest safe feasibility spike and a fallback. State how the fallback changes the product promise; do not silently redefine it.

## 3. Plan a thin vertical slice

Sequence the first build around the primary trigger-to-outcome path, spanning the minimum UI, logic, storage, integration, and recovery needed to prove it. Mock peripheral features freely, but do not mock the capability being validated. Give each slice:

- a user-visible outcome;
- dependencies and a meaningful pass/fail demonstration;
- acceptance checks on the user's actual surfaces;
- explicit exclusions.

If a platform or budget constraint requires horizontal groundwork first, explain its duration and the earliest point at which the end-to-end path becomes testable. Challenge any phase plan that pushes the core value behind secondary UI or features.

## 4. Assign work without losing ownership

The user remains the product decision-maker. An AI product lead maintains the product contract and priorities; a technical lead checks feasibility, architecture, security, and rollback; a builder implements the bounded slice; an independent reviewer tests the outcome and contradictions. One agent may fill multiple roles when simpler. Multiple models are optional, not evidence of rigor.

Give builders only the relevant brief, constraints, and acceptance checks. Before building, have a reviewer compare the proposed work with the product contract and flag missing or contradictory requirements.

## 5. Review evidence and decide

At each checkpoint, demonstrate what works with real or disposable test data, list what is still mock or unverified, and decide continue, revise, or stop. Verify writes by reading the authoritative store back. Log material product or architecture decisions with rationale, downside, strongest alternative, and owner. Seek user direction before changing the primary workflow, data owner, security posture, or external behavior.

Close with a compact status: proven outcome, remaining gap, highest current risk, and next smallest useful step. Do not call the project done because the screens look complete or a builder says the task succeeded.
