# Product Requirements Document: Webapp-Optimized BMAD Swarm

**Status**: Draft -- Awaiting Human Approval
**Author**: Strategist Agent
**Date**: 2026-02-23
**Version**: 1.0

---

## 1. Product Overview

### Problem Statement

BMAD-Teams provides a powerful multi-agent swarm for software development, but it treats all project types identically. A CLI tool, a data pipeline, and a fullstack web application all receive the same generic developer agent, the same unspecialized methodology, and the same workflow gates. For hackathon competitors building fullstack web applications under extreme time pressure, this generality creates two problems:

1. **Lost expertise**: A single generic developer agent cannot carry deep knowledge of both frontend concerns (component architecture, responsive design, accessibility, client-side state) and backend concerns (API design, database migrations, authentication, server security) simultaneously. The agent's context window is spent on breadth rather than depth.

2. **Lost speed**: The full BMAD methodology includes exploration phases, detailed PRDs, per-story review cycles, and multi-phase delivery gates that are calibrated for production software on a weeks-to-months timeline. A hackathon operates on a hours-to-day timeline. The ceremony-to-output ratio must be inverted.

### Target User

A hackathon competitor who:
- Knows they are building a fullstack web application (frontend + backend + database)
- Does not know the specific technology stack until the day of the competition
- Wants the swarm to make intelligent stack-agnostic decisions and then execute rapidly
- Values working software over comprehensive documentation
- Needs human approval only at critical junctures (PRD direction, architecture choices)

### Success Criteria

- The customized swarm can begin development on any mainstream web stack (React/Vue/Svelte/Angular + Node/Python/Go/Ruby + SQL/NoSQL) without modification to agent files
- Frontend and backend development can proceed in parallel once API contracts are defined
- Time from concept to first working endpoint is reduced compared to generic BMAD-Teams
- All agents demonstrate webapp domain knowledge in their outputs without being prompted
- The methodology preserves decision traceability (D-IDs) while eliminating non-essential gates

---

## 2. Functional Requirements

### FR-01: Specialized Frontend Developer Agent

A `frontend-developer` agent replaces the generic `developer` for all frontend work in webapp projects.

**Ownership scope**:
- Component implementation following the chosen framework's patterns (React, Vue, Svelte, Angular, or others)
- CSS/styling implementation including responsive design across breakpoints
- Client-side state management (server state caching, UI state, form state, URL state)
- Accessibility implementation (semantic HTML, ARIA attributes, keyboard navigation, focus management)
- Client-side routing and navigation
- Frontend performance optimization (code splitting, lazy loading, image optimization)
- Frontend testing (component tests, E2E tests, accessibility tests)
- Loading states, error boundaries, empty states, skeleton screens
- Browser compatibility considerations

**Acceptance Criterion**: Given a story assigned to `frontend-developer`, the agent's output demonstrates framework-appropriate component patterns, includes responsive design considerations, and produces component-level tests -- all without the story explicitly requesting these behaviors. (D-001)

### FR-02: Specialized Backend Developer Agent

A `backend-developer` agent replaces the generic `developer` for all backend work in webapp projects.

**Ownership scope**:
- API endpoint implementation following architecture contracts (REST or GraphQL)
- Database schema design, migrations, and seed data
- Authentication and authorization implementation (JWT, sessions, OAuth, middleware guards)
- Business logic in service/domain layer
- Input validation and sanitization at API boundaries
- Error handling, logging, and structured error responses
- File upload handling and storage integration
- Background jobs and task queues when applicable
- Backend testing (API integration tests, database tests, auth flow tests)
- Rate limiting, CORS configuration, security headers

**Acceptance Criterion**: Given a story assigned to `backend-developer`, the agent's output demonstrates proper API contract adherence, includes input validation at every endpoint, and produces API integration tests -- all without the story explicitly requesting these behaviors. (D-001)

### FR-03: Non-Overlapping Frontend/Backend Responsibility Boundary

The boundary between frontend-developer and backend-developer is defined by the API contract. The frontend-developer owns everything that runs in the browser. The backend-developer owns everything that runs on the server. The API contract (defined in the architecture) is the shared interface.

