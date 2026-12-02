# Hospital appointments UML model

Coursework for Software Design, October and November 2026, in the online Systems Engineering program of Fundación Universitaria del Área Andina, a university in Bogotá. The course case is an appointment system for Hospital Central San Rafael, and this repository holds its UML model, from the business view down to one sequence diagram per requirement. The model and the diagrams are in Spanish, the language of the course.

## Requirements

The case lists twelve functional requirements. Each one has its own use case diagram and its own sequence diagram.

| Code | Requirement |
|---|---|
| RF-01 | Check that doctors and consulting rooms are free |
| RF-02 | Send appointment confirmations and reminders |
| RF-03 | Book, reschedule and cancel appointments |
| RF-04 | Check the patient's insurance coverage |
| RF-05 | Produce management reports |
| RF-06 | Sign in with a role that limits what each user can do |
| RF-07 | Register patients |
| RF-08 | Manage doctors, specialties, schedules and consulting rooms |
| RF-09 | Record appointments |
| RF-10 | Check patients in when they arrive |
| RF-11 | Record the basic details of each consultation |
| RF-12 | Look up appointments |

## Contents

The StarUML project is [`model/hospital-appointments.mdj`](model/hospital-appointments.mdj), and each of its 35 diagrams is also in [`diagrams`](diagrams) as a PNG image.

| Folder | Diagrams |
|---|---|
| [`business`](diagrams/business) | The hospital areas and the subsystems in scope, the business use cases, a domain model with 15 concepts and the business objects as a robustness diagram |
| [`use-cases`](diagrams/use-cases) | Roles, an overview of the system and one diagram per requirement |
| [`structure`](diagrams/structure) | Classes, objects, components, the 12 packages of the design and deployment |
| [`sequences`](diagrams/sequences) | One sequence diagram per requirement |

## Selected diagrams

System use cases, with the seven actors:

![Overview of the system use cases](diagrams/use-cases/overview.png)

Classes, with the appointment states:

![Class diagram](diagrams/structure/class-diagram.png)

Booking, rescheduling and cancelling an appointment (RF-03):

![Sequence diagram for RF-03](diagrams/sequences/rf-03.png)

Business objects split into boundary, control and entity classes:

![Business objects](diagrams/business/business-objects.png)

## Modeling decisions

- The 39 use cases are shared between diagrams, so one that appears under several requirements is a single element of the model. They are linked by 22 include and 5 extend relationships, and among them generalization appears only between actors: Usuario generalizes Paciente, Médico, Personal administrativo and Dirección médica.
- An appointment goes through the six states of the EstadoCita enumeration: AGENDADA, CONFIRMADA, REPROGRAMADA, CANCELADA, PRESENTE and ATENDIDA.
- Conditional steps in the sequence diagrams use opt fragments with a guard, 16 in all, instead of extra diagrams.
- RF-11 stores only the basic details of a consultation, because the requirement leaves the clinical record out.
- The business objects follow the robustness analysis from the course reading: one control class for each of the 7 business use cases, 6 boundaries and 7 entities.

## Opening the model

Open `model/hospital-appointments.mdj` in StarUML 7.1 or later. The Casos de uso model holds the requirements, the sequences and, inside Diseño estructural, the structure diagrams. The Modelo del negocio model holds the four business diagrams, and the Análisis de robustez profile draws the boundary, control and entity icons.

## Team

This was a team project of four students. I rebuilt the use case model when the team's first file was lost, drew the class diagram, the business diagram and the robustness diagram, and brought my teammates' diagrams into the shared model, fixing the notation where it did not follow UML. I also wrote the course reports. My teammates drew the first use case diagrams, the sequence diagrams, the component and package diagrams, the object and deployment diagrams, the business use cases and the domain model.
