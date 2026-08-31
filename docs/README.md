# OctoAcme Project Management Documentation

## Overview

OctoAcme operates a structured, lifecycle-based project management approach that emphasizes customer value, iterative delivery, and clear ownership across cross-functional teams. Our methodology spans five distinct phases: **Initiation** (validating business need and stakeholder alignment), **Planning** (breaking work into shippable increments with acceptance criteria), **Execution** (daily standups and sprint-based delivery), **Release** (standardized deployment with risk mitigation), and **Close & Retrospective** (capturing learnings and continuous improvement). Each project is governed by lightweight but essential artifacts—a Project One-pager with success metrics, a prioritized backlog with Definition of Done, a Risk Register, and release notes—all stored in the project repository to ensure transparency and accessibility across the team.

## Core Principles

- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Each project has named owners and clearly defined roles
- **Data-informed**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning
- **Transparency**: Share process documentation and decision rationale across the organization

## Key Workflows & Practices

**Delivery & Collaboration**: OctoAcme enforces quality through standardized workflows—small pull requests (≤400 lines), inclusion of issue links and acceptance criteria, automated CI testing and linting, and mandatory peer review before merge. Daily standups and weekly syncs maintain alignment, while a three-level blocker escalation path (team → PM → Product Lead/Sponsor) ensures issues are resolved quickly.

**Roles & Accountability**: The core delivery roles are clearly delineated to avoid ambiguity. **Project Managers** coordinate schedules, manage risks, and facilitate communication; **Product Managers** define customer outcomes, prioritize the backlog, and measure success; **Developers** implement features with quality standards and tests; and **QA/Testing** validates acceptance criteria. Weekly syncs between PM and PdM, twice-weekly standups, and monthly stakeholder updates create a predictable communication rhythm.

**Quality & Risk Management**: Continuous delivery is balanced with risk management via pre-release requirements (passing CI, security scans, smoke tests, and rollback plans), post-deployment verification, and structured retrospectives after every sprint or release. Teams capture learnings, prioritize 2–3 actionable improvements with clear owners, and track them in the project backlog to embed continuous improvement into every cycle.

## Documentation by Lifecycle Phase

### 1. Project Initiation
📄 [Project Initiation Guide](./octoacme-project-initiation.md)
- Validate business need and measurable outcomes
- Identify stakeholders and champions
- Create Project One-pager
- Decision gate for moving to planning

### 2. Project Planning
📄 [Project Planning](./octoacme-project-planning.md)
- Break work into shippable increments
- Create prioritized backlog with acceptance criteria
- Define Definition of Done
- Identify dependencies and risks
- Create release plan and milestone map

### 3. Execution & Tracking
📄 [Execution & Tracking](./octoacme-execution-and-tracking.md)
- Day-to-day team rhythm and standups
- PR and quality standards
- Progress tracking and metrics
- Blocker escalation procedures

### 4. Release & Deployment
📄 [Release & Deployment Guide](./octoacme-release-and-deployment.md)
- Pre-release requirements and checklists
- Deployment procedures and verification
- Rollback and incident playbooks
- Release notes templates

### 5. Retrospective & Improvement
📄 [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)
- Capture learnings after sprints and milestones
- Convert insights into action items
- Track improvement impact
- Foster continuous improvement culture

## Cross-Cutting Concerns

### Risk Management & Communication
📄 [Risk Management & Communication](./octoacme-risks-and-communication.md)
- Maintain risk register across all phases
- Stakeholder communication templates
- Escalation paths and incident communication
- Weekly status update format

### Roles & Personas
📄 [OctoAcme Personas](./octoacme-roles-and-personas.md)
- Developer responsibilities, goals, and communication style
- Product Manager responsibilities, goals, and communication style
- Project Manager responsibilities, goals, and communication style

### Project Management Overview
📄 [Project Management Overview](./octoacme-project-management-overview.md)
- High-level framework and principles
- Core roles and key artifacts
- Full project lifecycle
- Communication cadence

## Quick Start for New Team Members

1. **Start here**: Read [Project Management Overview](./octoacme-project-management-overview.md) for context on our overall framework
2. **Find your role**: Locate your responsibilities in [OctoAcme Personas](./octoacme-roles-and-personas.md)
3. **Follow the phases**: Navigate to the appropriate lifecycle phase docs as you engage in projects
4. **Communicate effectively**: Reference [Risk Management & Communication](./octoacme-risks-and-communication.md) for escalation paths and status templates

## How to Use These Docs

- **Keep your project charter updated** in your project repo
- **Add process-specific docs** to `.copilot/` if you want Copilot Spaces to reference them as context
- **Update docs when you identify process improvements** to reflect learnings and best practices
- **Use the issue template** to propose additions or changes: [Add Content to Project Management Process Docs](./.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml)

## Contributing to Process Documentation

We believe that process documentation should evolve with team experience. If you identify:
- Gaps in existing guidance
- Opportunities to clarify steps or checklists
- New best practices from recent projects
- Alignment issues with how teams actually work

Please open an issue using the [Process Doc Update template](./.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) to propose changes. Your feedback helps us scale institutional knowledge across OctoAcme.

---

**Last Updated**: August 31, 2026

For questions or feedback, please reach out to your Project Manager or Product Lead.
