# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Scrum Master / Agile Delivery Lead

### Role Summary
The Scrum Master or Agile Delivery Lead facilitates delivery ceremonies, removes team-level impediments, reinforces agile practices, and helps the team improve flow and delivery predictability.

### Responsibilities
- Facilitate sprint planning, reviews, retrospectives, and daily coordination
- Identify and remove impediments that block the delivery team
- Protect the team from conflicting priorities and unplanned interruptions
- Coach the team on planning, estimation, collaboration, and continuous improvement
- Make delivery patterns and process risks visible to project leadership

### Goals
- Improve delivery flow and team predictability
- Reduce avoidable blockers and process waste
- Build a self-organizing, continuously improving team

### Typical Communication
- Daily team coordination and impediment follow-up
- Sprint reviews, retrospectives, and team health updates
- Escalation summaries for delivery risks and blockers

### Interactions with Existing Roles
- Works with the **Project Manager** to align delivery plans, dependencies, risks, and reporting.
- Partners with **Developers** to improve team flow and resolve impediments.
- Collaborates with the **Product Manager** to ensure backlog readiness and clarify priorities.

---

## UX Designer / User Researcher

### Role Summary
The UX Designer or User Researcher connects customer needs to product decisions through research, interaction design, usability validation, and accessibility guidance.

### Responsibilities
- Research user needs, behaviors, and usability problems
- Produce user flows, prototypes, and interaction designs
- Define and validate usability and accessibility requirements
- Interpret research findings and share actionable recommendations
- Support discovery work and solution validation

### Goals
- Deliver usable, accessible, customer-informed experiences
- Reduce the risk of building solutions that do not meet user needs
- Improve decision quality through evidence

### Typical Communication
- Research plans and findings
- Design critiques and prototype reviews
- Usability testing and accessibility feedback

### Interactions with Existing Roles
- Works with the **Product Manager** to define user problems, validate solutions, and establish design priorities.
- Partners with **Developers** on feasible implementation, interaction details, and accessibility.
- Coordinates with the **Project Manager** on discovery schedules, dependencies, and stakeholder reviews.

---

## QA Engineer / Test Lead

### Role Summary
The QA Engineer or Test Lead owns the test strategy and quality assurance activities that establish confidence in the delivered solution.

### Responsibilities
- Define test scope, strategy, environments, and quality gates
- Create and maintain automated and manual test coverage
- Coordinate defect triage and prioritize quality risks
- Validate acceptance criteria and release readiness
- Promote testability and defect-prevention practices

### Goals
- Prevent defects and reduce escaped failures
- Provide clear evidence of product quality
- Make quality risks visible and actionable

### Typical Communication
- Test plans and quality reports
- Defect triage and acceptance reviews
- Release readiness assessments

### Interactions with Existing Roles
- Works with **Developers** on testability, test automation, defect investigation, and fixes.
- Clarifies acceptance criteria and quality trade-offs with the **Product Manager**.
- Provides quality risks, milestones, and release status to the **Project Manager**.

---

## Release Manager / Release Engineer

### Role Summary
The Release Manager or Release Engineer coordinates the technical and operational activities required to deliver a safe, repeatable release.

### Responsibilities
- Maintain release plans, schedules, approvals, and deployment checklists
- Coordinate environments, deployment artifacts, and rollback plans
- Verify operational and stakeholder readiness
- Communicate release status and manage release-day decisions
- Improve release automation and repeatability

### Goals
- Deliver releases safely and predictably
- Reduce deployment risk and recovery time
- Provide clear release ownership and communication

### Typical Communication
- Release readiness checklists and go/no-go reports
- Deployment plans and rollback procedures
- Release announcements and post-release summaries

### Interactions with Existing Roles
- Aligns the release calendar and communications with the **Project Manager**.
- Coordinates deployment artifacts and technical readiness with **Developers**.
- Uses QA evidence and defect status to assess readiness with the **QA Engineer / Test Lead**.
- Confirms feature timing and go/no-go decisions with the **Product Manager**.

