# Functional Requirements

This document contains the formal behavioral specifications for the workshop management pipeline. 

> ⚠️ **Project Scope Note:** This version explicitly captures **Phase 1 (MVP)** requirements. Advanced distributed cloud mechanics, automated background daemons, and offline synchronization rules are deferred to the Phase 2 development sprint cycle.

---

## 🛎️ FR-01 — Vehicle Reception and Ticket Initialization
- **FR-01.1** The system shall allow an Authorized User to register a vehicle reception.
- **FR-01.2** The system shall allow the reception to be associated with an appointment or created as a walk-in reception.
- **FR-01.3** The system shall create or retrieve the corresponding Client and Vehicle records.
- **FR-01.4** The system shall create a Ticket for the workshop visit.
- **FR-01.5** The system shall record the initial Client request and authorized Ticket scope.
- **FR-01.6** The system shall allow the Authorized User to materialize the initial authorized scope as one or more Tasks.
- **FR-01.7** The system shall preserve the original Client request as part of Ticket history.

---

## 🔒 FR-02 — Task Management and Eligibility
- **FR-02.1** The system shall allow an eligible Mechanic to claim an available Task.
- **FR-02.2** The system shall prevent simultaneous active write ownership of the same Task by multiple Mechanics.
- **FR-02.3** The system shall prevent simultaneous active writing of multiple Tasks by the same Mechanic.
- **FR-02.4** The system shall maintain the identity of the current worker while a Task is actively being worked on.
- **FR-02.5** The system shall allow an active Mechanic to release a Task so another eligible Mechanic may continue it.
- **FR-02.6** The system shall allow authorized Task takeover while preserving previous work and authorship.
- **FR-02.7** The system shall determine Task eligibility based on currently executable Labor Line(s).
- **FR-02.8** The system shall prevent a Mechanic from claiming or continuing a Task when no currently executable Labor Line is within their technical tier.
- **FR-02.9** The system shall preserve previous Mechanics' Labor Lines as read-only context for subsequent Mechanics.
- **FR-02.10** The system shall allow a Task to be continued by different Mechanics during its lifecycle.

---

## 📏 FR-03 — Labor Line Management
- **FR-03.1** The system shall allow an active eligible Mechanic to add Labor Lines from the applicable workshop Labor Line catalogue.
- **FR-03.2** The system shall associate each Labor Line with its Task.
- **FR-03.3** The system shall record the difficulty required by each Labor Line.
- **FR-03.4** The system shall prevent a Mechanic from executing a Labor Line whose difficulty exceeds their technical tier.
- **FR-03.5** The system shall allow multiple Labor Lines within the same Task.
- **FR-03.6** The system shall allow Labor Lines within the same Task to have different difficulties.
- **FR-03.7** The system shall preserve Labor Line authorship.
- **FR-03.8** The system shall prevent a Mechanic from modifying another Mechanic's Labor Line.
- **FR-03.9** The system shall preserve Labor Lines when Task ownership changes.
- **FR-03.10** The system shall support basic Labor Line ordering/prerequisite rules where required to prevent invalid execution.
- **FR-03.11** The system shall prevent execution of a Labor Line when its required prerequisite work has not been completed.

---

## ⏯️ FR-04 — Labor Work Interval Tracking
- **FR-04.1** The system shall record work intervals for performed Labor Lines.
- **FR-04.2** The system shall allow multiple work intervals to belong to the same Labor Line.
- **FR-04.3** The system shall record when actual work begins or resumes.
- **FR-04.4** The system shall record when an active work interval ends, including when work is paused or Task ownership changes.
- **FR-04.5** The system shall preserve work intervals as historical records.
- **FR-04.6** The system shall preserve valid recorded work even when a Labor Line remains incomplete.
- **FR-04.7** Work performed by other operational actors shall remain traceable, while their detailed Work Interval implementation is deferred.

---

