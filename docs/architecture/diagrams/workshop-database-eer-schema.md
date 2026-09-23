# Entity Lifecycle & Workshop Relational Schema

This file documents the data layer constraints and entity relationships driving the logistics workflows.

> ⚠️ **Project Scope Note:** This ER model is designed to provide a coherent relational foundation for the MVP while leaving room for future workflows and offline-oriented capabilities, without modelling speculative functionality prematurely.

---

## 📊 Interactive Model
The entity-relationship structure is actively maintained and updated in Lucidchart to map data flows before implementation.

👉 [Launch Interactive Extended ER Diagram on Lucidchart](https://lucid.app/lucidchart/6a210dec-8a84-4b0c-881a-b9db306e6c1c/edit?viewport_loc=-550%2C-1110%2C3357%2C1542%2C0_0&invitationId=inv_65ed33ba-0e84-44a3-8c7d-8cff54ffcd8e)

## 🔑 Key Strategic Patterns Applied
- **UUID-based identifiers:** UUIDs are used as entity identifiers, supporting the project's future offline-first direction and allowing entities to be created independently in disconnected environments without relying on a centralized sequence.

- **Supertype/subtype modelling:** `Person` provides the shared identity structure for `Client` and `Account`, while `Item` provides the common structure for `Labor` and `Part`.

- **Task-driven workflows:** `Task` represents the common operational unit of work within a ticket. Its `type` identifies the workflow and allows different task types to follow different structures, lifecycle rules or completion/validation requirements. Task dependencies are represented through `TaskDependency`, allowing workflows such as Diagnosis → Repair to be explicitly modelled.

- **Active work ownership and history:** `Task.active_worker_id` represents the current operational lock/control holder, while `TaskParticipation` preserves historical periods of worker participation.

- **Review and validation processes:** Review workflows are modelled as independent processes with their own lifecycle and history, supporting scenarios such as Quality Assessment, diagnosis co-signing and dispute resolution while preserving previous results.

- **Billing and quality control:** Quality review is performed at line level, allowing individual labor or material lines to be rejected without invalidating unrelated lines. Billability is kept independent from technical acceptance, so a line may be technically accepted while remaining non-billable.

- **History and event logging:** A dedicated system event log is reserved for relevant operational and audit events.
> 🗈 The complete strategy for historical state, events and audit information is intentionally outside the scope of the first implementation.
