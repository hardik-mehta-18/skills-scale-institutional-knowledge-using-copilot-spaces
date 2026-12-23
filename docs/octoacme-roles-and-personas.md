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

## Technical Leads / Architects

### Role Summary
Technical Leads and Architects guide technical direction and ensure the solution is coherent, maintainable, and feasible. These responsibilities may be held by a Developer on smaller teams.

### Responsibilities
- Establish and communicate architecture and design decisions
- Identify technical constraints, integration points, and implementation risks
- Guide engineering trade-offs while supporting sustainable delivery
- Facilitate technical reviews and promote consistent engineering practices

### Interactions with Existing Roles
- Work with Product Managers to assess feasibility and explain technical trade-offs without owning product priority.
- Partner with Developers on designs, implementation choices, reviews, and technical growth; Developers remain responsible for their delivered code.
- Keep Project Managers informed about technical dependencies, estimates, and risks so plans and escalations are accurate.

## QA Leads / Test Managers

### Role Summary
QA Leads define how the team will verify that deliverables meet acceptance criteria and quality expectations. The role may be shared among Developers or a dedicated QA specialist, depending on team size.

### Responsibilities
- Define test strategy, coverage, and quality gates for the work
- Coordinate functional, integration, regression, and acceptance testing
- Identify quality risks early and report test results and unresolved defects
- Improve repeatable test practices and automation where appropriate

### Interactions with Existing Roles
- Work with Product Managers to make acceptance criteria testable and clarify expected behavior.
- Collaborate with Developers on testability, test automation, defect investigation, and verification of fixes; Developers retain responsibility for testing their changes.
- Coordinate with Project Managers on validation milestones, quality risks, and release readiness.

## UX Researchers / Designers

### Role Summary
UX Researchers and Designers help teams understand user needs and shape accessible, usable product experiences through research, interaction design, and validation.

### Responsibilities
- Plan and conduct user research and synthesize findings
- Create and validate user flows, prototypes, and interaction designs
- Identify usability and accessibility considerations
- Share evidence and design decisions with the delivery team

### Interactions with Existing Roles
- Partner with Product Managers to connect user needs to product goals, priorities, and success measures.
- Work with Developers and Technical Leads to assess feasibility and preserve design intent during implementation.
- Coordinate research and design activities with Project Managers so dependencies and milestones are reflected in the plan.

## Release Managers / Release Coordinators

### Role Summary
Release Managers coordinate the activities needed to prepare, communicate, and verify a release. On smaller teams, these responsibilities may be assigned to a Project Manager or another team member.

### Responsibilities
- Maintain release readiness criteria, milestones, and checklists
- Coordinate deployment, verification, rollback, and mitigation planning
- Confirm owners for release tasks and track outstanding blockers
- Prepare release communications with relevant stakeholders

### Interactions with Existing Roles
- Coordinate with Developers and QA Leads on build status, test results, deployment steps, and post-deployment verification.
- Work with Product Managers to confirm release scope, customer impact, and release notes.
- Partner with Project Managers on release schedules, dependencies, readiness risks, and stakeholder communications.

## Security / Compliance Leads

### Role Summary
Security and Compliance Leads identify applicable security, privacy, and regulatory requirements and help teams address them throughout delivery. The role may be provided by a specialist or a designated contact in consultation with relevant experts.

### Responsibilities
- Identify relevant security and compliance requirements and review plans for gaps
- Advise on risk assessment, required controls, and appropriate security reviews
- Track findings and recommend mitigations or escalation when needed
- Confirm that required checks and approvals are completed before release

### Interactions with Existing Roles
- Advise Developers and Technical Leads on secure design, implementation, and remediation; implementation ownership remains with the delivery team.
- Coordinate with QA Leads on security and compliance validation requirements.
- Keep Project Managers informed of material risks, dependencies, and required gates, and work with Product Managers when requirements affect scope or customer commitments.

## Operations / Support Leads

### Role Summary
Operations and Support Leads prepare the people and systems responsible for running and supporting a delivered product or service.

### Responsibilities
- Define operational readiness needs, including monitoring, alerting, and runbooks
- Prepare support teams with documentation, known issues, and escalation paths
- Coordinate incident response readiness and post-release feedback
- Identify service reliability or supportability risks before launch

### Interactions with Existing Roles
- Work with Developers and Technical Leads on observability, runbooks, service ownership, and operational handoffs.
- Coordinate with Product Managers on customer impact, support needs, and feedback after release.
- Partner with Project Managers and Release Managers on launch readiness, support coverage, and escalation plans.

## Business Analysts

### Role Summary
Business Analysts clarify business needs and translate them into structured requirements that stakeholders and delivery teams can understand and validate.

### Responsibilities
- Elicit, document, and validate business requirements and process needs
- Identify assumptions, constraints, and dependencies in stakeholder requests
- Help define clear, traceable requirements and acceptance criteria
- Support reviews of delivered work against agreed business needs

### Interactions with Existing Roles
- Partner with Product Managers to clarify stakeholder needs and inform prioritization; Product Managers retain ownership of product direction and backlog priority.
- Work with Developers and QA Leads to explain requirements, resolve ambiguities, and support validation.
- Coordinate with Project Managers on scope, dependencies, decisions, and changes that affect delivery plans.

## Role Boundaries and Collaboration

Projects may combine or share these responsibilities based on team size and context; a separate title is not required for every role. At kickoff or planning, identify who is accountable for each needed responsibility, document handoffs, and involve specialists when required. Role owners should surface risks early and make decisions with the accountable existing role: Product Managers own product priorities and outcomes, Project Managers coordinate delivery, and Developers own implementation.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