## 🔩 FR-05 — Material Line and Inventory Management
- **FR-05.1** The system shall allow an eligible active Mechanic to associate Material Lines with performed Labor Lines where applicable.
- **FR-05.2** The system shall allow multiple units of a material to be recorded when required.
- **FR-05.3** The system shall verify material availability before accepting an allocation where inventory control applies.
- **FR-05.4** The system shall verify materials' set minimum stock threshold after accepting an allocation where inventory control applies.
- **FR-05.5** The system shall update inventory consistently with accepted allocations.
- **FR-05.6** The system shall preserve the association between Material Lines and parent Labor Lines.
- **FR-05.7** The system shall preserve Material Line history when Task ownership changes.
- **FR-05.8** The system shall allow authorized review processes to mark individual Material Lines non-billable without automatically invalidating parent or sibling lines.

---

## ⁉️ FR-06 — Unexpected Findings
- **FR-06.1** The system shall allow a Mechanic to record an Unexpected Finding discovered during workshop work.
- **FR-06.2** The system shall associate the Unexpected Finding with the originating Task and Ticket.
- **FR-06.3** The system shall distinguish Unexpected Findings from ordinary observations or technical evidence recorded as process-specific notes.
- **FR-06.4** The system shall allow an Unexpected Finding to remain recorded without interrupting the originating Task when continued work is appropriate.
- **FR-06.5** The system shall allow an Unexpected Finding to be explicitly reported when the actor determines that current work should be interrupted or escalated.
- **FR-06.6** The system shall preserve the Unexpected Finding independently from the originating Task lifecycle.
- **FR-06.7** The system shall make relevant Unexpected Findings visible to actors working on the affected Task or Ticket.
- **FR-06.8** The system shall preserve evidence and context associated with an Unexpected Finding.
- **FR-06.9** The system shall allow creation of Tasks originating from Unexpected Findings.
- **FR-06.10** The system shall preserve the lifecycle of the Unexpected Finding child Task independent from the Unexpected Finding parent Task.

---

## 📝 FR-07 — Assessment
- **FR-07.1** The system shall allow an eligible Assessor to review an explicitly reported Unexpected Finding.
- **FR-07.2** The system shall provide the Assessor with relevant evidence and context.
- **FR-07.3** The system shall allow the Assessor to record an Assessment result.
- **FR-07.4** The system shall support rejection of an Unexpected Finding.
- **FR-07.5** The system shall support an outcome where the Finding exists but does not require interruption of the originating Task.
- **FR-07.6** The system shall support an outcome where Investigation is required.
- **FR-07.7** The system shall preserve Assessment reasoning and result.
- **FR-07.8** The system shall allow the applicable next workflow to be initiated from the Assessment result.

---

## 🔎 FR-08 — Finding Investigation
- **FR-08.1** The system shall allow an Investigator to perform focused technical work derived from an Unexpected Finding.
- **FR-08.2** The system shall provide the Investigator with relevant Finding, Task, Ticket and evidence context.
- **FR-08.3** The system shall allow observations, evidence and reasoning to be recorded.
- **FR-08.4** The system shall record Investigation work separately from the originating Task.
- **FR-08.5** The system shall preserve Investigation work and traceability.
- **FR-08.6** Investigation within the authorized internal scope/allowance shall be non-billable.
- **FR-08.7** The system shall support an Investigation conclusion requiring no additional work.
- **FR-08.8** The system shall support an Investigation conclusion where required work is already covered by Ticket scope.
- **FR-08.9** The system shall support an Investigation conclusion where work outside current Ticket scope is required.
- **FR-08.10** The system shall support an Investigation conclusion where formal Diagnosis is required.
- **FR-08.11** The system shall allow an inconclusive Investigation to be referred to the appropriate decision actor for further Investigation, Diagnosis or another permitted path.

---

