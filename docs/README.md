# OctoAcme Project Management Documentation

Welcome to the OctoAcme Project Management Docs. This directory contains the complete guide to how OctoAcme runs projects, manages risks, and delivers value to customers.

## Quick Overview

OctoAcme follows a structured, iterative approach to project management built on principles of customer focus, clear ownership, data-informed decisions, and psychological safety. Our processes span from project initiation through retrospectives, ensuring consistent execution and continuous improvement.

### OctoAcme's Project Management Approach

OctoAcme uses a five-phase project lifecycle that emphasizes iterative delivery and clear ownership. **Initiation** validates business need and stakeholder alignment, producing a lightweight one-pager with success metrics. **Planning** breaks work into shippable increments with acceptance criteria and identifies dependencies. **Execution** follows a structured team rhythm with daily standups, weekly delivery syncs, and embedded quality gates (unit tests, integration tests, security scanning, and manual QA). **Release** standardizes deployment with pre-release checklists and rollback procedures to reduce risk. **Retrospectives** capture learnings and convert them into actionable improvements tracked in the project backlog.

Execution practices center on transparent workflow management using GitHub Projects, small pull requests (≤400 lines) with mandatory CI checks and peer review, and a three-level blocker escalation path. Teams maintain a living risk register updated weekly during execution, with roles clearly distributed among Project Managers (coordination), Product Managers (vision and prioritization), and Developers (implementation and technical risk identification). Communication is formalized through weekly PM-to-PdM syncs, twice-weekly delivery team standups, and monthly stakeholder updates. This combination of structured workflows, defined personas, predictable communication cadences, and embedded quality practices creates a repeatable, scalable foundation that reduces single-person dependency risk while maintaining flexibility for iterative delivery and continuous improvement.

## Documentation Index

### Core Guides

- **[Project Management Overview](./octoacme-project-management-overview.md)** — Start here! Introduction to OctoAcme's approach, core roles, key artifacts, and high-level lifecycle.
- **[Project Initiation](./octoacme-project-initiation.md)** — How to validate and authorize new projects, align stakeholders, and create a lightweight plan.
- **[Project Planning](./octoacme-project-planning.md)** — Breaking work into shippable increments, identifying dependencies, and aligning timelines.
- **[Execution & Tracking](./octoacme-execution-and-tracking.md)** — Day-to-day execution, quality standards, team rhythm, and blocker escalation.
- **[Risk Management & Communication](./octoacme-risks-and-communication.md)** — Identifying, managing, and communicating risks; stakeholder updates; escalation paths.
- **[Release & Deployment](./octoacme-release-and-deployment.md)** — Standardized release processes, deployment checklists, and rollback procedures.
- **[Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)** — Capturing learnings, tracking improvements, and building a culture of continuous iteration.

### Reference

- **[Personas & Roles](./octoacme-roles-and-personas.md)** — Detailed definitions of Project Managers, Product Managers, and Developers used across OctoAcme docs.

## Key Principles

- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Each project has named Project Manager and Product Lead
- **Data-informed decisions**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning

## Core Roles

- **Project Manager (PM)**: Coordinates delivery, schedules, risk, and communications
- **Product Manager (PdM)**: Defines outcomes, prioritizes backlog, and measures success
- **Developers**: Implement features, collaborate on design and testability
- **QA/Testing**: Validates quality and acceptance criteria

## Communication Cadence

- Weekly sync between PM + PdM
- Twice-weekly standups for delivery team (or as agreed)
- Monthly stakeholder updates
- Ad-hoc escalations as needed

## Getting Started

1. **New to OctoAcme?** Start with [Project Management Overview](./octoacme-project-management-overview.md)
2. **Starting a new project?** Follow the [Project Initiation](./octoacme-project-initiation.md) guide
3. **In the thick of delivery?** Reference [Execution & Tracking](./octoacme-execution-and-tracking.md) and [Risk Management & Communication](./octoacme-risks-and-communication.md)
4. **Planning a release?** See [Release & Deployment](./octoacme-release-and-deployment.md)
5. **Wrapping up?** Conduct a retrospective using [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)

## Contributing to These Docs

To propose updates or additions to OctoAcme project management documentation, please use the [Process Doc Update issue template](.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml). This ensures that all updates are reviewed, align with existing processes, and incorporate stakeholder feedback.
