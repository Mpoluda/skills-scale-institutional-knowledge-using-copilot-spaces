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

## Release Manager

### Role Summary
The Release Manager owns release readiness and coordinates the transition of a validated build from development into production. This role brings together schedule, acceptance evidence, deployment controls, rollback preparation, and stakeholder communication.

### Responsibilities
- Schedule deployments and coordinate go/no-go decisions
- Confirm that acceptance criteria, CI checks, security scans, and required approvals are complete
- Prepare rollback or mitigation plans and support post-deployment verification
- Maintain release notes and communicate launch plans and outcomes
- Coordinate the release calendar and identify unresolved release dependencies

### Goals
- Deliver releases predictably with minimal operational risk
- Ensure every production change has clear ownership and fallback options
- Provide stakeholders and support teams with timely, accurate release information

### Typical Communication
- Release readiness reviews and go/no-go meetings
- Deployment schedules and release-status updates
- Incident and rollback coordination
- Release notes and stakeholder announcements

### Key Interactions and Handoffs
- Collaborates with **Project Managers** on timelines, milestones, dependencies, and decision tracking.
- Works with **Developers** to confirm release candidates, deployment steps, and rollback procedures.
- Obtains acceptance evidence from **QA/Testing** and resolves open quality risks before production approval.
- Coordinates with **Security Leads** on security exceptions, controls, and production readiness.
- Partners with **Customer/Support Leads** so support and communications teams are prepared for launch.

### Ownership and Escalation
The Release Manager owns release coordination and go/no-go recommendations, but does not replace individual owners for code, testing, or security approval. Unresolved business-impacting risks are escalated through the Project Manager to the Product Manager and Sponsor; security blockers follow the security incident or escalation runbook.

---

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master or Delivery Facilitator helps the delivery team follow agreed working practices, improve flow, facilitate ceremonies, and remove impediments. The role supports team effectiveness without taking ownership of product decisions or delivery commitments from the team.

### Responsibilities
- Facilitate sprint planning, daily coordination, reviews, and retrospectives
- Remove or escalate delivery impediments and blockers
- Protect team focus and reinforce agreed team agreements
- Improve transparency around capacity, flow, and work readiness
- Coach the team in continuous improvement and psychological safety

### Goals
- Improve predictability and reduce avoidable coordination delays
- Keep ceremonies purposeful, timeboxed, and outcome-oriented
- Build a sustainable, collaborative delivery rhythm

### Typical Communication
- Sprint ceremonies and daily standups
- Flow, blocker, and capacity discussions
- Facilitation notes and improvement actions

### Key Interactions and Handoffs
- Works with **Developers** on capacity, flow, impediments, and healthy working agreements.
- Coordinates with the **Project Manager** on cross-team dependencies, schedule risks, and escalations.
- Helps the **Product Manager** maintain backlog readiness and clear acceptance criteria without making prioritization decisions.
- Collaborates with **QA/Testing** to ensure quality work is visible and included in planning.

### Ownership and Escalation
The facilitator owns ceremony effectiveness and blocker visibility, not product priority or team delivery scope. Persistent or cross-team impediments are escalated to the Project Manager and appropriate functional leads.

---

## UX / Design Lead

### Role Summary
The UX/Design Lead owns the team's approach to user research, interaction design, usability, and design consistency. The role translates customer and product needs into implementable experiences.

### Responsibilities
- Plan and conduct or coordinate user research
- Create and maintain interaction designs and design guidance
- Validate usability and accessibility expectations
- Support prioritization by communicating user needs and trade-offs
- Review implemented experiences for design and usability fidelity

### Goals
- Deliver usable, accessible, and consistent product experiences
- Resolve user needs before costly implementation changes
- Establish measurable usability and design-quality outcomes

### Typical Communication
- Discovery and design reviews
- User research readouts
- Design handoffs and implementation walkthroughs
- Usability testing and acceptance reviews

### Key Interactions and Handoffs
- Works with **Product Managers** to understand outcomes and set experience priorities.
- Collaborates with **Developers** on feasibility, implementation details, assets, and design-system constraints.
- Works with **QA/Testing** to define usability, accessibility, and interaction acceptance criteria.
- Provides customer-impact insights to **Project Managers** and release stakeholders.

### Ownership and Escalation
The UX/Design Lead owns the design direction within agreed product goals and standards. Significant scope, value, or prioritization conflicts are escalated to the Product Manager; delivery feasibility or schedule conflicts are raised through the Project Manager.

---

## Security Lead

### Role Summary
The Security Lead establishes security requirements and risks, recommends controls, and coordinates security validation across the project lifecycle. The role helps teams prevent, detect, and respond to security risks.

### Responsibilities
- Define applicable security requirements and threat-modeling needs
- Review risks, mitigations, exceptions, and security findings
- Coordinate security testing, scanning, and incident follow-up
- Advise on secure implementation and operational controls
- Ensure unresolved security risks have documented owners and escalation

### Goals
- Reduce preventable security vulnerabilities and operational exposure
- Make security decisions and exceptions visible
- Improve secure implementation and incident readiness

