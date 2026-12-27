# Best Bike Paths (BBP) — RASD & Design Document

This repository contains the **Requirements Analysis and Specification Document (RASD)** and the **Design Document (DD)** for **Best Bike Paths (BBP)**, a software platform that helps cyclists record trips, monitor bike path conditions, report obstacles, and discover ranked cycling routes.

The project was developed as a team of three students (**Matteo Enut**, **Andrea Giovanelli**, and **Fidel Guri**) at **Politecnico di Milano**.

---

## 📁 Repository Contents

* **`Assignment RDD AY 2025-2026.pdf`** — Official project specification describing the problem statement, scope, required deliverables, and document structure.
* **`RASD.pdf` (v2.0)** — Requirements Analysis and Specification Document covering:
  * Goals, world & shared phenomena, domain assumptions, dependencies, and constraints.
  * Product perspective with 11 scenarios, high-level UML class diagram, and state machine diagrams for trip recording and path reporting.
  * 28 functional requirements, use case diagram, 11 detailed use cases with sequence diagrams, performance requirements, design constraints, and quality attributes.
  * **Formal Analysis in Alloy:** static simulation for optimal path cost calculation and tie-breaking, plus temporal simulation for the automated obstacle confirmation and publication workflow.
* **`DD.pdf` (v1.0)** — Design Document covering:
  * **Architectural Design:** 3-tier microservices architecture (`User`, `Trip`, `Sensor Manager`, `Analysis`, `Contribution`, and `PathFinder` services), component & deployment views, runtime sequence diagrams, component interfaces, and architectural patterns (*API Gateway*, *Database per Service*, *Circuit Breaker*, *Event-Driven Pub/Sub*).
  * **User Interface Design:** Wireframes/mockups for public and private mobile screens.
  * **Requirements Traceability:** Complete mapping of functional requirements (`R1–R28`) to system components via a traceability matrix.
  * **Implementation, Integration & Test Plan:** Incremental integration order (`I0–I8`), feature milestones (`F1–F7`), and functional/non-functional system testing strategies.

---

## 🛠️ Tools Used

* **Documentation & Versioning:** LaTeX, Visual Studio Code, GitHub, Google Documents
* **Modeling & Mockups:** Astah UML, sequencediagram.org, Stitch
* **Formal Verification:** Alloy

---

## 👥 Authors

* **Andrea Giovanelli**
* **Matteo Enut**
* **Fidel Guri**
