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

## Technical Leads

### Role Summary
Technical Leads own technical direction and help the team make sound architecture and implementation decisions. They surface technical risks and ensure the solution remains reliable and maintainable.

### Responsibilities
- Recommend architecture, technical approaches, and implementation tradeoffs
- Identify and mitigate technical risks and cross-team dependencies
- Review critical designs and guide developers through complex changes
- Coordinate technical delivery with Product and Project Managers
- Help establish engineering standards and contribute to the Definition of Done

### Goals
- Deliver scalable, maintainable solutions, measured by architecture review findings and production defects
- Reduce avoidable technical debt and delivery surprises, measured by dependency and incident trends
- Improve design and implementation consistency, measured by repeated design-review and standards exceptions

### Typical Communication
- Technical design reviews and architecture discussions
- Planning estimates and dependency reviews
- Code and pull request reviews
- Engineering-risk updates in delivery syncs

### Interactions with Existing Roles
- With **Developers**: provides direction, reviews difficult designs, and resolves technical blockers.
- With **Product Managers**: explains technical constraints and tradeoffs without changing outcome ownership.
- With **Project Managers**: identifies technical dependencies, estimates, and risks for the delivery plan.
- With **QA, Security, and UX Leads**: incorporates quality, security, and usability requirements into the technical approach.

### Decision Rights and Escalation
- Makes technical approach recommendations and owns technical standards within approved scope.
- Escalates conflicting requirements, cross-team architecture decisions, or unacceptable delivery risk to the Product and Project Managers and relevant stakeholders.

---

## Quality Assurance Leads

### Role Summary
Quality Assurance (QA) Leads define the test strategy and establish evidence that deliverables meet acceptance and quality criteria. They help the team detect defects early and make release-quality risks visible.

### Responsibilities
- Define test scope, methods, environments, and entry/exit criteria
- Review acceptance criteria and plans for testability
- Coordinate unit, integration, end-to-end, and manual testing
- Triage defects and recommend release risk mitigation
- Confirm that quality evidence is complete before release

### Goals
- Prevent defects from reaching customers, measured by escaped-defect and reopen trends
- Provide consistent, evidence-based acceptance decisions, measured by acceptance-review completeness
- Reduce rework and release uncertainty, measured by defect leakage and late quality findings

### Typical Communication
- Test planning and defect triage
- Acceptance reviews and release readiness checks
- Quality risks in daily standups and weekly delivery syncs

### Interactions with Existing Roles
- With **Developers**: defines test expectations, reproduces defects, and validates fixes.
- With **Product Managers**: clarifies acceptance criteria and reports gaps in customer-visible behavior.
- With **Project Managers**: communicates quality risks and schedules needed validation.
- With **Release Managers and Security Leads**: contributes smoke-test, release-readiness, and security-validation evidence.

### Decision Rights and Escalation
- Owns the test strategy and the quality evidence required for acceptance within the agreed scope.
- Escalates unresolved acceptance gaps, critical defects, or insufficient validation to the Product Manager for outcome decisions and the Project Manager for schedule and delivery decisions.

---

## UX and Design Leads

### Role Summary
UX and Design Leads own the user experience approach and ensure solutions are understandable, accessible, and consistent. They represent customer needs throughout planning, implementation, and validation.

### Responsibilities
- Research and synthesize user needs and usability risks
- Create and maintain user flows, prototypes, and design specifications
- Define accessibility and interaction requirements
- Validate implementation against approved designs
- Collaborate on usability testing and feedback

### Goals
- Improve usability and accessibility, measured by usability findings and accessibility coverage
- Deliver consistent customer experiences, measured by design-system adoption and support feedback
- Reduce late design changes and implementation ambiguity, measured by design-change frequency after implementation begins

### Typical Communication
- Discovery sessions and design reviews
- Acceptance-criteria and usability-testing discussions
- Handoffs and implementation reviews with developers

### Interactions with Existing Roles
- With **Product Managers**: turns user needs and outcome goals into prioritized design requirements.
- With **Developers**: supplies specifications and resolves implementation questions.
- With **QA Leads**: defines usability and accessibility acceptance checks.
- With **Project Managers**: identifies design decisions and reviews that affect the schedule or dependencies.

### Decision Rights and Escalation
- Owns UX, interaction, visual, and accessibility recommendations within approved product direction.
- Escalates unresolved user-value or scope conflicts to the Product Manager and delivery or schedule conflicts to the Project Manager.

