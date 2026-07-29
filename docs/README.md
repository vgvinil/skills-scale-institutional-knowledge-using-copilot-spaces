# OctoAcme Project Management Docs

This README centralizes OctoAcme's project management processes and links to the canonical docs in this repository. OctoAcme follows a lightweight, stage-gated lifecycle that moves from Initiation → Planning → Execution → Release → Retrospective. Initiation asks teams to capture a Project One‑pager (problem, goal, success metrics, stakeholders) and hold a decision gate to move into planning. Planning breaks approved initiatives into a prioritized backlog with acceptance criteria, estimates, and a Definition of Done so the team can break work into shippable increments.

Execution emphasizes clear workflows and small, reviewable changes. Teams use a project board with columns (Backlog → Ready → In Progress → In Review → QA → Done) and follow a disciplined Pull Request workflow: small PRs, linked issues and acceptance criteria, CI checks (tests, linting, security scans) before review, and at least one approval required before merge. Backlog items follow a consistent template (title, description, acceptance criteria, estimate, owner), and planning artifacts and checklists ensure the team can reliably deliver and release work.

Roles and responsibilities are explicitly documented: Product Managers (PdM) define outcomes and success metrics; Project Managers (PM) coordinate schedule, risks, and communication; Developers implement and test features; QA/Testing validates acceptance criteria. This clear separation of ownership supports predictable handoffs and escalation paths (Team → PM → Product Lead → Sponsor) and keeps stakeholders aligned through a defined communication cadence: daily standups, weekly delivery syncs, sprint demos, and regular stakeholder updates.

Quality assurance and release controls are built into the process: unit and integration tests, end‑to‑end smoke tests for critical flows, CI security scanning, and manual QA when required. Releases require passing CI, drafted release notes, a rollback/mitigation plan, and post‑deploy verifications. Incidents follow a blameless incident playbook with on‑call notifications and retrospective action items that feed back into the backlog for continuous improvement.

## Process docs (canonical files in docs/)
- Project Management Overview — [docs/octoacme-project-management-overview.md](./octoacme-project-management-overview.md)
- Project Initiation Guide — [docs/octoacme-project-initiation.md](./octoacme-project-initiation.md)
- Project Planning — [docs/octoacme-project-planning.md](./octoacme-project-planning.md)
- Execution & Tracking — [docs/octoacme-execution-and-tracking.md](./octoacme-execution-and-tracking.md)
- Risk Management & Communication — [docs/octoacme-risks-and-communication.md](./octoacme-risks-and-communication.md)
- Release & Deployment Guide — [docs/octoacme-release-and-deployment.md](./octoacme-release-and-deployment.md)
- Retrospective & Continuous Improvement — [docs/octoacme-retrospective-and-continuous-improvement.md](./octoacme-retrospective-and-continuous-improvement.md)
- Roles & Personas — [docs/octoacme-roles-and-personas.md](./octoacme-roles-and-personas.md)

## How to contribute
To propose additions or updates, use the "Add Content to Project Management Process Docs" issue template: [.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml). Provide a summary, rationale, suggested content (optional), and acceptance criteria. You can reference or follow issue #2 for the README proposal: https://github.com/vgvinil/skills-scale-institutional-knowledge-using-copilot-spaces/issues/2. A doc owner will triage contributions, assign reviewers, and request a PR linking the issue.

Owner: PM Guild (or assign a steward)
Last reviewed: 2026-07-29
Status: Active
