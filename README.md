# CS 255: System Analysis and Design

This repository contains my system analysis and design portfolio artifacts for the **DriverPass** platform, developed for CS 255 at Southern New Hampshire University.

## Included Documents
* **Business Requirements Document (`Business Requirements Doc.docx`):** Captures project scope, stakeholder objectives, functional and nonfunctional requirements, UI needs, assumptions, limitations, and a 15 week Gantt chart project schedule.
* **System Design Document (`System Design Doc.docx`):** Translates the business requirements into UML models (Use Case, Activity, Sequence, and Class diagrams) alongside hardware, software, tooling, and cloud infrastructure specifications.

---

## Project Reflection

### Project Summary
The client for this project was **DriverPass**, a driver education business owned by Liam and supported by an IT Officer (Ian), an office secretary, and a team of driving instructors. DriverPass needed a cloud based web platform accessible on desktop and mobile devices to address high DMV test failure rates by combining online study courses, DMV practice exams, and scheduled behind the wheel lessons. The system design supports five role based user types (Owner, IT Officer, Secretary, Driver, and Student), three training packages, scheduling across 10 vehicles and 10 drivers in 2 hour blocks, credit card processing, DMV compliance notifications, reservation audit logs, and csv compatible reporting.

### What I Did Particularly Well
I did a strong job translating raw interview notes and business goals into traceable requirements and consistent UML models. Every core business rule from the Business Requirements Document carries into the System Design Document, including preventing overbooking across the 10 car fleet, enforcing role based access control, logging reservation changes for accountability, and separating external integrations like the payment gateway and DMV updates. Structuring the class diagram with a clean inheritance hierarchy under a parent `User` class also laid a maintainable foundation for developers.

### Areas for Revision and Improvement
If I revised one part of these documents, I would expand the System Design Document with additional behavioral diagrams and a dedicated Entity Relationship Diagram (ERD). Right now the activity and sequence diagrams focus on student registration and lesson scheduling. Adding diagrams for edge cases like lesson cancellations, five attempt login lockouts, and automated DMV policy updates would give developers even clearer guidance. I would also standardize the visual styling across every diagram in Lucidchart, such as using strictly rounded UML action boxes and bullseye end nodes on the activity diagrams.

### Interpreting and Implementing User Needs
I interpreted DriverPass's needs by mapping every operational pain point from the client interview directly to specific features and constraints. For example, Liam wanted offline access to review business performance without risking duplicate bookings, so the design requires an active internet connection for live schedule updates while giving the Owner `.csv` and `.xlsx` export tools for offline review in Excel. Similarly, Liam's need for staff accountability shaped the audit log tracking, and Ian's security concerns drove the five attempt login lockout and administrative account controls. Keeping user needs at the center of design is critical because even well engineered software fails if it does not match how real people run their daily workflows.

### Approach to Software Design
My approach to designing software starts with locking down clear requirements, user roles, and system constraints before planning architecture or writing code. From there, I prefer a blended modeling strategy that pairs process modeling, like use case and activity diagrams, with object modeling, like class and sequence diagrams. Process models make it easy to validate step by step workflows with nontechnical stakeholders early, while object models give developers a modular blueprint for code and database structure. Going forward, I will continue relying on iterative requirement verification, modular UML documentation, and early edge case analysis to reduce rework during development.