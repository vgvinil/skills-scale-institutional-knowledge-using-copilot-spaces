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

## (New) Delivery Lead

### Role Summary
Coordinates end-to-end delivery across teams for larger initiatives; focuses on cross-team sequencing and dependency resolution.

### Responsibilities
- Maintain the program-level schedule and milestone map
- Coordinate cross-team planning and synchronization meetings
- Track and resolve dependencies across teams
- Monitor end-to-end delivery risks and mitigations

### Interaction
- Works with PMs for scheduling/prioritization
- Aligns with PdM on scope and acceptance
- Partners with Technical Architect / Tech Leads on technical sequencing
- Coordinates with Release Manager for deployments

---

## (New) Technical Architect

### Role Summary
Defines system-level design and architecture direction; assesses technical risk for initiatives.

### Responsibilities
- Own high-level technical design and architecture decisions
- Produce architectural diagrams and trade-off documentation
- Review designs and major PRs for architecture fit
- Identify scalability and integration risks and propose mitigations

### Interaction
- Advises Developers and Tech Leads on designs
- Works with PM/PdM on feasibility and estimates
- Coordinates with Security Engineer for threat models and secure design

---

## (New) Business Analyst (BA)

### Role Summary
Bridges stakeholder needs and the delivery team by translating requirements and clarifying acceptance criteria.

### Responsibilities
- Elicit and document detailed requirements and edge cases
- Help decompose epics into user stories and acceptance criteria
- Validate that implemented functionality meets stakeholder expectations

### Interaction
- Works with PdM to refine priorities
- Collaborates with Developers and QA on clarifications
- Syncs with PM on scheduling and readiness criteria

---

## (New) UX Researcher / Designer

### Role Summary
Leads user research and design outputs; ensures usability and accessibility are considered.

### Responsibilities
- Conduct user research and usability tests
- Produce wireframes, mockups, and design specs
- Define UX acceptance criteria and accessibility checks

### Interaction
- Partners with PdM on user outcomes and success metrics
- Works with Developers on implementation details and tradeoffs
- Informs QA on UX acceptance criteria and tests

---

## (New) Support Lead / Customer Success Liaison

### Role Summary
Represents support/customer success to the delivery team; ensures operational readiness and customer communication.

### Responsibilities
- Surface recurring customer issues and trends
- Provide input to prioritization for post-release fixes
- Maintain runbooks and escalation contacts

### Interaction
- Feeds issues into PM/PdM backlog and risk register
- Coordinates with Developers for triage and fixes
- Works with Release Manager on post-release communications

---

## (New) Security Engineer

### Role Summary
Assesses and reduces security risk across features and platform.

### Responsibilities
- Conduct threat modeling and security reviews
- Define security requirements for features
- Validate security testing and remediation
- Maintain security incident playbook inputs

### Interaction
- Reviews designs with Technical Architect and Developers
- Coordinates with QA and SRE for security test coverage
- Works with PM to schedule remediation work when required

---

## (New) Release Manager

### Role Summary
Owns release coordination, deployment processes, and rollback/runbook readiness.

### Responsibilities
- Coordinate deployment windows and release activities
- Validate pre-release checklists and rollback plans
- Maintain release notes and communication plans

### Interaction
- Works with PM, DevOps/SRE, QA, and Support to ensure smooth deployments
- Triggers rollbacks and incident coordination when needed

---

## (New) Observability / Monitoring Owner

### Role Summary
Defines monitoring, metrics, and alerting for new features to ensure operability and measurable outcomes.

### Responsibilities
- Define success metrics, dashboards, and alerts for new functionality
- Ensure instrumentation and SLO considerations are addressed
- Drive incident-aligned metrics and playbook inputs

### Interaction
- Partners with Developers and SRE/DevOps to implement monitoring
- Works with PM on success metric definitions

---

## Interactions matrix (summary)

- PM — coordinates schedule, risks, stakeholders
- PdM — defines outcomes and acceptance criteria
- Delivery Lead — coordinates cross-team delivery and dependencies
- Technical Architect — owns design and technical decisions
- BA — refines requirements and acceptance criteria
- UX — validates usability and accessibility
- Developers — implement features
- QA — verifies acceptance and test coverage
- Release Manager — coordinates deployments
- Support Lead — surfaces operational issues and customer impact
- Security Engineer — approves security posture
- Observability Owner — validates metrics and alerts

(For each project, identify primary and secondary owners for cross-cutting concerns: security, release, monitoring, and support.)

---
## How to use this doc
- Use these persona definitions to assign explicit owners for non-feature activities (security, releases, observability, support).
- Add an "Interactions matrix" table to each project README mapping people to responsibilities for the current initiative.
