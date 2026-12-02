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

## Change / Release Adoption Lead

### Role Summary
The Change / Release Adoption Lead coordinates organizational readiness and stakeholder adoption for a release. This role turns validated delivery plans into prepared people, processes, and communications.

### Responsibilities
- Plan stakeholder readiness, training, documentation, and adoption communications
- Identify affected teams and organize adoption activities
- Gather adoption feedback and surface readiness gaps
- Coordinate launch timing with operational constraints and release events
- Track adoption outcomes and unresolved customer-impact concerns

### Decision Scope and Accountability
The Adoption Lead decides readiness and communication plans within the approved release scope. They do not change product scope or technical release criteria. Final product and release decisions remain with the Product Manager and Release Manager or their delegated approvers.

### Key Interactions
- Works with the **Release Manager** on launch readiness, timing, and announcements.
- Works with the **Project Manager** on dependencies, plans, and stakeholder actions.
- Partners with the **Product Manager** on value messaging and adoption goals.
- Coordinates with **Customer / Support** on known issues, FAQs, training, and feedback.
- Works with **UX / Design** to ensure communication reflects the intended customer experience.

### Escalation
Escalate unresolved readiness blockers, significant adoption risk, or widespread customer impact through the Project Manager and Release Manager. Product or scope concerns go to the Product Manager.

---

## Technical Program Manager

### Role Summary
The Technical Program Manager coordinates complex, cross-team technical initiatives whose scope exceeds a single project plan. The role integrates milestones, technical dependencies, and portfolio-level risks.

### Responsibilities
- Maintain integrated plans and dependency maps across teams
- Coordinate technical sequencing and cross-program milestones
- Identify and escalate portfolio-level delivery risks
- Facilitate architecture and feasibility conversations where work spans teams
- Provide stakeholders with integrated status and decision requests

### Decision Scope and Accountability
The Technical Program Manager owns cross-program coordination and integrated delivery planning, not individual team backlog priority or technical architecture decisions. Scope decisions stay with Product Managers, and technical decisions remain with engineering and architecture owners.

### Key Interactions
- Works with **Project Managers** to align delivery plans, resources, risks, and schedules.
- Works with **Product Managers** on sequencing, trade-offs, scope boundaries, and stakeholder decisions.
- Partners with **Developers** and architects on feasibility and dependency resolution.
- Coordinates with **QA / Testing**, Security, and Support leads when cross-team readiness requirements must be integrated.
- Provides stakeholders with concise status, options, and escalation requests.

### Escalation
Escalate unresolved cross-team dependencies and integrated milestone risks to affected functional leaders and executive sponsors as appropriate. Route product scope decisions to the Product Manager and technical design decisions to engineering ownership.

---

## Data / Privacy Lead

### Role Summary
The Data / Privacy Lead establishes requirements for responsible data collection, use, retention, consent, and deletion. The role provides privacy guidance throughout planning, implementation, validation, and operations.

### Responsibilities
- Define data classification, privacy, consent, retention, and approved-use requirements
- Assess proposed data flows, analytics, integrations, and third-party use
- Review risks, controls, exceptions, and required approvals
- Coordinate privacy validation and evidence with delivery teams
- Document unresolved decisions and escalation owners

### Decision Scope and Accountability
The Data / Privacy Lead owns privacy guidance and requirement interpretation within the organization's policy and legal framework. It advises on acceptable approaches and does not replace legal counsel or individual system owners. The Product Manager decides product use within those constraints.

### Key Interactions
- Works with the **Product Manager** on use cases, metrics, consent expectations, and approved data purposes.
- Works with **Developers** on data flows, minimization, access controls, retention, and implementation evidence.
- Coordinates with the **Security Lead** on control alignment and risk assessments.
- Works with **QA / Testing** on privacy validation and test coverage.
- Works with the **Project Manager** to track privacy risks, approvals, and unresolved dependencies.

### Escalation
Escalate active or potential privacy violations, unresolved regulatory requirements, or unacceptable residual risk through Security and Privacy leadership, the Project Manager, and legal or compliance owners as required.

---

## Accessibility Lead

### Role Summary
The Accessibility Lead establishes accessibility expectations and leads conformance planning and validation. The role helps the team deliver inclusive experiences throughout discovery, design, implementation, and acceptance.

### Responsibilities
- Define applicable accessibility standards and acceptance criteria
- Review designs and prototypes for inclusive interaction patterns
- Coordinate accessibility testing, assistive-technology checks, and remediation
- Maintain a prioritized accessibility issue and remediation view
- Advise on trade-offs that affect conformance or customer access

### Decision Scope and Accountability
The Accessibility Lead owns accessibility standards, validation practices, and remediation recommendations within the approved project standards. Product scope trade-offs remain with the Product Manager; implementation choices remain with Developers and UX/Design within agreed standards.

### Key Interactions
- Works with **UX / Design** on inclusive patterns, accessible content, and design review.
- Works with **Developers** on semantic implementation, keyboard behavior, focus management, and remediation.
- Works with **QA / Testing** to define conformance checks and assistive-technology test coverage.
- Works with the **Product Manager** on scope, release risk, and prioritization of accessibility work.
- Provides risk and remediation findings to Project Managers for tracking and escalation.

### Escalation
Escalate unresolved accessibility barriers that block customer access or release acceptance through the Product Manager and Project Manager. Critical or compliance-impacting gaps should also be reviewed with appropriate accessibility, legal, or executive stakeholders.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Roles may be combined in smaller projects, but decision ownership, required approvals, and escalation contacts should remain explicit.
