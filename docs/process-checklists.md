# Process Checklists: Practical templates to reduce handoff friction

This document collects lightweight checklists to standardize readiness and reduce gaps across releases and cross-cutting concerns. Add these to project READMEs or use as PR/merge checklists.

## 1. Release Readiness Checklist
- [ ] Acceptance criteria for all backlog items are implemented and tested
- [ ] All PRs merged and passing CI
- [ ] Release notes drafted and reviewed
- [ ] Runbook and rollback plan available
- [ ] Release window scheduled and stakeholders informed
- [ ] Monitoring dashboards and alerts created
- [ ] Support and on-call contacts notified

## 2. Security Review Checklist
- [ ] Threat model created or updated for the change
- [ ] Security review completed by Security Engineer or designated reviewer
- [ ] Static analysis and security scans passing (or documented exceptions)
- [ ] Secrets and config validated (no secrets in repo)
- [ ] Remediation plan for any findings has owner and timeline

## 3. Observability & Monitoring Checklist
- [ ] Metrics for success defined and documented
- [ ] Instrumentation added (metrics/traces/logging)
- [ ] Dashboards created and shared with stakeholders
- [ ] Alerts tuned for noise and actionable thresholds
- [ ] Runbooks linking alerts to triage steps added

## 4. Handoff / Cross-Team Dependency Checklist
- [ ] Dependency register entry added (owner, impact, mitigation)
- [ ] Integration contracts or API specs shared
- [ ] Joint test plan / integration test owners identified
- [ ] Pre-release signoffs from dependent teams collected

## 5. Post-release Validation Checklist
- [ ] Smoke tests executed in prod
- [ ] Key metrics reviewed vs. expected values
- [ ] Any incidents logged and triaged
- [ ] Customer impact communicated if applicable

## How to adopt
- Add relevant checklists to PR template or project README.
- For larger releases, create a release checklist issue and assign owners.
- Use the checklists as acceptance criteria for the Release Manager and PM before final sign-off.