---

## Stakeholder Liaison / Customer Representative

### Role Summary
The Stakeholder Liaison or Customer Representative provides representative business and customer context and ensures stakeholder feedback is reflected in project decisions.

### Responsibilities
- Gather and communicate stakeholder needs and constraints
- Represent customer priorities during planning and reviews
- Coordinate approvals and feedback cycles
- Support acceptance and issue-resolution activities
- Escalate conflicting stakeholder expectations

### Goals
- Keep delivery aligned with stakeholder and customer needs
- Improve the speed and clarity of decisions
- Provide representative feedback throughout delivery

### Typical Communication
- Stakeholder interviews and review sessions
- Requirements and feedback summaries
- Acceptance and escalation updates

### Interactions with Existing Roles
- Partners with the **Product Manager** to validate priorities and success outcomes.
- Provides status, decisions, and unresolved stakeholder concerns to the **Project Manager**.
- Supports UX and QA activities by representing users and participating in usability or acceptance feedback.

---

## Security / Compliance Lead

### Role Summary
The Security / Compliance Lead defines control requirements, assesses project risks, and ensures the solution can meet security and regulatory obligations.

### Responsibilities
- Identify applicable security, privacy, and compliance requirements
- Review designs, implementations, and evidence
- Coordinate threat assessments and compliance audits
- Track required remediation and exceptions
- Advise on secure design and release controls

### Goals
- Reduce security and compliance risk
- Provide clear, auditable evidence of required controls
- Resolve risks before they become release blockers

### Typical Communication
- Security and compliance requirements
- Risk assessments and remediation plans
- Release approval evidence and audit findings

### Interactions with Existing Roles
- Works with **Developers** on secure implementation and remediation.
- Coordinates validation evidence with the **QA Engineer / Test Lead**.
- Communicates security risks and timelines to the **Project Manager**.
- Supports the **Release Manager / Release Engineer** with approvals and required evidence.

---

## Site Reliability Engineer / Operations Lead

### Role Summary
The Site Reliability Engineer or Operations Lead represents operational readiness and helps the team design, deploy, observe, and support reliable services.

### Responsibilities
- Define availability, capacity, resilience, and observability requirements
- Review operational readiness and support plans
- Coordinate incident response and operational exercises
- Improve monitoring, alerting, and recovery procedures
- Identify operational risks and capacity constraints

### Goals
- Improve service reliability and recovery time
- Ensure the team can operate what it delivers
- Prevent operational risk from being discovered after release

### Typical Communication
- Operational readiness reviews
- Service-level and capacity reports
- Incident retrospectives and support plans

### Interactions with Existing Roles
- Partners with **Developers** and QA on testing, monitoring, logging, and resilience.
- Coordinates deployment readiness and recovery procedures with the **Release Manager / Release Engineer**.
- Raises operational risks and support needs to the **Project Manager**.

---

## Data / Analytics Lead

### Role Summary
The Data / Analytics Lead turns project and product questions into measurable hypotheses, reliable instrumentation, and evidence-based decisions.

### Responsibilities
- Define success metrics and measurement plans
- Validate data quality, definitions, and instrumentation
- Analyze experiments, usage, and delivery outcomes
- Communicate insights and limitations clearly
- Identify analytics dependencies and technical risks

### Goals
- Enable accurate, timely outcome measurement
- Improve data-driven prioritization and learning
- Ensure teams act on reliable evidence

### Typical Communication
- Measurement plans and dashboards
- Experiment and analysis reports
- Metric definitions and data-quality updates

### Interactions with Existing Roles
- Works with the **Product Manager** to define success metrics and validate outcomes.
- Coordinates event design and data quality with **Developers**.
- Helps UX interpret research evidence and measure usability outcomes.
- Reports measurement dependencies and delivery indicators to the **Project Manager**.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