## 🩺 FR-09 — Diagnostic Task and Conclusion
- **FR-09.1** The system shall allow an eligible Mechanic to claim and work on a Diagnosis Task.
- **FR-09.2** The system shall allow multiple diagnostic Labor Lines within the same Diagnosis Task.
- **FR-09.3** Diagnostic Labor Lines shall use the same difficulty and technical-tier eligibility rules as other Labor Lines.
- **FR-09.4** Different diagnostic Labor Lines within one Task may require different technical tiers.
- **FR-09.5** The system shall allow diagnostic observations, evidence and reasoning to be recorded.
- **FR-09.6** The system shall allow the Mechanic to record a diagnostic conclusion when sufficient evidence exists.
- **FR-09.7** The system shall preserve diagnostic authorship and history.
- **FR-09.8** The system shall allow diagnostic work to be paused and continued by another eligible Mechanic.
- **FR-09.9** The system shall allow diagnostic uncertainty to be recorded when evidence is insufficient for a reliable conclusion.
- **FR-09.10** The system shall support Amplification when more evidence/work is required without increased technical capability.
- **FR-09.11** The system shall support Difficulty Upgrade when higher technical capability is required.
- **FR-09.12** The system shall allow an Authorized User to act as decision gate when a Mechanic cannot reliably distinguish Amplification from Difficulty Upgrade.

---

## ⬆️ FR-10 — Diagnostic Difficulty Upgrade
- **FR-10.1** The system shall allow an eligible Mechanic or Resolver to request a Difficulty Upgrade for a Diagnosis Task.
- **FR-10.2** The system shall allow an Authorized User to review the request.
- **FR-10.3** The system shall record approval or rejection.
- **FR-10.4** The system shall make the Diagnosis Task available to Mechanics eligible for the newly required capability when approved.
- **FR-10.5** The system shall preserve previous diagnostic work after a Difficulty Upgrade.
- **FR-10.6** The system shall allow multiple approved Difficulty Upgrades during the same Diagnosis lifecycle.
- **FR-10.7** The system shall distinguish Difficulty Upgrade from ordinary progression into Labor Lines of different difficulty.

---

## 🖋️ FR-11 — Diagnostic Co-sign
- **FR-11.1** The system shall allow a Diagnosis requiring independent validation to enter Co-sign.
- **FR-11.2** The system shall allow an eligible Co-signer to review Diagnosis evidence, notes and conclusion.
- **FR-11.3** The system shall prevent the original diagnostic author from independently validating their own Diagnosis where independent Co-sign is required.
- **FR-11.4** The system shall allow the Co-signer to validate the submitted Diagnosis.
- **FR-11.5** The system shall allow the Co-signer to dispute the submitted Diagnosis and record reasoning.
- **FR-11.6** The system shall allow limited verification during Co-sign without turning it into substantial additional diagnostic work.
- **FR-11.7** The system shall preserve the Co-sign decision and authorship.

---

## ⚖️ FR-12 — Diagnosis Dispute Resolution
- **FR-12.1** The system shall allow a disputed Diagnosis to enter Dispute Resolution.
- **FR-12.2** The system shall provide the Resolver with the original Diagnosis, Co-sign result and available evidence.
- **FR-12.3** The system shall allow the Resolver to record the resolution.
- **FR-12.4** The system shall support an outcome where the original Diagnosis is uphold.
- **FR-12.5** The system shall support an outcome where Amplification is required.
- **FR-12.6** The system shall support an outcome where a Difficulty Upgrade is requested.
- **FR-12.7** The system shall preserve dispute and resolution history.
- **FR-12.8** When additional technical work is required, the system shall return the case to the appropriate diagnostic workflow.

---

## 🤝 FR-13 — Ticket Scope Alteration
- **FR-13.1** The system shall allow an Authorized User to record a proposed Scope Alteration against a Ticket.
- **FR-13.2** The system shall allow proposed changes to include additional work established by a technical conclusion.
- **FR-13.3** The system shall allow the Client to approve or reject the proposed change.
- **FR-13.4** The system shall support partial Client approval.
- **FR-13.5** The system shall materialize approved additional scope as one or more new Tasks.
- **FR-13.6** The system shall preserve the original scope and historical work of existing Tasks when Ticket scope changes.
- **FR-13.7** The system shall allow a Client to request additional work during the Ticket lifecycle.
- **FR-13.8** Client requests for additional work shall be recorded as pending requests rather than immediately becoming executable Tasks.
- **FR-13.9** The system shall allow an Authorized User to review a Client request and convert an approved request into a Scope Alteration.
- **FR-13.10** The system shall allow a Client to request cessation/cancellation of remaining authorized work.
- **FR-13.11** The system shall preserve historical work after scope cancellation or replacement.
- **FR-13.12** The system shall preserve the original Client request and subsequent scope changes as traceable Ticket history.

