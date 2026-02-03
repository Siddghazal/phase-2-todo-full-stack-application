<!--
Sync Impact Report:
Version change: N/A → 1.1.0
Modified principles: None (new principles added)
Added sections: Technology Matrix (Phase I, II, III), Phase Rules
Removed sections: None
Templates requiring updates: ✅ Updated / ⚠ Pending
- .specify/templates/plan-template.md: Updated Constitution Check section
- .specify/templates/spec-template.md: Updated to reflect phase-aware requirements
- .specify/templates/tasks-template.md: Updated to reflect phase-aware task organization
Follow-up TODOs: None
-->

# TodoApp Constitution

## Core Principles

### I. Phase-Based Development
Development follows a structured progression through distinct phases with specific technology constraints. Projects MUST adhere to the technology limitations and requirements of their current phase. Each phase builds upon the previous one, maintaining backward compatibility while introducing new capabilities.

### II. Technology Stack Adherence
All implementations MUST comply with the approved technology matrix for the current development phase. Unauthorized technologies MAY NOT be introduced until the appropriate phase is reached. This ensures consistent architecture and reduces technical risk.

### III. Test-First (NON-NEGOTIABLE)
Test-driven development is mandatory: Tests written → User approved → Tests fail → Then implement; Red-Green-Refactor cycle strictly enforced. Quality gates MUST be passed before code is merged.

### IV. Phase Isolation
Each development phase has clearly defined boundaries and requirements. Features developed in later phases MUST NOT leak into earlier phases. This ensures clean architectural progression and maintainable codebase.

### V. Minimal Viable Architecture
Start with the simplest architecture that meets current phase requirements. Additional complexity MUST be justified and aligned with the current phase's approved technology stack.

## Technology Matrix

### Phase I: In-Memory Console Application
- **Scope**: In-memory console application only
- **Backend**: Python console application (in-memory storage)
- **Database**: None (in-memory only)
- **Frontend**: Console/terminal interface only
- **Authentication**: None required
- **Architecture**: Single-process console application

### Phase II: Full-Stack Web Application
- **Backend**: Python REST API
- **Database**: Neon Serverless PostgreSQL
- **ORM/Data layer**: SQLModel or equivalent
- **Frontend**: Next.js (React, TypeScript)
- **Authentication**: Better Auth (signup/signin)
- **Architecture**: Full-stack web application
- **Rules**: Authentication is allowed starting Phase II; Web frontend is allowed starting Phase II; Neon PostgreSQL is allowed starting Phase II

### Phase III and Later: Advanced Cloud Infrastructure
- **Focus**: Advanced cloud infrastructure, agents, AI, orchestration
- **Technology**: Advanced cloud services, AI frameworks, agent systems
- **Rules**: No AI or agent frameworks until Phase III or later

## Development Constraints

### Technology Restrictions
- Technologies MUST align with the current development phase
- Unauthorized technologies MAY NOT be introduced until appropriate phase
- Frameworks and libraries MUST be approved for current phase
- Third-party services MUST comply with phase requirements

### Architecture Standards
- Systems MUST be designed to accommodate phase transitions
- Code MUST be structured to allow for evolution from Phase I to Phase II
- Data models MUST be compatible with eventual migration to PostgreSQL
- Authentication MUST be planned for later introduction

## Development Workflow

### Phase Compliance Verification
- All PRs/reviews MUST verify compliance with current phase requirements
- Technology stack adherence MUST be validated during code reviews
- Architecture decisions MUST align with approved phase technology matrix
- Migration paths to subsequent phases MUST be considered

### Quality Assurance
- Code quality standards apply across all phases
- Testing requirements remain consistent regardless of phase
- Documentation MUST reflect current phase architecture
- Performance considerations MUST account for phase-appropriate scale

## Governance

Constitution supersedes all other practices; Amendments require documentation, approval, and migration plan. All development activities MUST comply with the current phase requirements. Complexity MUST be justified according to the current phase's approved technology stack. Use project guidance documents for runtime development decisions.

**Version**: 1.1.0 | **Ratified**: 2025-01-18 | **Last Amended**: 2026-01-18