### Typical Communication
- Threat-model and architecture reviews
- Security-risk reviews and exception discussions
- Security scan and incident-status updates

### Key Interactions and Handoffs
- Advises **Developers** on secure design and implementation findings.
- Provides risk assessments and action items to **Project Managers** for the risk register.
- Works with **QA/Testing** on security test coverage and verification.
- Coordinates with the **Release Manager** on controls, approvals, and production readiness.
- Collaborates with Product and release stakeholders when security constraints affect scope or timing.

### Ownership and Escalation
The Security Lead owns security guidance and risk recommendations within its mandate. Critical vulnerabilities or active security incidents follow the security incident runbook and are escalated immediately to Security on-call and the Project Manager or Sponsor as required.

---

## Data Analyst / Insights Lead

### Role Summary
The Data Analyst or Insights Lead defines and validates the measures used to evaluate product outcomes. The role turns usage, adoption, quality, and customer evidence into clear recommendations.

### Responsibilities
- Define success metrics, baselines, segments, and measurement methods
- Assess whether instrumentation and data collection support required insights
- Analyze adoption, behavior, quality, and business outcomes
- Communicate findings, limitations, and recommended next steps
- Participate in experiments and outcome reviews

### Goals
- Ensure decisions are supported by reliable evidence
- Improve observability of customer and business outcomes
- Help teams distinguish correlation, assumptions, and validated impact

### Typical Communication
- Metric-definition and instrumentation reviews
- Experiment and adoption analyses
- Dashboard updates and stakeholder readouts
- Retrospective outcome reviews

### Key Interactions and Handoffs
- Works with **Product Managers** to define success metrics and interpret outcomes.
- Coordinates with **Developers** on event definitions, instrumentation, data quality, and observability.
- Shares findings with **Project Managers**, leadership, and stakeholders for decisions and reporting.
- Works with **QA/Testing** when data-quality issues require validation or corrective testing.

### Ownership and Escalation
The Insights Lead owns measurement definitions and analysis quality, while the Product Manager owns outcome decisions. Conflicting or unreliable data is documented and escalated to the relevant technical, product, or leadership owner rather than silently treated as fact.

---

## Customer / Support Lead

### Role Summary
The Customer/Support Lead represents customer impact and frontline operational knowledge. The role ensures feedback is incorporated into planning and that support teams are prepared for launches and incidents.

### Responsibilities
- Capture and synthesize customer feedback and recurring support themes
- Assess customer impact and support readiness for proposed changes
- Prepare support documentation, runbooks, and escalation contacts
- Communicate known issues and launch guidance to customers and support teams
- Participate in incident, release, and retrospective follow-up

### Goals
- Improve customer experience and reduce avoidable support friction
- Ensure support teams can answer questions and resolve issues confidently
- Bring recurring customer needs into product and delivery decisions

### Typical Communication
- Customer feedback and support-readiness reviews
- Release-readiness and launch briefings
- Incident updates and known-issue communications
- Product prioritization discussions

### Key Interactions and Handoffs
- Shares customer evidence with **Product Managers** to inform prioritization and success criteria.
- Coordinates launch communications and operational readiness with **Project Managers** and the **Release Manager**.
- Works with **Developers** and **QA/Testing** on reproduction steps, known issues, and support-impact validation.
- Provides customer context to **UX/Design Leads** and **Data Analysts**.

### Ownership and Escalation
The Support Lead owns support readiness and customer-impact communication within agreed processes. High-severity incidents, widespread customer impact, or unresolved support blockers are escalated through the incident runbook and Project Manager.

---

## Business Analyst / Requirements Lead

### Role Summary
The Business Analyst or Requirements Lead identifies, clarifies, and structures business processes and stakeholder requirements. The role converts ambiguity into testable scope and traceable decisions.

### Responsibilities
- Clarify business processes, constraints, dependencies, and stakeholder needs
- Translate requirements into scenarios, acceptance criteria, and process rules
- Maintain requirement or decision traceability when needed
- Facilitate requirement reviews and resolve ambiguities
- Identify impacts across affected teams, processes, systems, and controls

### Goals
- Reduce rework caused by unclear or conflicting requirements
- Make scope and acceptance expectations reviewable and testable
- Improve alignment across stakeholders and delivery teams

### Typical Communication
- Requirements workshops and stakeholder interviews
- Scope and process reviews
- Acceptance-criteria refinement
- Impact and traceability reviews

### Key Interactions and Handoffs
- Works with **Product Managers** to clarify scope, value, constraints, and measurable outcomes.
- Partners with **Developers** to assess feasibility and implementation impacts.
- Provides scenarios and process rules to **QA/Testing** for test planning and acceptance evidence.
- Coordinates decisions with stakeholders and raises unresolved scope or policy questions to the Project Manager and Product Manager.

### Ownership and Escalation
The Requirements Lead owns requirement clarity and traceability, not final product prioritization or technical feasibility decisions. Scope changes, conflicting stakeholder priorities, or unresolved dependencies are escalated to the Product Manager and Project Manager using the project decision and risk processes.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Roles may be combined in smaller projects, but decision ownership, required approvals, and escalation contacts should remain explicit.
