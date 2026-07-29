# OctoAcme Project Management Docs

This README centralizes OctoAcme project management processes and links to the canonical docs in this repository. It provides a short summary of how we run projects and how to contribute or propose updates.

## Overview
OctoAcme runs projects iteratively with a customer-first mindset and clear ownership. Work begins with a lightweight Project One‑pager to capture the problem, outcomes, stakeholders, and success metrics; projects move into planning only when objectives, stakeholder alignment, and team availability are confirmed. The lifecycle is intentionally simple: Initiation → Planning → Execution → Release → Retrospective, with core artifacts tracked in the repository so everyone has a single source of truth.

## Key workflows
Key workflows emphasize predictable, modular delivery. Planning breaks work into shippable backlog items with acceptance criteria and estimates; execution uses a project board with columns (Backlog, Ready, In Progress, In Review, QA, Done); and the pull request workflow expects small PRs, CI/lint gating, and explicit acceptance criteria in PR descriptions. Releases are categorized (patch, minor, major) and require pre‑release checks (passing CI and security scans, release notes, rollback plan) before production deployment. An incident playbook and rollback steps are available for failures.

## Roles and communication
Roles and communication are explicit. Product Managers define outcomes and success metrics, Project Managers coordinate delivery, Developers implement and test, QA validates acceptance, and stakeholders provide approvals. Cadence includes daily standups, weekly delivery syncs, PM+PdM alignment, demos at sprint/milestone end, and monthly stakeholder updates. Communication templates and defined escalation paths standardize updates and decision-making.

## Quality assurance
Quality assurance is integrated through unit and integration tests, smoke tests for critical flows, automated security scanning in CI, and manual QA where needed. Backlog items require a Definition of Done and acceptance criteria. Retrospectives produce a short list of action items (with owners and due dates) which are tracked and measured for impact.

## Process docs (canonical files in docs/)
- Project Management Overview — docs/octoacme-project-management-overview.md
- Project Initiation Guide — docs/octoacme-project-initiation.md
- Project Planning — docs/octoacme-project-planning.md
- Execution & Tracking — docs/octoacme-execution-and-tracking.md
- Risk Management & Communication — docs/octoacme-risks-and-communication.md
- Release & Deployment Guide — docs/octoacme-release-and-deployment.md
- Retrospective & Continuous Improvement — docs/octoacme-retrospective-and-continuous-improvement.md
- Roles & Personas — docs/octoacme-roles-and-personas.md

## How to contribute
- Use the "Add Content to Project Management Process Docs" issue template: .github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml
- Provide: summary, rationale, suggested content (if available), and acceptance criteria.
- A doc owner will triage and assign a reviewer; create a PR linking the issue and follow the PR checklist.

## Owner metadata
- Owner: PM Guild (or assign a specific steward)
- Last reviewed: 2026-07-29
- Status: Active
