# OctoAcme Project Management Docs

This folder brings together OctoAcme's project management guidance for cross-functional projects. OctoAcme takes a customer-first, iterative approach: work starts by validating a business need, defining measurable outcomes, identifying stakeholders, and documenting an initial timeline, risks, and resource needs in a project one-pager. Once priority and team availability are agreed, the initiative moves into planning.

During planning, the team turns the approved initiative into a prioritized backlog with acceptance criteria, estimates, owners, milestones, dependencies, and a Definition of Done. In execution, a project board tracks work from backlog through delivery and QA. Teams deliver in small increments, use pull requests linked to issues, monitor progress and blockers, then release with verification and a rollback or mitigation plan. Retrospectives after sprints, releases, or incidents convert lessons into owned improvement actions.

The Project Manager coordinates plans, schedules, risks, dependencies, and communication; the Product Manager defines outcomes and prioritizes the backlog; developers build and test the work; QA validates quality and acceptance criteria; and stakeholders provide input and approvals. Teams coordinate through standups, weekly delivery or PM syncs, demos, and regular stakeholder updates. Status reporting covers progress, next steps, risks or blockers, and decisions needed, with a shared project document serving as the source of truth.

Quality is part of the delivery workflow: new logic receives unit tests, integration tests are added where applicable, and automated tests and linting run in CI before review. Security scans, end-to-end smoke tests for critical flows, and manual QA when needed add further checks. Releases require acceptance criteria to be met, passing CI and security scans, release notes, prepared smoke tests, and a documented rollback or mitigation plan.

## Documents

- [Project management overview](octoacme-project-management-overview.md) — principles, lifecycle, roles, and key artifacts.
- [Project initiation](octoacme-project-initiation.md) — validation, stakeholder alignment, one-pager, and decision gate.
- [Project planning](octoacme-project-planning.md) — backlog, estimates, Definition of Done, milestones, risks, and dependencies.
- [Execution and tracking](octoacme-execution-and-tracking.md) — team rhythm, project board, pull requests, quality, metrics, and escalation.
- [Risks and communication](octoacme-risks-and-communication.md) — risk register, stakeholder updates, incident communication, and escalation paths.
- [Release and deployment](octoacme-release-and-deployment.md) — release requirements, deployment checks, rollback, and release notes.
- [Retrospective and continuous improvement](octoacme-retrospective-and-continuous-improvement.md) — retrospective structure and action-item tracking.
- [Roles and personas](octoacme-roles-and-personas.md) — responsibilities and communication patterns for developers, product managers, and project managers.