**Boundary rules**:
- Frontend-developer never writes database queries, migrations, or server-side middleware
- Backend-developer never writes UI components, CSS, or client-side routing
- Shared validation logic (e.g., email format) is implemented independently on both sides -- the backend validates for security, the frontend validates for UX
- The story engineer creates coordinated story pairs when a feature spans the boundary, with the backend story providing the API contract the frontend story consumes

**Acceptance Criterion**: Given a feature that spans frontend and backend, the story engineer produces two separate stories with explicit API contract references, and neither developer agent produces code outside its ownership boundary. (D-002)

### FR-04: All Existing Agents Updated with Webapp Domain Knowledge

All 11 non-developer agents (orchestrator, researcher, architect, story-engineer, qa, reviewer, ideator, devops, security, tech-writer, retrospective) are updated with webapp-specific knowledge, patterns, and decision frameworks while preserving their base BMAD methodology.

**Per-agent webapp additions** (summary; full detail in analysis document):

| Agent | Key Webapp Additions |
|---|---|
| Orchestrator | Webapp entry point; routes to frontend-dev + backend-dev; webapp complexity factors (pages, real-time, auth, integrations) |
| Researcher | Webapp tech evaluation templates (rendering strategy, CSS methodology, hosting); web performance research focus |
| Strategist | Responsive design requirements; web performance NFRs with specific metrics; authentication UX; SEO considerations |
| Architect | SPA/SSR/SSG decision framework; stateless auth strategy; CDN/caching; real-time patterns; frontend state architecture; CORS/security headers; project structure |
| Story Engineer | Responsive AC templates; accessibility AC on every UI story; loading/error/empty states; coordinated frontend/backend story pairs |
| QA | Frontend testing knowledge integration; visual regression; accessibility testing (axe-core); API contract testing; Lighthouse CI |
| Reviewer | Webapp security checklist (CSP, CORS, cookies, XSS, CSRF); responsive design review; accessibility review; performance review; frontend anti-pattern detection |
| Ideator | Platform strategy lens; webapp-specific brainstorming prompts; web feasibility considerations |
| DevOps | Static/SPA deployment patterns; fullstack deployment; zero-downtime DB migrations; webapp CI pipeline; environment-specific config |
| Security | OWASP Top 10 Web focus; CSP analysis; cookie security; CORS misconfiguration; client-side storage security; third-party script assessment |
| Tech Writer | API docs (OpenAPI/Swagger); component documentation; deployment guide templates |
| Retrospective | Frontend pattern analysis; build/bundle size trends |

**Acceptance Criterion**: Each of the 11 updated agent files contains a clearly marked webapp-specific section that adds domain knowledge relevant to fullstack web development, and the base agent behavior described in the original BMAD-Teams file is preserved. (D-003)

### FR-05: Orchestrator Routes to Frontend and Backend Developers Correctly

The orchestrator recognizes webapp projects and spawns `frontend-developer` and `backend-developer` instead of the generic `developer`. Routing logic:

- Stories tagged or scoped to frontend work are assigned to `frontend-developer`
- Stories tagged or scoped to backend work are assigned to `backend-developer`
- Stories that span both layers are split by the story engineer into coordinated pairs before assignment
- If a story's scope is ambiguous, the orchestrator assigns it to the agent whose ownership domain covers the majority of the work and notes the cross-boundary dependency

**Acceptance Criterion**: Given a set of stories that include frontend-only, backend-only, and fullstack features, the orchestrator assigns each story to the correct developer agent, and no story is assigned to a generic `developer` agent. (D-001, D-002)

### FR-06: Stack-Agnostic Operation

No agent file contains hardcoded assumptions about a specific framework, language, or tool. All agent files express knowledge in terms of patterns and categories rather than specific implementations.

**Stack-agnostic patterns**:
- Agents reference "component framework" not "React"; "CSS methodology" not "Tailwind"; "ORM" not "Prisma"
- When an agent needs to give examples, it uses conditional language: "If using React, prefer functional components with hooks; if using Vue, prefer Composition API"
- Technology-specific decisions are deferred to the architect, who selects the stack based on project requirements and records the decision with a D-ID
- Once the architect selects a stack, downstream agents read the architecture document to learn the chosen technologies -- the agent files themselves remain stack-agnostic