---

## Security Leads

### Role Summary
Security Leads provide security direction and help the team identify, prioritize, and remediate security risks. They ensure security requirements are considered throughout delivery rather than only before release.

### Responsibilities
- Define relevant security requirements and threat-model assumptions
- Review architecture and changes for security risks
- Guide secure implementation and remediation work
- Coordinate security testing, scanning, and incident escalation
- Advise on release and rollback decisions for security-impacting issues

### Goals
- Reduce exploitable vulnerabilities and security incidents, measured by high-severity findings and remediation time
- Improve secure-by-default implementation practices, measured by recurring security findings
- Make security risks and mitigations visible, measured by tracked findings and documented exceptions

### Typical Communication
- Threat modeling and security design reviews
- Vulnerability triage and remediation planning
- Security-risk updates in delivery and release readiness reviews

### Interactions with Existing Roles
- With **Developers and Technical Leads**: reviews designs and guides secure implementation and remediation.
- With **QA Leads**: aligns security test cases and validates findings.
- With **Project Managers**: escalates security risks, dependencies, and response timelines.
- With **Release Managers**: decides whether security remediation or mitigation is required before release.

### Decision Rights and Escalation
- Recommends security controls, exceptions, and remediation priorities; the team does not silently waive an identified critical risk.
- Escalates unresolved or unacceptable security risk through the Project Manager and Sponsor or Security incident process, and can stop or delay a release when policy requires.

---

## Data and Analytics Leads

### Role Summary
Data and Analytics Leads ensure that project success is measured through reliable instrumentation and clear analysis. They help teams translate outcomes into actionable metrics.

### Responsibilities
- Define instrumentation and measurement requirements
- Validate metric definitions, data quality, and reporting approaches
- Analyze delivery and customer outcomes
- Recommend experiments or follow-up measurements
- Explain findings and limitations to stakeholders

### Goals
- Establish reliable, reusable success measures, measured by metric quality and completeness
- Improve data-informed prioritization and decisions, measured by decisions supported by documented evidence
- Detect unexpected customer or system behavior quickly, measured by instrumentation coverage and alert response time

### Typical Communication
- Metrics planning and dashboard reviews
- Experiment design and results readouts
- Progress updates tied to success metrics

### Interactions with Existing Roles
- With **Product Managers**: defines success metrics and interprets results against outcomes.
- With **Developers**: specifies event tracking and validates implementation.
- With **QA Leads**: validates metric accuracy and test coverage.
- With **Project Managers**: reports progress indicators and identifies measurement risks.

### Decision Rights and Escalation
- Owns metric definitions, data-quality checks, and analysis methods within the agreed measurement plan.
- Escalates conflicting success measures to the Product Manager and unresolved data availability or implementation issues to the Project Manager and Technical Lead.

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and deployment activities. They help turn approved changes into a controlled, observable, and reversible release.

### Responsibilities
- Maintain release schedules and required approvals
- Confirm prerequisite checks, release notes, and rollback plans
- Coordinate deployment windows and release execution
- Facilitate post-deployment verification and stakeholder communication
- Capture release outcomes and follow-up actions

### Goals
- Reduce release risk and operational surprise, measured by failed deployments and production incidents
- Complete repeatable, auditable releases, measured by checklist completion and approval evidence
- Improve rollback and incident coordination, measured by rollback readiness and recovery time

### Typical Communication
- Release readiness reviews
- Deployment coordination and status updates
- Stakeholder and support announcements

### Interactions with Existing Roles
- With **Developers and Technical Leads**: verifies change readiness and deployment requirements.
- With **QA Leads**: confirms acceptance and smoke-test evidence.
- With **Security Leads**: verifies security risks and mitigations are addressed.
- With **Product and Project Managers**: aligns release scope, timing, communications, and stakeholder decisions.

### Decision Rights and Escalation
- Owns release coordination and confirms that documented readiness requirements are met.
- Escalates missing approvals, failed checks, or unresolved operational risks to the Product and Project Managers and authorized approvers; critical incidents follow the incident process.

---

## Role Assignment

A role does not require a separate person on every project. One team member may cover more than one role, and responsibilities may be shared by a small team. Projects should make the owner and handoffs for each responsibility explicit, especially for release, quality, security, UX, analytics, and technical direction.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

