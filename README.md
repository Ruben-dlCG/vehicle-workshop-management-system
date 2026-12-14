# Vehicle Workshop Management System

An internal management application designed to streamline and centralize the operational workflows of a vehicle repair workshop.

This project explores the design and development of a modular workshop management system, focusing on domain-driven business processes, separation of concerns, traceability and maintainable software architecture.

## 🎯 Project Overview

The system aims to connect the main operational activities of a vehicle repair workshop, from initial vehicle reception and work authorization to repair execution, quality assurance, inventory management and invoicing.

Rather than providing a complete ERP solution, the project focuses on the operational coordination and traceability required to manage repair workflows consistently.

## 📚 Project Documentation

The repository includes documentation covering product definition, business analysis, system requirements, architectural decisions and development standards.

### Product & Requirements

- [Project Vision](docs/product/project-vision.md) — Product purpose, objectives, target audience and scope.
- [Actors](docs/product/actors.md) — Identification of system actors and their responsibilities.
- [Business Workflow](docs/product/business-workflow.md) — Overview of workshop processes and their interactions.
- [Functional Requirements](docs/product/functional-requirements.md) — Formal specification of expected system behavior.
- [Use Cases](docs/product/use-cases.md) — Detailed representation of system interactions and use cases.

### Architecture & Design

- [Architectural Overview](docs/architecture/diagrams/architectural-overview.md) — Architectural structure and planned evolution across project phases.
- [Architecture Decision Records](docs/architecture/adrs/) — Documented architectural decisions and their rationale.
- [Workshop Database Design](docs/architecture/diagrams/workshop-database-eer-schema.md) — Database modelling and related diagrams.

### Development Standards

- [Definition of Done](docs/standards/definition-of-done.md) — Criteria used to assess completion of development work.

## 🛠️ Technology Stack

### Initial MVP

- **Language:** Java 21
- **Backend:** Spring Boot and Spring ecosystem
- **Presentation:** Spring MVC and Thymeleaf
- **Persistence:** Spring Data JPA and PostgreSQL
- **Testing:** JUnit 5 and Spring testing tools, including MockMvc
- **Containerization:** Docker

### Planned Future Technologies

- REST API development using Spring Boot.
- Mobile application development and local SQLite persistence.
- AWS infrastructure, including Amazon RDS and ECS.

The technology selection may evolve as implementation progresses and architectural requirements become clearer.

## 🚧 Development Status

The project has progressed through requirements analysis, business workflow modelling, domain exploration and initial architectural design.

The current focus is consolidating the initial design and preparing the implementation of the monolithic MVP.

The documented workflows and requirements describe the intended system behavior; they should not be interpreted as a statement that all specified functionality has already been implemented.

## 🚀 Roadmap

### Phase 1 — Monolithic MVP

Deliver the core workshop management system as a locally hosted web application.

Planned capabilities include:

- Customer and vehicle management.
- Vehicle reception and initial inspection.
- Work proposals and client authorization.
- Repair tickets and task management.
- Mechanic assignment and work tracking.
- Inventory and material management.
- Quality assurance and diagnostic workflows.
- Invoice preparation and financial review.

### Phase 2 — Future Evolution

Explore additional capabilities beyond the initial MVP:

- REST API to support alternative clients.
- Mobile application for workshop personnel.
- Offline operation and local data persistence.
- Synchronization between mobile devices and the central system.
- Cloud deployment and infrastructure evolution.

The scope and implementation details of future phases will be refined as the core application develops.

## 📌 Project Approach

This is a self-driven software engineering project intended to apply software design and development practices to a realistic business domain.

The work emphasizes understanding business requirements, modelling domain responsibilities, documenting architectural decisions and progressively validating design choices through implementation.

## Copyright & Usage

Copyright © 2026 Ruben-dlCG. All rights reserved.

Unless otherwise stated, the original source code, documentation, diagrams and other materials in this repository are protected by copyright and are not distributed under an open-source license.

No general permission is granted to reproduce, modify, redistribute, sublicense or create derivative works from these materials outside the permissions provided by applicable law and GitHub's Terms of Service.

Third-party dependencies, libraries and external materials remain subject to their respective licenses and ownership terms.

For permissions beyond those described above, please contact the copyright holder.