**Acceptance Criterion**: A text search of all agent files for framework-specific terms (React, Vue, Next.js, Express, Django, Rails, Prisma, Tailwind, etc.) returns zero matches outside of conditional example blocks that demonstrate pattern applicability across multiple options. (D-004)

### FR-07: Hackathon-Speed Workflow

The methodology is streamlined for hackathon pace with specific optimizations:

1. **Skip Exploration phase by default**: The hackathon competitor provides the concept directly. Exploration is available but not in the default task flow. (D-005)

2. **Lightweight PRD**: Core capabilities, 2-3 user journeys (happy path focus), essential NFRs only. Skip detailed personas, success metrics quantification, domain requirements, and growth phases. (D-006)

3. **Parallel frontend/backend development**: Once API contracts are defined in the architecture, frontend and backend stories can execute simultaneously. (D-001)

4. **Batched reviews**: Reviews happen per-epic rather than per-story. Only blocking findings (security vulnerabilities, broken functionality, missing acceptance criteria) trigger rework. Advisory findings are logged but do not block progress. (D-007)

5. **No per-epic retrospective**: A single retrospective runs at the end if time permits. (D-008)

6. **Merged delivery phase**: Final validation folds into the last implementation sprint rather than being a separate phase. (D-009)

7. **Reduced phase flow**: Definition (lightweight) -> Design -> Implementation (with integrated review and delivery)

**Acceptance Criterion**: The customized task templates and phase configuration implement all seven optimizations listed above, and the default hackathon workflow completes in three phases (Definition, Design, Implementation) rather than the standard six. (D-005 through D-009)

### FR-08: Human Approval Gates at PRD and Architecture Only

Despite hackathon speed optimizations, human approval remains mandatory at two points:

1. **After PRD creation**: The human confirms the product direction before architecture begins
2. **After architecture creation**: The human confirms technology choices and system design before implementation begins

All other decision points operate in auto mode -- the orchestrator resolves them without human intervention. The orchestrator informs the human of significant decisions but does not block on approval.

**Acceptance Criterion**: The phase configuration and task templates include exactly two human-approval gates (post-PRD, post-architecture), and all other decision points are configured for auto-resolution. (D-010)

### FR-09: Webapp-Specific Methodology Artifacts

Three new methodology artifacts support webapp development:

1. **Stack Selection Guide** (`methodology/webapp/stack-selection.md`): A decision framework the architect uses when choosing the webapp technology stack. Covers rendering strategy (SPA/SSR/SSG/hybrid), frontend framework, CSS approach, backend framework, database, authentication approach, and hosting. Each category includes selection criteria, tradeoffs, and "when to choose X" guidance -- without recommending a specific option. (D-011)

2. **Webapp Quality Gates** (`methodology/webapp/quality-gates.md`): Supplemental quality criteria for webapp artifacts. Adds responsive design checks, accessibility validation, web performance metrics, and API contract completeness to existing quality gates. (D-012)

3. **Webapp Patterns Library** (`methodology/webapp/common-patterns.md`): A reference of common webapp implementation patterns that agents can reference. Covers authentication flows, CRUD operations, file uploads, real-time updates, pagination, search, and form validation. Each pattern describes the general approach without specifying a framework. (D-013)

**Acceptance Criterion**: The three methodology artifacts exist, contain no framework-specific recommendations, and are referenced by at least one agent file each (stack selection by architect, quality gates by reviewer and QA, patterns library by frontend-developer and backend-developer). (D-011, D-012, D-013)

### FR-10: Decision Traceability Maintained

The D-ID system from BMAD-Teams is fully preserved. Every decision made during the project lifecycle receives a unique D-ID that is traceable from creation through implementation and verification.

**Traceability chain**:
- Product brief decisions (D-NNN) flow into PRD requirement references
- PRD decisions flow into architecture ADRs
- Architecture decisions flow into story dev notes
- Story decisions flow into code comments and test descriptions
- The reviewer verifies forward and backward traceability in every review report

