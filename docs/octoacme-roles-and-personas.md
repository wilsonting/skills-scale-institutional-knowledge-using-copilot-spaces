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

## Scrum Master / Delivery Lead

### Role Summary
The Scrum Master or Delivery Lead protects the team's ability to deliver iteratively, facilitates delivery ceremonies, and helps remove impediments to flow.

### Responsibilities
- Facilitate planning, standups, reviews, retrospectives, and other agreed delivery ceremonies
- Identify and remove team-level blockers or escalate dependencies that require broader support
- Monitor cycle time, capacity, and delivery flow
- Reinforce agreed team practices and help improve working agreements

### Goals
- Improve predictability and flow across delivery iterations
- Reduce avoidable interruptions and unplanned work
- Create an environment where teams can inspect progress and improve continuously

### Interactions with Existing Roles
- Partners with the Project Manager on delivery risks, dependencies, and cross-team coordination
- Works with Developers on capacity, flow, blockers, and team practices
- Supports the Product Manager by ensuring backlog discussions are focused and ready for planning

---

## Business Analyst

### Role Summary
The Business Analyst translates business needs into clear, testable requirements and helps align stakeholder expectations with the proposed solution.

### Responsibilities
- Gather, clarify, and document business and process requirements
- Define detailed acceptance criteria and edge cases
- Trace requirements to planned work and validated outcomes
- Facilitate requirement reviews and resolve ambiguity

### Goals
- Improve requirement quality and traceability
- Reduce rework caused by unclear or conflicting needs
- Ensure delivery work reflects the intended business outcome

### Interactions with Existing Roles
- Works with the Product Manager to refine problem statements, scope, and success measures
- Collaborates with Developers on feasibility and with QA/Testing on testable acceptance criteria
- Brings Stakeholder decisions and constraints back to the delivery team
- Coordinates with the Project Manager on requirement-related dependencies and schedule risk

---

## DevOps / Platform Engineer

### Role Summary
The DevOps or Platform Engineer provides reliable delivery automation, environments, and platform capabilities for application teams.

### Responsibilities
- Maintain CI/CD pipelines, infrastructure, environments, and self-service tooling
- Improve deployment reliability, observability, and operational readiness
- Support incident response and recovery automation
- Identify platform dependencies and capacity risks

### Goals
- Make releases repeatable, reversible, and observable
- Reduce lead time and deployment failure risk
- Improve service reliability and developer access to delivery capabilities

### Interactions with Existing Roles
- Partners with Developers on build, test, deployment, and observability implementation
- Works with QA/Testing to integrate automated and environment-dependent checks
- Coordinates with the Project Manager on release readiness, schedules, and dependencies
- Collaborates with Security Leads on secure pipelines and platform controls

---

## Security Lead / Security Engineer

### Role Summary
The Security Lead or Security Engineer establishes and validates security requirements throughout planning, implementation, and operations.

### Responsibilities
- Identify application and operational threats and risks
- Define security requirements and review proposed mitigations
- Support vulnerability triage and secure incident response
- Advise on security controls, compliance, and assurance activities

### Goals
- Reduce security exposure and avoidable risk
- Embed security checks in delivery without blocking necessary delivery
- Improve preparation for and response to security incidents

### Interactions with Existing Roles
- Advises Developers on secure design and remediation
- Works with QA/Testing and DevOps/Platform Engineering on security testing and automated controls
- Raises security risks to the Project Manager and Product Manager for prioritization and resolution
- Coordinates with Stakeholders on relevant regulatory or organizational requirements

---

## UX / Design Lead

### Role Summary
The UX or Design Lead represents customer needs in interaction design and validates that delivered experiences are usable and consistent.

### Responsibilities
- Facilitate user discovery and translate findings into workflows and designs
- Define interaction patterns, prototypes, accessibility requirements, and design quality criteria
- Review implementations for design and usability accuracy
- Incorporate usability feedback into future iterations

### Goals
- Improve usability, accessibility, and consistency
- Reduce the gap between intended and implemented customer experiences
- Ground product decisions in customer evidence

### Interactions with Existing Roles
- Partners with the Product Manager on problem framing, prioritization, and solution validation
- Works with Developers and QA/Testing to define and verify implementation details
- Uses feedback from Support/Customer Success and Stakeholders to inform design improvements
- Coordinates with the Project Manager on design reviews and dependent milestones

---

## Data / Analytics Lead

### Role Summary
The Data or Analytics Lead defines how success is measured and ensures the team can collect and interpret trustworthy evidence.

### Responsibilities
- Define metrics, data requirements, instrumentation, and reporting plans
- Review data quality and validate analytics implementation
- Interpret results and communicate findings and limitations
- Recommend experiments or follow-up measurements

### Goals
- Make outcomes measurable and data-informed
- Improve the reliability of dashboards and experiment results
- Connect delivered features to customer and business impact

### Interactions with Existing Roles
- Collaborates with the Product Manager on success metrics and experiment design
- Works with Developers on event instrumentation and data availability
- Partners with QA/Testing to verify measurement and reporting behavior
- Provides evidence and findings to the Project Manager and Stakeholders for decisions and status

---

## Release Manager / Change Manager

### Role Summary
The Release Manager or Change Manager coordinates release scope, approvals, communications, rollout, and rollback readiness across delivery and operational stakeholders.

### Responsibilities
- Maintain the release plan and change calendar
- Coordinate required approvals and readiness evidence
- Prepare stakeholder and customer communications
- Maintain rollback or mitigation plans and confirm post-release ownership

### Goals
- Reduce release surprises and coordination failures
- Ensure changes meet operational and organizational readiness requirements
- Enable controlled deployment and clear accountability

### Interactions with Existing Roles
- Works with the Project Manager on milestones, dependencies, risks, and decision gates
- Partners with DevOps/Platform Engineering on rollout, verification, and rollback execution
- Coordinates with QA/Testing on acceptance evidence and smoke-test readiness
- Communicates with Support/Customer Success and Stakeholders about timing and impact

---

## Support / Customer Success Representative

### Role Summary
The Support or Customer Success Representative connects customer and operational feedback to product and delivery decisions.

### Responsibilities
- Collect and summarize customer issues, questions, and adoption patterns
- Identify high-impact defects and communicate operational workarounds
- Validate readiness for customer-facing releases
- Support post-release feedback and follow-up

### Goals
- Improve customer readiness and satisfaction
- Surface recurring issues early
- Help delivery decisions reflect real customer impact

### Interactions with Existing Roles
- Shares customer evidence and priorities with the Product Manager
- Works with QA/Testing and Developers on defect diagnosis and release validation
- Coordinates with UX/Design on usability issues and with Data/Analytics on adoption evidence
- Partners with the Release Manager on customer communications and the Project Manager on high-impact escalations

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

