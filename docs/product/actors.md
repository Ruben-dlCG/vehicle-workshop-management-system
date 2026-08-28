# Actors

## Purpose

This document defines the workshop roles involved in the MVP domain, their general responsibilities, and their authority boundaries.

It complements the [Use Cases](https://github.com/Ruben-dlCG/vehicle-workshop-management-system/blob/main/docs/product/use-cases.md):
- **Actors** defines who participates, what role they play, and where their authority begins and ends.
- **Use Cases** define how those actors interact through concrete workshop workflows.

Therefore, when a Use Case changes or introduces an actor's responsibilities or authority, it is advised to review the corresponding section here.

> ⚠️ This is domain documentation, not an application-level RBAC specification.

## Actor Model

1. Technical capability and decision authority are different concepts.
2. Technical actors are responsible for the quality and evidence of the work they perform.
3. A process should resolve as far as its own responsibility allows.
4. Client-facing authorization belongs to the Client when additional billable work requires approval.
5. Reports preserve the evidence and reasoning produced by a process, independently of the next action.

## 🧑‍🔧 Mechanic
### Definition
A **Mechanic** is a workshop technician responsible for performing technical work on vehicles. Mechanics execute assigned labor, produce technical evidence and results, and contribute to diagnosis, investigation, repair, and verification according to their technical capabilities.
### Responsibilities
- Perform assigned technical work correctly and safely.
- Record relevant observations, evidence, findings, and results.
- Work within the technical capability required by the Labor Lines they execute.
- Preserve the integrity of the technical record for their work.
- Release or hand over active work when another mechanic must continue it.
### Can
- Execute Labor Lines whose difficulty does not exceed their technical tier.
- Participate in Diagnosis, Investigation, Repair/Execution, and other technical processes where eligible.
- Record Unexpected Findings and technical evidence.
- Continue work on a Task after an authorized takeover.
- Request technical escalation when they cannot reliably continue or conclude a process.
- Take over an active Task for labor logging.
### Cannot
- Execute Labor Lines beyond their technical tier.
- Authorize additional Client-billable work.
- Unilaterally change the authorized Ticket scope.
- Modify another mechanic's completed Labor Lines outside the applicable workflow.
- Acquire operational lock for more than a single Task at a time.

## 📝 Assessor
### Definition
An **Assessor** is a technical role responsible for evaluating an explicitly reported Unexpected Finding and determining whether the reported condition is supported, relevant, and significant enough to require further action. Assessment is a **limited technical validation** process.
### Responsibilities
- Review the Unexpected Finding and supporting evidence.
- Evaluate the reporter's interpretation.
- Confirm, reject, or determine that the Unexpected Finding cannot yet be established.
- Record the assessment and its reasoning.
- Determine when the Unexpected Finding requires the next technical process within the Assessor's authority.
### Can
- Review Unexpected Findings and their evidence.
- Confirm or reject a reported Unexpected Finding.
- Determine that an Unexpected Finding requires Investigation.
- Produce an Assessment Report.
### Cannot
- Authorize additional Client-billable work.
- Unilaterally alter the Ticket's authorized scope.
- Replace Investigation or Diagnosis when those processes are required.

## 🔎 Investigator
### Definition
An **Investigator** performs focused technical work derived from an established Unexpected Finding. Investigation is narrower and more targeted than formal Diagnosis: it seeks to understand the finding's impact, causes, consequences, and relationship to authorized work.
### Responsibilities
- Examine the Unexpected Finding using focused technical work.
- Produce evidence and observations relevant to its implications.
- Determine whether further technical work, additional authorized work, or no further action is required.
- Produce an Investigation Report.
### Can
- Perform Investigation within its authorized scope/allowance.
- Record evidence, observations, and conclusions.
- Recommend further Investigation, Diagnosis, Repair/Execution, or Scope Alteration where justified.
- Conclude that the Unexpected Finding is understood sufficiently for the next permitted action.
### Cannot
- Authorize additional Client-billable work.
- Unilaterally change Ticket scope.
- Turn Investigation into an unlimited substitute for Diagnosis.

## 🖋️ Co-signer
### Definition
A **Co-signer** independently evaluates a Diagnosis and determines whether its conclusion is sufficiently supported by the available evidence.
### Responsibilities
- Review the diagnostic conclusion and supporting evidence.
- Confirm the Diagnosis when sufficiently supported.
- Dispute the Diagnosis when the evidence does not adequately support it.
- Include relevant Unexpected Findings encountered during Diagnosis in the co-sign review where applicable.
### Can
- Review diagnostic evidence and conclusions.
- Perform limited verification.
- Confirm/sign a Diagnosis.
- Dispute a Diagnosis and provide supporting reasoning.
### Cannot
- Authorize additional Client-billable work.
- Arbitrarily rewrite the original Diagnosis as its author.
- Resolve a formal dispute themselves once the Diagnosis has been disputed.

## 🤝 Resolver
### Definition
A **Resolver** processes a disputed Diagnosis after a Co-signer has challenged the diagnostic conclusion.
### Responsibilities
- Review the original Diagnosis, Co-sign result, and evidence.
- Reassess the disputed conclusion.
- Establish whether the original Diagnosis is sufficiently supported.
- Supervise the technical resolution.
- Request further technical action when required.
### Can
- Uphold the original Diagnosis.
- Perform limited verification required to resolve the dispute.
- Request a Diagnostic Difficulty Upgrade when current capability is insufficient.
### Cannot
- Establish a new Diagnosis of their own.
- Authorize additional Client-billable work outside the applicable flow.
- Change Client scope unilaterally.

## 👍 Authorized User
### Definition
An **Authorized User** is a workshop role with operational and customer-facing authority beyond that of individual technical processes.
### Responsibilities
- Make operational decisions when a technical process cannot determine the next permitted action within its authority.
- Authorize relevant operational transitions.
- Manage customer-facing scope and authorization actions when required.
- Review technical reports when an operational decision is required.
### Can
- Review Assessment, Investigation, Diagnosis, and other technical reports.
- Approve or reject applicable Diagnostic Difficulty Upgrade requests.
- Decide between permitted operational paths when the technical process cannot determine the next action.
- Manage Scope Alteration when required.
- Initiate or manage Client authorization for additional work when required.
### Cannot
- Replace technical conclusions without appropriate technical basis.
- Treat operational authority as equivalent to technical capability.
- Bypass Client authorization for additional billable work.
### Authority Boundaries
The Authorized User is **not a universal approval gate**. If the technical result determines a permitted next action unambiguously, the system/process may proceed without intervention.

## ✅ QA
### Definition
**QA** is the workshop quality-control role responsible for verifying completed technical work and ensuring that recorded labor and material operations accurately represent acceptable work.
### Responsibilities
- Review completed Repair/Execution work.
- Verify labor and material lines against the physical result.
- Record quality findings and review notes.
- Produce the QA result/report.
### Can
- Review completed work and associated lines.
- Reject individual Labor Lines.
- Mark applicable work/material as non-billable when justified.
- Record Unexpected Findings encountered during QA.
- Approve the Task when QA requirements are satisfied.
### Cannot
- Authorize additional Client-billable scope.
- Replace the Diagnosis Co-sign process.

## 🧑 Client
### Definition
The **Client** is the person or organization requesting workshop services for a vehicle and authorizing the work within the agreed Ticket scope.
### Responsibilities
- Provide the service request and relevant information.
- Authorize agreed work.
- Decide whether proposed additional billable work is accepted or rejected.
### Can
- Request work.
- Approve or reject proposed Scope Alterations.
- Approve or reject additional work requiring Client authorization.
- Receive relevant technical and operational information.
### Cannot
- Determine technical conclusions.
- Assign Mechanics or manipulate internal technical workflow state.
- Automatically generate new Tasks from sent requests.

## Decision Authority Matrix

| Decision / Action | Mechanic | Assessor | Investigator | Resolver | Co-signer | QA | Authorized User | Client |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Execute assigned labor | ✓ | — | ✓* | — | — | — | — | — |
| Record technical evidence | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | — |
| Record Unexpected Finding | ✓ | ✓* | ✓* | ✓* | ✓* | ✓ | — | — |
| Conclude Assessment | — | ✓ | — | — | — | — | — | — |
| Produce Investigation Report | — | — | ✓ | — | — | — | — | — |
| Produce Diagnosis | ✓ | — | — | — | — | — | — | — |
| Validate Diagnosis | — | — | — | — | ✓ | — | — | — |
| Dispute Diagnosis | — | — | — | — | ✓ | — | — | — |
| Resolve disputed Diagnosis | — | — | — | ✓ | — | — | — | — |
| Request Diagnostic Difficulty Upgrade | ✓* | — | — | ✓ | — | — | — | — |
| Approve Diagnostic Difficulty Upgrade | — | — | — | — | — | — | ✓ | — |
| Perform QA | — | — | — | — | — | ✓ | — | — |
| Authorize additional billable work | — | — | — | — | — | — | ✓* | ✓ |
| Approve/reject Scope Alteration | — | — | — | — | — | — | ✓* | ✓ |

`*` Subject to the specific Use Case, technical capability, and workflow.

## Process Completion Responsibility

Completing a process and deciding every subsequent action are separate responsibilities. A process actor normally performs the process, records evidence/reasoning, issues its report, triggers an explicitly determined next action, and escalates only when the next decision exceeds its authority.

The Authorized User is therefore a decision gate **when needed**, not a mandatory stage after every technical report.

## Authority vs Technical Capability

Technical tier determines whether a Mechanic can execute work of a given difficulty. Decision authority determines whether an actor may make an operational or Client-facing decision.

```text
Mechanic Tier 3
      ≠
Authorized User
```