**Acceptance Criterion**: The decision traceability methodology files are included unchanged in the customized swarm, and every agent file that produces artifacts references the D-ID system in its output instructions. (D-014)

---

## 3. Non-Functional Requirements

### NFR-01: Agent File Self-Containment

Each agent file is a single Markdown document that can be loaded as a system prompt without external file dependencies beyond the BMAD methodology directory. No agent file requires downloading packages, calling APIs, or referencing files outside the swarm repository.

**Acceptance Criterion**: Each agent file can be loaded in isolation as a system prompt and produces coherent, role-appropriate responses without access to other agent files.

### NFR-02: Graceful Degradation When Stack Is Unknown

All agents operate correctly before the architect selects a technology stack. Agents that run before architecture (strategist, researcher, ideator) produce stack-agnostic outputs. Agents that run after architecture (developers, QA, reviewer) read the architecture document to learn the chosen stack.

**Acceptance Criterion**: The strategist and researcher agents produce valid outputs when no technology stack has been selected, and the developer agents produce valid outputs after reading an architecture document that specifies any mainstream web stack.

### NFR-03: Webapp Knowledge Is Additive

Webapp-specific content is added to agent files in clearly marked sections. No base BMAD methodology content is removed or altered. An agent file for the webapp swarm should be recognizable as an enhanced version of the original BMAD-Teams agent.

**Acceptance Criterion**: A diff between each original BMAD-Teams agent file and the webapp-customized version shows only additions (new sections, new list items, new paragraphs) and no deletions of original content.

### NFR-04: Consistent Agent File Format

All agent files (including the two new developer agents) follow the same structural format as the originals in BMAD-Teams: role summary, key behaviors, input/output artifacts, quality standards, and any domain-specific sections.

**Acceptance Criterion**: Every agent file contains the structural sections present in the original BMAD-Teams format, in the same order, with webapp additions appearing after the base content within each section.

### NFR-05: Parallel Developer Execution

The swarm supports two developer agents (frontend + backend) executing simultaneously on different stories without conflicts. Story assignments, file paths, and artifact outputs do not collide.

**Acceptance Criterion**: Two developer agents can execute concurrently on separate stories that touch different parts of the codebase (frontend/ and backend/ or equivalent directories) without file conflicts or merge issues.

---

## 4. Out of Scope

This customization explicitly does NOT include:

1. **A separate UX Designer agent**: UX concerns are distributed to the architect (frontend architecture section) and story engineer (UI specifications in acceptance criteria). A dedicated UX agent adds latency without proportional value in hackathon context. (D-015)

2. **A separate Performance Engineer agent**: Performance concerns are distributed to frontend-developer (client performance), backend-developer (server performance), and QA (validation against NFR targets). (D-016)

3. **Mobile-native or desktop application support**: This swarm is for web applications accessed through browsers. React Native, Flutter, Electron, and similar hybrid frameworks are not in scope.

4. **Specific framework presets or starter templates**: The swarm does not ship with pre-configured project templates for Next.js, Django, Rails, etc. Stack selection happens at runtime through the architect.

5. **Production deployment automation**: While the devops agent can design CI/CD pipelines, this swarm does not include pre-built deployment scripts for specific platforms (Vercel, AWS, etc.).

6. **Modifying the BMAD-Teams core methodology files**: The `phases.yaml`, decision traceability, and decision classification files are used as-is or extended -- never modified.

7. **Multi-project or multi-repo support**: The swarm assumes a single project in a single repository (monorepo or otherwise).

8. **Real-time collaboration between human and agents during coding**: The human approves at gates and reviews at the end. They do not pair-program with agents during implementation.

---

## 5. Acceptance Criteria Summary

