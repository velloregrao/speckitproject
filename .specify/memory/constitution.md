<!--
SYNC IMPACT REPORT
==================
Version change: [TEMPLATE] → 1.0.0 (initial ratification), then 1.0.0 → 1.0.1 (tech stack filled)

Modified principles:
  - All placeholders replaced with concrete content (initial authoring)

Added sections:
  - Core Principles (I–V)
  - Technology Standards
  - Development Workflow
  - Governance

Removed sections:
  - None (initial version)

Templates reviewed:
  - .specify/templates/plan-template.md      ✅ aligned — Constitution Check section present
  - .specify/templates/spec-template.md      ✅ aligned — user stories, acceptance scenarios, FR structure compatible
  - .specify/templates/tasks-template.md     ✅ aligned — TDD gate enforced (tests MUST fail before implementation)
  - .specify/templates/constitution-template.md ✅ source template used

Follow-up TODOs:
  - None outstanding. Tech stack is fully specified.
-->

# Spec Kit Project Constitution

## Core Principles

### I. Test-First Development (NON-NEGOTIABLE)

Tests MUST be written and reviewed before any implementation begins.
The Red-Green-Refactor cycle is strictly enforced on every task:

- Write a failing test that describes the desired behavior.
- Get explicit approval that the test accurately captures the requirement.
- Implement only enough code to make the test pass.
- Refactor under green.

No implementation task may be marked complete unless corresponding tests
exist, were observed to fail before implementation, and pass after it.
Skipping TDD requires a documented exception approved in the plan.

### II. User-Centric Product Thinking

Every feature MUST trace back to a named user scenario with a stated priority.
Features without a user story in the spec MUST NOT be implemented.

- Acceptance scenarios use Given/When/Then and MUST be independently testable.
- Each user story MUST be deliverable as a standalone MVP increment.
- UI/UX decisions MUST favor clarity and task-completion speed over novelty.

### III. Simplicity First (YAGNI)

Build only what the current spec requires — no speculative abstractions.

- Three similar lines of code are preferable to a premature helper.
- Abstractions MUST be introduced only when a third concrete usage exists.
- Complexity added beyond what a task requires MUST be documented in the
  plan's Complexity Tracking table and justified before proceeding.

### IV. Security by Default

Security controls MUST be designed in, not bolted on.

- Authentication and authorization MUST be established in the Foundational
  phase before any user-facing feature work begins.
- User input crossing system boundaries MUST be validated server-side.
- Secrets MUST never appear in source code, logs, or committed artifacts.
- Every feature involving user data MUST identify its data-sensitivity
  classification in the spec before planning begins.

### V. Independent Deliverability

Each user story MUST be implementable, testable, and deployable in isolation.

- User stories MUST NOT share mutable state that prevents independent staging.
- The Foundational phase covers only the minimum shared infrastructure all
  stories truly require; scope creep into story-specific logic is prohibited.
- At every story checkpoint, the application MUST be demonstrable in a
  working state without pending stories being present.

## Technology Standards

- **Language / Runtime**: Python 3.12+ (backend), TypeScript (frontend)
- **Frontend Framework**: React (Vite) — `frontend/` directory
- **Backend Framework**: FastAPI — `backend/` directory
- **Database**: PostgreSQL via Supabase (managed, hosted)
- **Authentication**: Supabase Auth
- **Testing Tools**: pytest + httpx (backend), Vitest + React Testing Library (frontend unit),
  Playwright (end-to-end)
- **Deployment Target**: Vercel (frontend), Vercel Serverless Functions or Fly.io (backend API)

All plans MUST use the `backend/` + `frontend/` two-project layout defined in
the plan template's Option 2. Any deviation requires a documented justification
in the plan's Complexity Tracking table.

## Development Workflow

- **Spec before plan**: A feature MUST have an approved spec before a plan
  is created. A plan MUST exist before tasks are generated.
- **Story-driven phases**: Tasks MUST be organized by user story so each
  story can be implemented and validated independently (see tasks template).
- **Checkpoint validation**: After completing each user story phase, the
  implementation MUST be validated against its acceptance scenarios before
  the next story begins.
- **Constitution Check gate**: Every plan MUST include a Constitution Check
  section that verifies compliance with all five principles before Phase 0
  research starts and again after Phase 1 design.
- **No silent scope expansion**: Adding work beyond the spec requires an
  explicit spec amendment or a new feature branch — not informal additions
  during implementation.

## Governance

This constitution supersedes all informal conventions and undocumented practices.
Compliance is a prerequisite for merging any feature branch.

**Amendment procedure**:
1. Propose the change with rationale in writing (PR description or spec amendment).
2. Bump the version according to semantic versioning rules below.
3. Update all dependent templates and this file atomically in one commit.
4. Record the amendment in this file's Sync Impact Report comment.

**Versioning policy**:
- MAJOR: A principle is removed, renamed, or fundamentally redefined.
- MINOR: A new principle or section is added, or guidance materially expanded.
- PATCH: Wording clarifications, typo fixes, non-semantic refinements.

**Compliance review**: Every implementation plan's Constitution Check section
serves as the compliance gate. Violations require documented justification
in the plan's Complexity Tracking table before work proceeds.

**Version**: 1.0.1 | **Ratified**: 2026-06-23 | **Last Amended**: 2026-06-23
