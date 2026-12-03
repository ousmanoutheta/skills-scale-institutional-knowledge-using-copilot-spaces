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

## Release Manager / Release Coordinator

### Role Summary
Release Managers coordinate release readiness and production deployments. They own the end-to-end release plan and ensure operational and rollback considerations are complete.

### Responsibilities
- Define deployment windows and release sequencing
- Coordinate pre-release checks, approvals, and communications
- Verify that CI, security scans, smoke tests, and release notes are complete
- Maintain rollback and mitigation plans
- Coordinate incident escalation and post-deployment verification

### Goals
- Deliver reliable releases with limited customer impact
- Minimize deployment failures and recovery time
- Improve release predictability and observability

### Typical Communication
- Release readiness reviews and go/no-go decisions
- Deployment plans, runbooks, and release notes
- Coordination with support, operations, and incident responders

### Interactions with Existing Roles
- Works with Product Managers to confirm scope and communication needs.
- Partners with Project Managers on schedules, dependencies, and stakeholder updates.
- Coordinates with Developers on deployment steps and rollback readiness.
- Confirms acceptance and release quality with QA/Testing.

---

## Scrum Master / Delivery Facilitator

### Role Summary
Scrum Masters or Delivery Facilitators improve team flow by facilitating agreed ceremonies, removing impediments, and helping the team follow its delivery practices.

### Responsibilities
- Facilitate standups, planning, reviews, and retrospectives
- Identify and remove team-level impediments
- Promote healthy work-in-progress limits and predictable delivery
- Coach the team on collaboration, feedback, and continuous improvement
- Escalate organizational dependencies that the team cannot resolve

### Goals
- Improve team flow and delivery consistency
- Reduce avoidable interruptions and recurring blockers
- Strengthen team ownership and psychological safety

### Typical Communication
- Daily and sprint ceremonies
- Impediment and action-item tracking
- Team health and delivery-flow updates

### Interactions with Existing Roles
- Partners with Project Managers on delivery risks and cross-team dependencies, while the Scrum Master focuses on team flow and the Project Manager owns broader coordination and reporting.
- Supports Developers in resolving process and collaboration blockers.
- Helps Product Managers keep backlog discussions focused and decisions timely.
- Brings unresolved impediments to stakeholders or sponsors when escalation is required.

---

## Business Analyst / Requirements Analyst

### Role Summary
Business Analysts translate business and stakeholder needs into clear, testable requirements that delivery teams can implement and validate.

### Responsibilities
- Elicit and refine business needs and constraints
- Develop user stories, process flows, and requirements
- Define or improve acceptance criteria and traceability
- Clarify requirements during planning and execution
- Validate whether delivered solutions meet stated needs

### Goals
- Reduce ambiguity and rework
- Improve requirements traceability
- Align delivered behavior with measurable business outcomes

### Typical Communication
- Requirements workshops and backlog refinement
- Process models, user stories, and requirement notes
- Acceptance criteria reviews

### Interactions with Existing Roles
- Works with Product Managers to turn outcomes and priorities into actionable requirements.
- Consults stakeholders to gather needs and confirm decisions.
- Clarifies requirements for Developers and participates in design discussions.
- Partners with QA/Testing to ensure acceptance criteria are testable and verified.
- Coordinates requirement changes with the Project Manager so scope and schedule impacts are tracked.

---

## UX/UI Designer

### Role Summary
UX/UI Designers design usable, accessible, and consistent experiences based on customer needs and product direction.

### Responsibilities
- Research or synthesize user needs and usability constraints
- Create user flows, wireframes, prototypes, and UI specifications
- Define interaction patterns and accessibility considerations
- Review implementations for design fidelity and usability
- Incorporate feedback from testing and customer usage

### Goals
- Improve usability and accessibility
- Deliver consistent experiences across product areas
- Reduce usability-driven rework

### Typical Communication
- Design reviews and usability sessions
- Wireframes, prototypes, and design specifications
- Acceptance checks with delivery teams

### Interactions with Existing Roles
- Partners with Product Managers to define user problems and validate proposed solutions.
- Collaborates with Developers on feasibility and implementation details.
- Works with QA/Testing on usability, accessibility, and visual acceptance criteria.
- Shares design risks and decisions with Project Managers during planning and execution.

---

## Data / Analytics Specialist

### Role Summary
Data and Analytics Specialists define, instrument, and interpret measures that show whether a project achieves its intended outcomes.

### Responsibilities
- Translate success metrics into analytical requirements
- Define events, dimensions, dashboards, and reporting needs
- Validate instrumentation and data quality
- Analyze feature, operational, and customer outcomes
- Recommend data-informed improvements

### Goals
- Provide reliable measures of project outcomes
- Improve decision quality with timely evidence
- Close the loop between delivery and customer impact

### Typical Communication
- Measurement plans and dashboards
- Experiment, validation, and results reports
- Metric reviews with product and delivery leaders

### Interactions with Existing Roles
- Collaborates with Product Managers to define success metrics and interpret outcomes.
- Provides milestone and progress evidence to Project Managers.
- Defines instrumentation requirements with Developers and validates implementation with QA/Testing.
- Shares findings with stakeholders and connects evidence to roadmap decisions.

---

## Security Lead / Application Security Champion

### Role Summary
Security Leads or Application Security Champions identify security requirements, assess risks, and guide secure implementation and release practices.

### Responsibilities
- Review designs and implementations for security risks
- Define or clarify security acceptance criteria
- Promote secure coding and threat-modeling practices
- Coordinate vulnerability and dependency reviews
- Support incident triage and remediation planning

### Goals
- Reduce exposure to preventable security risks
- Improve secure delivery practices
- Accelerate identification and resolution of vulnerabilities

### Typical Communication
- Threat models and security risk reviews
- Security findings and remediation plans
- Release and incident readiness discussions

### Interactions with Existing Roles
- Advises Developers on secure design and remediation options.
- Helps Product Managers understand security trade-offs and prioritize mitigations.
- Works with QA/Testing to include security checks and validate fixes.
- Partners with Release Managers to verify security gates before deployment.
- Escalates critical issues to Project Managers and the appropriate security or sponsor leadership.

---

## Support / Operations Representative

### Role Summary
Support and Operations Representatives represent operational readiness and customer support needs throughout delivery and release.

### Responsibilities
- Identify operational readiness, supportability, and customer-impact concerns
- Review support documentation and escalation procedures
- Prepare support teams and runbooks for new features
- Surface production issues and recurring customer themes
- Participate in incident follow-up and continuous improvement

### Goals
- Improve operational readiness and customer support
- Reduce incident response time and repeat issues
- Create effective feedback loops from production to delivery teams

### Typical Communication
- Readiness reviews and support briefings
- Runbooks, FAQs, escalation paths, and known issues
- Incident summaries and follow-up actions

### Interactions with Existing Roles
- Works with Product Managers to communicate customer impact and support priorities.
- Helps Project Managers and Release Managers assess readiness and operational dependencies.
- Collaborates with Developers on troubleshooting and service runbooks.
- Partners with QA/Testing to validate support scenarios and known-issue workflows.
- Raises production themes to stakeholders and participates in retrospectives.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