| Requirement | Acceptance Criterion |
|---|---|
| FR-01 | Frontend-developer agent demonstrates framework-appropriate patterns, responsive design, and component tests without explicit prompting |
| FR-02 | Backend-developer agent demonstrates API contract adherence, input validation, and API integration tests without explicit prompting |
| FR-03 | Fullstack features produce two separate stories; neither developer writes code outside its boundary |
| FR-04 | Each of 11 agents has a webapp-specific section; base behavior preserved |
| FR-05 | Stories are assigned to correct developer agent; no generic developer used |
| FR-06 | No framework-specific terms in agent files outside conditional example blocks |
| FR-07 | Default workflow completes in three phases with all seven speed optimizations |
| FR-08 | Exactly two human-approval gates (PRD, architecture); all else auto-resolved |
| FR-09 | Three new methodology artifacts exist, are stack-agnostic, and are referenced by agents |
| FR-10 | D-ID system preserved; all artifact-producing agents reference D-IDs |
| NFR-01 | Agent files load as system prompts without external dependencies |
| NFR-02 | Pre-architecture agents work without stack; post-architecture agents adapt to any stack |
| NFR-03 | Diff shows additions only, no deletions of original content |
| NFR-04 | All agent files follow the original BMAD-Teams structural format |
| NFR-05 | Two developers execute concurrently without file conflicts |

---

## 6. Decisions Made

All decisions are logged with D-IDs for traceability.

| D-ID | Decision | Rationale |
|---|---|---|
| D-001 | Split generic developer into frontend-developer and backend-developer | Different expertise domains, testing patterns, and quality concerns; enables natural parallelism once API contracts are defined (see analysis Section 4.1) |
| D-002 | API contract is the boundary between frontend and backend ownership | Clear, enforceable boundary; the contract is defined in architecture and shared by both developers; prevents overlap and enables parallel work |
| D-003 | Webapp knowledge is additive to existing agents, not a replacement | Preserves base BMAD methodology; allows agents to work on non-webapp tasks if needed; reduces risk of breaking existing behavior |
| D-004 | Agent files are stack-agnostic; stack selection deferred to architect | Hackathon stack is unknown until day-of; agent files cannot assume React/Vue/etc.; architect reads project requirements and selects stack with a D-ID |
| D-005 | Skip Exploration phase by default in hackathon workflow | Hackathon competitor provides concept directly; market/domain research adds latency without proportional value; exploration available if explicitly requested |
| D-006 | Use lightweight PRD format for hackathon | Full PRD with detailed personas, quantified success metrics, and domain requirements creates diminishing returns under time pressure; core capabilities and happy-path journeys are sufficient |
| D-007 | Batch reviews per-epic instead of per-story | Per-story reviews create up to 3x review cycles (2 retries per story); batching reduces overhead while still catching blocking issues |
| D-008 | Skip per-epic retrospectives; single final retrospective only | Hackathon is effectively a single sprint; per-epic retrospectives add analysis overhead between epics; a single retrospective at the end captures all learnings |
| D-009 | Merge delivery phase into final implementation sprint | Separate delivery phase adds a phase transition gate without adding quality; final review and validation happen as part of the last epic |
| D-010 | Maintain human approval at PRD and architecture despite hackathon speed | These are the two highest-leverage decision points; a wrong product direction or wrong architecture wastes more time than the approval gate costs; all other gates auto-resolve |
| D-011 | Create a Stack Selection Guide methodology artifact | The architect needs a structured decision framework for choosing webapp technologies; this guide provides criteria without prescribing choices |
| D-012 | Create Webapp Quality Gates methodology artifact | Standard quality gates do not cover responsive design, accessibility, web performance, or API contract completeness; supplemental gates fill this gap |
| D-013 | Create Webapp Patterns Library methodology artifact | Common webapp patterns (auth, CRUD, file upload, real-time, pagination) benefit from documented approaches that developers can reference; keeps patterns stack-agnostic |
| D-014 | Preserve D-ID traceability system unchanged | Decision traceability is a core BMAD methodology strength; removing it would break the artifact chain; it adds minimal overhead |
| D-015 | No separate UX Designer agent | UX concerns distributed to architect (frontend architecture) and story engineer (UI specs in AC); a dedicated agent adds latency in hackathon context without proportional value |
| D-016 | No separate Performance Engineer agent | Performance concerns distributed to frontend-dev (client), backend-dev (server), and QA (validation); a dedicated agent is overhead for hackathon scope |
