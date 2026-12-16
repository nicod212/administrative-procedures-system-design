# Administrative Procedures Management System

**Academic systems analysis and design project · UTN, Facultad Regional Mendoza · 2026**

A collaborative, year-long Information Systems Engineering project focused on the design of a system for a service company that manages procedures on behalf of its clients.

> Project status: academic analysis and design. This repository contains design artifacts, not an implemented or deployed application. The original diagrams are in Spanish.

## Business problem

The proposed system supports procedure registration, document collection, configurable status transitions, consultant assignment, work schedules, cost configuration and client notifications. Each procedure type can require different documents and follow a different sequence of states.

## Design process

| Stage | Main deliverables |
| --- | --- |
| 1. Requirements and conceptual modeling | 16 use cases, detailed event flows, UI mockups, conceptual class model and state transitions |
| 2. Relational data modeling | Object-to-relational mapping, third normal form (3NF) as a design objective, business keys, primary and foreign keys, OID alternative and requirement-change scenarios |
| 3. Behavioral design | Class and sequence diagrams for registering a procedure and updating its status, responsibility assignment, DTOs and design patterns |

## Requirements and conceptual model

The team modeled 16 use cases, including procedure registration, document upload, status updates, scheduling and cancellation. Six use cases for this business were specified in detail during the first assignment.

[Full use case model (PDF)](docs/01-requirements/use-case-model.pdf) · [Conceptual class model (PDF)](docs/01-requirements/conceptual-class-diagram.pdf)

![Use case model](images/use-case-model.png)

### Procedure lifecycle

The state model includes registered, started, configurable intermediate states, expired, cancelled and completed procedures.

[Full state diagram (PDF)](docs/01-requirements/procedure-state-diagram.pdf)

![Procedure state diagram](images/procedure-state-diagram.png)

## Data modeling and evolving requirements

The conceptual model was mapped to a relational model using business keys and then explored using object identifiers (OID). The second assignment also examined two hypothetical changes to the original requirements:

- Procedures can reference other procedures (recursive many-to-many relationship).
- Clients can be individuals or legal entities (supertype/subtype modeling).

These are modeling exercises and are presented as a separate variant, not as features necessarily incorporated into the third assignment.

[Base ER model (PDF)](docs/02-data-model/base-entity-relationship-model.pdf) · [Extended class model (PDF)](docs/02-data-model/extended-class-diagram.pdf) · [Extended ER model (PDF)](docs/02-data-model/extended-entity-relationship-model.pdf)

## Behavioral design and patterns

Two representative use cases were developed in detail in the third assignment:

### Register a procedure

The design specifies selecting a procedure type, retrieving its costs and document requirements, checking consultant capacity and assigning a consultant under the active business criterion.

- **Strategy:** models alternative assignment criteria, such as fewer active procedures or greater experience with the procedure type.
- **Factory:** models selection of the assignment strategy.
- **GRASP and DTOs:** organize responsibilities and transfer information between collaborating objects.

[Register procedure sequence diagram (PDF)](docs/03-behavior/register-procedure-sequence.pdf)

### Update procedure status

The design models valid forward and backward transitions, cancellation, status history and notification of the client through the preferred communication channel.

- **Adapter and Factory:** model alternative notification channels, including email and WhatsApp.
- **Controllers, expert classes and persistence indirection:** separate coordination, business responsibilities and data access in the design.

[Update status sequence diagram (PDF)](docs/03-behavior/update-procedure-status-sequence.pdf) · [Behavioral class model (PDF)](docs/03-behavior/behavior-class-diagram.pdf)

The full sequence diagrams are large vector PDFs; open the files and zoom in to inspect their details.

## Tools and concepts

UML · Enterprise Architect · draw.io · requirements analysis · domain modeling · relational data modeling · GRASP · DTO · Strategy · Factory · Adapter

## Academic context and authorship

- Degree: Information Systems Engineering
- University: Universidad Tecnológica Nacional, Facultad Regional Mendoza
- Course: Systems Design (Diseño de Sistemas)
- Year: 2026
- Team: SCRUM (academic group)

The diagrams are collaborative coursework. Nicolás Day participated as a team member. This portfolio selection does not claim individual authorship of all deliverables. The documents reflect the academic design iterations and are not a production-ready specification.
