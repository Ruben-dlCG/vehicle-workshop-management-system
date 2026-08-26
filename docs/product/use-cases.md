# Use Cases

This document specifies the product's primary operational and transactional workflows from a user perspective.

It complements the [Actors](https://github.com/Ruben-dlCG/vehicle-workshop-management-system/blob/main/docs/product/actors.md) document:
- **Actors** defines who participates, what role they play, and where their authority begins and ends.
- **Use Cases** define how those actors interact through concrete workshop workflows.

> ⚠️ **Project Scope Note:** This version of the Use Cases exclusively captures **Phase 1 (MVP)** application requirements. It deliberately favors **coherent, implementable and sufficiently general workflows** over exhaustive domain formalization. Where the exact rule is not necessary to protect MVP coherence, the workflow remains intentionally open and may be refined at a later stage if needed.
>
> The Use Cases describe business/domain behavior. Implementation details belong in their relevant documentation (e.g., ADRs), unless they are themselves a meaningful domain rule.

---

## 📥 UC-01 — Receive Vehicle and Initialize Ticket

### Goal

Register a vehicle reception, establish the Client and Vehicle context, and initialize the Ticket representing the workshop visit.

### Actors

- **Authorized User / Service Advisor** — performs the reception and initializes the Ticket.

### Preconditions

- A vehicle has arrived at the workshop.
- An appointment may or may not exist.

### Main Success Scenario

1. The Service Advisor identifies the Client and Vehicle.
2. The system retrieves existing Client/Vehicle information when available.
3. The Service Advisor records the initial reception information.
4. The Service Advisor confirms reception.
5. The system creates or activates the relevant Client and Vehicle records.
6. The system creates the Ticket in its initial operational state.
7. The requested work is represented as the initial Ticket scope and corresponding Task(s).

### Alternative Flows

**1a — Walk-in / No Appointment**

The Service Advisor creates the reception information manually and continues the normal flow.

**2a — Existing Client / Vehicle**

Existing records are reused and updated only where permitted.

**3a — Reception Cancelled**

Temporary reception data is discarded and no operational Ticket is initialized.

### Postconditions

- A Ticket exists for the workshop visit.
- The Client and Vehicle context is available.
- Initial authorized work is represented in the Ticket.

---

## 🔧 UC-02 — Claim and Work on Task

### Goal

Allow a Mechanic to claim an available Task and perform authorized Labor Lines while respecting technical capability and Task concurrency rules.

### Actors

- **Mechanic**

### Preconditions

- A Task exists within a Ticket.
- The Task is available for work.
- The Mechanic is eligible to perform the applicable Labor Lines.

### Main Success Scenario

1. The Mechanic selects an available Task.
2. The system validates that the Task can be claimed by the Mechanic.
3. The Mechanic becomes the active worker for the Task.
4. The Mechanic performs applicable Labor Lines, while adding internal Material Lines as needed.
5. The Mechanic records relevant technical evidence, notes and Unexpected Findings as needed.
6. The Mechanic completes or releases their current work.

### Alternative Flows

**2a — Mechanic Is Not Eligible for a Labor Line**

The system prevents the Mechanic from locking the Task for work because the difficulty assigned to the current available Labor Line(s) exceeds the Mechanic's technical tier.

**2b — Task Requires a Higher Tier Later**

A Task may legitimately begin with lower-tier Labor Lines and later require higher-tier work.

This does **not** mean that the Task itself has undergone a Difficulty Upgrade.

**2c — Task Takeover**

Another eligible Mechanic may take over the active Task, temporarily gaining exclusive writing permission, according to the workshop's takeover rules.

The previous work remains preserved and read-only.

### Postconditions

- Performed Labor Lines are recorded against the Task.
- Work remains traceable to its Mechanic.
- Task state reflects the current lifecycle position.

### Domain Rules

- A **Task** represents a coherent unit of workshop work.
- A **Labor Line** represents a concrete labor operation performed within a Task.
- A Task may contain multiple Labor Lines.
- Technical tier applies to **the work being performed**, not necessarily to the Task as a whole.
- A Task therefore does not need to have one fixed technical tier from beginning to end.

### Task Concurrency

A Task has **one active worker at a time**.

Other Mechanics may:

- Inspect the Task and its previous work.
- See relevant information and context.
- Take over the Task when appropriate.
- Continue by adding their own Labor Lines if they are eligible.

Previous Mechanics' Labor Lines remain read-only to other Mechanics.

---

## 🔍 UC-03 — Perform Task Diagnosis

### Goal

Perform a concrete diagnostic Task, record diagnostic work and the final technical conclusion, and obtain required technical validation.

> 🗈 Diagnosis is formal technical work intended to establish a technical conclusion. It may contain multiple labor lines and may require different technical tiers.

### Actors

- **Mechanic** — performs diagnostic work and formulates the diagnosis.
- **Co-signer** — validates or disputes the diagnosis when required.
- **Resolver** — processes a disputed diagnosis.

### Preconditions

- A Ticket exists.
- A concrete `DIAGNOSIS` Task exists within the Ticket.
- The Task is available for diagnostic work.
- The Mechanic is eligible for the applicable Labor Lines according to difficulty and technical tier.

### Main Success Scenario

1. The Mechanic begins work on the Diagnosis Task.
2. The system records or resumes diagnostic work.
3. The Mechanic performs diagnostic Labor Lines and records observations, evidence, reasoning and, when applicable, Unexpected Findings.
4. The Mechanic determines that sufficient evidence exists to formulate a reliable diagnosis.
5. The Mechanic records the diagnostic conclusion.
6. The Diagnosis Task is completed.

### Alternative Flows

**4a — Insufficient Evidence / Diagnostic Uncertainty**

1. The Mechanic records the evidence and inability to conclude.
2. The situation is treated as either:
   - **Amplification** — more evidence/work is needed, but the required technical capability has not increased.
   - **Difficulty Upgrade** — higher technical capability is required.
3. If the Mechanic cannot reliably distinguish the two, the Authorized User acts as the decision gate.

> 🗈 Amplification makes the Task available for another suitable Mechanic, while Difficulty Upgrade follows UC-03a.

**6a — Co-sign Approved**

1. The system determines that diagnostic Co-sign is required to complete the Task.
2. The Co-signer reviews the gathered evidence, notes and submitted conclusion.
3. The Co-signer may perform limited verification.
4. The Co-signer validates the Diagnosis.

> 🗈 Substantial additional diagnostic work remains part of the Diagnosis workflow rather than becoming ordinary Co-sign work.

**6b — Co-sign Disputed**

1. The system determines that Co-sign is required.
2. The Co-signer either disagrees with the proposed diagnostic conclusion or considers that there is a lack of supportive evidence.
3. the Co-signer records the dispute and reasoning.
4. The Diagnosis enters Dispute Resolution.

## Resolver Outcomes

The Resolver reviews the original Diagnosis, Co-sign result and evidence.

The Resolver may:

  - Uphold the original Diagnosis.
  - Require further diagnostic work, resulting in Amplification.
  - Request a Difficulty Upgrade.

## Postconditions

- Diagnostic work and evidence are preserved.
- A validated diagnostic conclusion exists when the Diagnosis completes.
- Any subsequent Repair or additional work follows its appropriate workflow.

### Task Continuity

Before the diagnostic conclusion is recorded, the Task may be paused and later resumed by another eligible Mechanic.

Previous diagnostic Labor Lines remain read-only context. New work is recorded separately.

---

## ⬆️ UC-04 — Request Diagnostic Difficulty Upgrade

### Goal

Change the technical capability available to formulate a Diagnosis when the current capability is insufficient.

> 🗈 A Difficulty Upgrade concerns the **capability required to reach a technical conclusion**. It is distinct from a Task simply containing Labor Lines of different difficulty.

### Actors

- **Mechanic / Resolver** — requests the change.
- **Authorized User** — authorizes the applicable technical tier.

### Preconditions

- The current technical capability is considered insufficient to formulate a reliable Diagnosis.

### Main Success Scenario

1. A Difficulty Upgrade request is recorded.
2. The Authorized User evaluates the request.
3. The Authorized User approves the applicable higher technical capability.
4. The system records the change.
5. Diagnostic work continues under the new capability.

> 🗈 Multiple approved changes may occur during the Task lifecycle.

### Alternative Flows

**3a — Request Rejected**

The request is rejected. The current capability remains unchanged and Diagnosis may continue under it.

### Postconditions
- The Diagnosis Task remains active.
- Each approved change remains historically traceable.

---

## ⁉️ UC-05 — Record and Manage Unexpected Findings

### Goal

Record unexpected conditions discovered during workshop work, determine whether they require explicit reporting, and allow them to follow an independent lifecycle.

> 🗈 Unexpected Findings are first-class technical observations, not belonging to the current agreed Ticket Scope.

### Actors

- **Mechanic** — discovers and records Unexpected Findings.
- **Assessor** — evaluates explicitly reported Unexpected Findings.
- **Investigator** — performs Investigation when required.
- **QA / Co-signer** — may identify or review Unexpected Findings within their respective processes.

### Preconditions

- An unexpected condition is discovered during workshop work.

### Main Success Scenario

1. The Mechanic records the Unexpected Finding in the current Task context.
2. The system makes the Unexpected Finding visible in the relevant Task and Ticket context.
3. The Mechanic determines whether continuing the current work is appropriate.
4. If the Unexpected Finding is non-disruptive, the Task continues and the finding remains recorded.

### Alternative Flows

**3a — Disruptive / Uncertain Unexpected Finding**

1. The Mechanic considers whether continuing may:
   - Make later Investigation or Diagnosis more difficult.
   - Cause avoidable additional work.
   - Invalidate or affect the authorized original work.
2. The Unexpected Finding is explicitly reported.
3. The Task is interrupted.
4. The Unexpected Finding enters Assessment.

> 🗈 Investigation is internal validation work derived from an Unexpected Finding. It seeks to establish implications, impact, causes, consequences and relationship to authorized work. Investigation is not to be seen as formal Diagnosis.

### Assessment Outcomes

The Assessor reviews the evidence and performs a limited technical assessment.

> 🗈 Assessment evaluates whether an explicitly reported Unexpected Finding is supported and what its immediate implications are. It is a limited validation process, not an unlimited escalation chain, nor a Diagnosis.

The Assessor may determine:

- **a. Unexpected Finding upheld and further action required** → the assessment result determines the next workflow.
- **b. Unexpected Finding exists but interruption is not justified** → the Task resumes and the finding follows its independent lifecycle.
- **c. Unexpected Finding is a false positive or already covered by the current Ticket scope** → the finding is rejected and the Task resumes.
- **d. Unexpected Finding exists but its implications cannot be established** → Investigation is triggered.

> 🗈 If a relevant Unexpected Finding is discovered during QA or Co-sign, it is reported through this same finding mechanism.

### Postconditions

- The Unexpected Finding remains permanently recorded.
- The Unexpected Finding remains traceable to its originating Task and Ticket.
- Its lifecycle may continue independently of the originating Task.

---

## 🤝 UC-06 — Alter Ticket Scope

### Goal

Handle situations where the authorized Ticket scope must change, obtain the Client's decision, and materialize approved additional work as new Task(s).

> 🗈 Scope Alteration changes **Ticket scope**, not the scope of an existing Task.**

### Actors

- **Authorized User / Service Advisor** — manages Scope Alteration when operational authority is required.
- **Client** — approves or rejects proposed changes and may proactively request additional work.
- **Mechanic / Assessor / Investigator / other technical actors** — provide the technical conclusion establishing the need for change.

### Preconditions

- A technical conclusion or Client request establishes that Ticket scope must change.

### Main Success Scenario

1. The system records the proposed Scope Alteration against the Ticket.
2. The Client receives the information required to decide.
3. The Client approves the proposed additional work.
4. The system records the approved scope change.
5. The system creates one or more Tasks representing the newly authorized work.
6. The new Task enters the normal Task workflow.

> 🗈 Existing Tasks retain their original scope and lifecycle.

### Alternative Flows

**1a — Client Proactively Requests Additional Work**

The Client requests additional work during the Ticket lifecycle. The Authorized User receives the request and may approve it, creating new Tasks for the updated scope where applicable.

**3a — Client Rejects**

The rejection is recorded. No executable Task is created for the rejected work and the existing Ticket scope remains unchanged.

**3b — Client Partially Approves**

Only approved work becomes executable Tasks.

**3c — Existing Task Scope Must Be Replaced**

When a Client rejects the current plan but authorizes a different repair plan, the original Task is closed according to its lifecycle and a new Task represents the newly authorized work.

The historical work already performed remains preserved.

**3d — Full Client Reversal**

When the Client requests that all remaining work stop, executable unfinished Tasks are stopped according to the applicable lifecycle and completed work remains available for billing/review.

### Postconditions

- Ticket scope reflects the Client's decision.
- Approved additional work is represented by executable Tasks.
- Historical work is preserved.

---

## 🛡️ UC-07 — Perform Quality Control Review

### Goal

Review completed workshop work, verify its technical quality and recorded labor/material usage, and either approve the work or reject specific defective operations.

### Actors

- **QA** — performs the quality review.

### Preconditions

- A Task has reached the QA stage.
- The QA actor is eligible to review the work.

### Main Success Scenario

1. The QA reviews the completed work.
2. The QA compares the physical result with the recorded Labor Lines and associated Material Lines.
3. The QA verifies the work and material usage.
4. The QA approves the Task.
5. The Task becomes completed and available for the appropriate administrative/billing workflow.

> 🗈 Rejection of one Labor Line does not automatically invalidate unrelated sibling Labor Lines.

### Alternative Flows

**2a — Material Allocation Correction**

The QA identifies an incorrect, excessive or otherwise non-billable Material Line.

1. The QA marks the affected Material Line as non-billable.
2. The correction and reasoning are recorded.
3. The QA continues the review.

**2b — Labor Line Technical Rejection**

The QA identifies defective or unacceptable work.

1. The QA rejects the specific Labor Line.
2. The QA records the technical reason.
3. The rejected work is marked non-billable as applicable.
4. Related Material Lines may be made non-billable when they belong exclusively to the rejected operation.
5. The Task returns to the appropriate repair/rework workflow.
6. The original rejected work remains historically traceable.

### Postconditions

- Approved work is QA-validated.
- Rejected work is explicitly identified and traceable.
- Billability reflects QA corrections.

### Domain Rules

- QA rejection is **line-level**, not automatically a rejection of unrelated sibling Labor Lines.
- The QA validates performed work; it does not replace Diagnosis, Investigation or Client authorization.
- QA findings remain traceable to the reviewed work.

---

## 🧾 UC-08 — Compile and Settle Client Invoice

### Goal

Review completed Ticket work, compile the billable financial record, obtain payment, and close the Ticket.

### Actors

- **Authorized User / Service Advisor / Administrator**

### Preconditions

- Ticket work has reached the billing stage.
- Completed and cancelled work has been reconciled sufficiently for invoicing.

### Main Success Scenario

1. The Authorized User initializes an Invoice draft.
2. The system gathers the relevant Labor Lines and Material Lines through their Task relationships.
3. The system distinctively displays non-billable lines.
4. The Authorized User reviews the draft and its supporting line-level information.
5. The Authorized User finalizes the financial ledger.
6. The system explicitly excludes all non-billable lines to generate the final Invoice.
7. The Invoice becomes payable.
8. The Client completes payment.
9. The Invoice is marked paid.
10. The Ticket is closed.

### Alternative Flows

**4a — Line-Level Billing Correction**

The Authorized User identifies an erroneous or inappropriate billable/non-billable line and changes it before finalization.

**6a — No Billable Amount Remains**

If no billable amount remains, the system does not create an ordinary payable Invoice and the case follows the workshop's administrative reconciliation process.

**8a — Client Disputes a Charge**

The dispute is recorded and the Invoice follows the applicable financial dispute process without altering the historical technical record.

### Domain Rules

- QA may affect line billability.
- Invoice compilation traverses the Ticket → Task → Labor Line → Material Line relationships.
- Final financial totals are frozen before payment.
- Non-billable work remains historically recorded even when excluded from the final Client charge.

---

## 📝 UC-09 — Amend Administrative Ticket Information

### Goal

Allow authorized administrative actors to update relevant Ticket-level information while preserving its history and making the change visible to affected workshop actors.

### Actors

- **Authorized User / Service Advisor**

### Preconditions

- An operational Ticket exists.
- The actor has authority to modify the relevant administrative information.

### Main Success Scenario

1. The Authorized User opens the Ticket.
2. The User adds or modifies administrative notes or relevant Ticket information.
3. The system records the change.

> 🗈 Ticket-level information remains distinguishable from technical evidence recorded within Tasks.

### Postconditions

- The previous and new information remain traceable where historical tracking is required.
- Affected workshop actors can become aware of the updated context.

---

## 📬 UC-10 — Review Updated Ticket / Task Activity

### Goal

Allow Mechanics to become aware of relevant Ticket-level changes that may affect their active work.

> 🗈 The purpose of this workflow is **information synchronization**, not real-time collaboration. The MVP does not require continuous live synchronization between Mechanics.

### Actors

- **Mechanic**

### Preconditions

- The Mechanic is working on or has access to a Task belonging to the affected Ticket.
- Relevant Ticket activity has changed since the Mechanic last reviewed it.

### Main Success Scenario

1. The Mechanic opens or refreshes their Task workspace.
2. The system determines whether relevant Ticket activity has changed.
3. The system presents an indication that updated information is available.
4. The Mechanic reviews the relevant activity.
5. The system records that the update has been seen.

### Alternative Flows

**2a — No New Activity**

The Task renders normally without an update indication.