---

## ✅ FR-14 — Quality Assurance Review
- **FR-14.1** The system shall allow an eligible QA actor to review a Task awaiting technical validation.
- **FR-14.2** The system shall provide QA with relevant Labor Lines, Material Lines, Unexpected Findings and recorded work context.
- **FR-14.3** The system shall prevent a QA actor from reviewing their own work where independent review is required.
- **FR-14.4** The system shall allow QA to approve technically valid work.
- **FR-14.5** The system shall allow QA to mark individual Labor or Material Lines non-billable.
- **FR-14.6** Marking one line non-billable shall not automatically invalidate unrelated sibling or parent lines.
- **FR-14.7** The system shall allow QA to reject an individual Labor Line for technical reasons.
- **FR-14.8** Rejected work shall remain historically traceable.
- **FR-14.9** The system shall allow QA to record review reasoning.
- **FR-14.10** The system shall preserve QA review identity and timing.
- **FR-14.11** QA review shall not itself modify Ticket scope or authorize additional Client-billable work.
- **FR-14.12** The system shall allow a technically valid Task to be completed even when individual lines are non-billable.

---

## 🧮 FR-15 — Invoice Draft and Financial Review
- **FR-15.1** The system shall allow an Authorized User to generate an invoice draft from eligible Ticket and Task information.
- **FR-15.2** The system shall gather relevant Labor Lines and Material Lines through their Ticket/Task relationships.
- **FR-15.3** The system shall display billability information during invoice review.
- **FR-15.4** The system shall keep non-billable work visible during financial review.
- **FR-15.5** The system shall provide relevant authorship, recorded work and QA context during invoice review.
- **FR-15.6** The system shall allow authorized billing review to correct eligible line-level billing decisions before invoice finalization.
- **FR-15.7** The system shall calculate the final invoice using only lines accepted for billing.
- **FR-15.8** The system shall freeze final financial totals when the invoice is finalized.
- **FR-15.9** The system shall preserve non-billable internal work for historical traceability.
- **FR-15.10** The system shall support payment and Ticket closure according to the applicable financial workflow.

---

## 📥 FR-16 — Ticket and Task Activity
- **FR-16.1** The system shall record relevant operational and administrative activity affecting Tickets and Tasks.
- **FR-16.2** The system shall identify users for whom relevant Ticket or Task activity may be important.
- **FR-16.3** The system shall indicate relevant activity occurring after an affected user's last recorded interaction with the Task.
- **FR-16.4** The system shall allow the user to review relevant activity from the affected Ticket or Task.
- **FR-16.5** The system shall allow reviewed activity to be marked as seen.

---

## ✍️ FR-17 — Administrative Ticket Information
- **FR-17.1** The system shall allow an Authorized User to create and edit administrative Ticket information.
- **FR-17.2** The system shall preserve relevant historical changes to administrative Ticket information.
- **FR-17.3** The system shall make material administrative changes available as relevant Task activity to affected workshop actors.
- **FR-17.4** The system shall keep administrative Ticket information distinguishable from technical evidence recorded within Tasks.

---

## 📓 FR-18 — Audit and Traceability
- **FR-18.1** The system shall preserve significant operational events affecting Tickets and Tasks.
- **FR-18.2** The system shall preserve Task ownership changes and takeovers.
- **FR-18.3** The system shall preserve Labor Line and diagnostic work authorship.
- **FR-18.4** The system shall preserve work interval history.
- **FR-18.5** The system shall preserve Assessment, Investigation, Co-sign and Dispute Resolution decisions.
- **FR-18.6** The system shall preserve Scope Alteration proposals and Client decisions.
- **FR-18.7** The system shall preserve QA decisions and line-level billing corrections.
- **FR-18.8** Historical operational information shall remain traceable after Task completion, cancellation, replacement or ownership changes.