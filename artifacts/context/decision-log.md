# Decision Log

**Project**: Hackathon -- Webapp-Optimized BMAD Swarm
**Last Updated**: 2026-02-23

---

## Quick Reference

| D-ID | Decision | Phase | Status |
|---|---|---|---|
| D-001 | Split developer into frontend-developer and backend-developer | Definition | Active |
| D-002 | API contract as frontend/backend boundary | Definition | Active |
| D-003 | Webapp knowledge is additive to existing agents | Definition | Active |
| D-004 | Agent files are stack-agnostic; stack deferred to architect | Definition | Active |
| D-005 | Skip Exploration phase by default | Definition | Active |
| D-006 | Use lightweight PRD format | Definition | Active |
| D-007 | Batch reviews per-epic instead of per-story | Definition | Active |
| D-008 | Skip per-epic retrospectives | Definition | Active |
| D-009 | Merge delivery into final implementation sprint | Definition | Active |
| D-010 | Human approval at PRD and architecture only | Definition | Active |
| D-011 | Create Stack Selection Guide artifact | Definition | Active |
| D-012 | Create Webapp Quality Gates artifact | Definition | Active |
| D-013 | Create Webapp Patterns Library artifact | Definition | Active |
| D-014 | Preserve D-ID traceability system unchanged | Definition | Active |
| D-015 | No separate UX Designer agent | Definition | Active |
| D-016 | No separate Performance Engineer agent | Definition | Active |

---

## Detailed Records

### D-001: Split Developer into Frontend-Developer and Backend-Developer

- **Phase**: Definition (PRD)
- **Type**: Strategic
- **Decision**: Replace the generic `developer` agent with two specialized agents: `frontend-developer` (owns browser-side code) and `backend-developer` (owns server-side code).
- **Rationale**: Frontend and backend require different expertise domains (component patterns vs API design), different testing patterns (component rendering vs API integration), and different quality concerns (accessibility vs data integrity). Splitting enables natural parallelism once API contracts are defined. Analysis Section 4.1 provides the full case.
- **Alternatives Considered**:
  - Keep a single developer agent with webapp-enhanced knowledge. Rejected: context window dilution and inability to parallelize.
  - Three-way split (frontend, backend, fullstack). Rejected: fullstack agent would overlap both others; adds coordination overhead without clear benefit.
- **Impact**: Orchestrator routing logic, story engineer story creation, architecture API contract detail.

### D-002: API Contract as Frontend/Backend Boundary

- **Phase**: Definition (PRD)
- **Type**: Strategic
- **Decision**: The API contract defined in the architecture document is the formal boundary between frontend and backend ownership. Frontend owns everything in the browser; backend owns everything on the server.
- **Rationale**: The API contract is the natural interface between client and server in any webapp architecture. It is already a required artifact in the BMAD architecture schema. Using it as the ownership boundary is zero-overhead and unambiguous.
- **Alternatives Considered**:
  - Feature-based ownership (each developer owns a full feature end-to-end). Rejected: creates overlapping responsibilities and prevents parallelism.
  - Layer-based ownership with shared middleware. Rejected: middleware ownership is ambiguous and creates conflicts.
- **Impact**: Story engineer must create coordinated story pairs; architect must define API contracts with enough detail for frontend to build against mocks.

### D-003: Webapp Knowledge Is Additive to Existing Agents

- **Phase**: Definition (PRD)
- **Type**: Strategic
- **Decision**: Webapp-specific knowledge is added as new sections within existing agent files. No original BMAD-Teams content is removed or modified.
- **Rationale**: Preserves the proven base methodology. Allows agents to handle non-webapp tasks if needed. Reduces risk of introducing bugs by modifying battle-tested instructions. Makes diffs reviewable.
- **Alternatives Considered**:
  - Create entirely new agent files from scratch. Rejected: duplicates proven methodology; higher risk of missing critical behaviors.
  - Use conditional sections loaded based on project type. Rejected: adds complexity; agent files should be simple Markdown.
- **Impact**: Agent file structure; diff reviewability.

### D-004: Agent Files Are Stack-Agnostic

- **Phase**: Definition (PRD)
- **Type**: Strategic
- **Decision**: No agent file hardcodes assumptions about specific frameworks, languages, or tools. Stack selection is deferred to the architect at runtime.
- **Rationale**: The hackathon stack is unknown until the day of competition. Agent files that assume React or Django would break for teams choosing Vue or FastAPI. The architect reads project requirements and selects the stack, recording the choice with a D-ID.
- **Alternatives Considered**:
  - Ship framework-specific agent variants (react-frontend-developer, vue-frontend-developer). Rejected: combinatorial explosion; maintenance burden.
  - Default to a recommended stack with override capability. Rejected: biases the swarm toward one ecosystem.
- **Impact**: All agent files; methodology artifacts; example sections must use conditional language.

### D-005: Skip Exploration Phase by Default

- **Phase**: Definition (PRD)
- **Type**: Strategic
- **Decision**: The default hackathon workflow skips the Exploration phase entirely. It is available if the human explicitly requests it.
- **Rationale**: Hackathon competitors arrive with a concept. Market research, domain analysis, and feasibility studies add latency (researcher agent + artifact creation + orchestrator processing) without proportional value when the concept is already defined.
- **Impact**: Phase configuration; task templates; orchestrator entry point logic.

### D-006: Use Lightweight PRD Format

- **Phase**: Definition (PRD)
- **Type**: Tactical
- **Decision**: Hackathon PRDs cover core capabilities, 2-3 user journeys (happy path focus), and essential NFRs only. Detailed personas, quantified success metrics, domain requirements, and growth phases are skipped.
- **Rationale**: Full PRD sections create diminishing returns under time pressure. The strategist's time is better spent on clarity of core requirements than exhaustive documentation.
- **Impact**: Strategist agent instructions; PRD quality gate criteria.

### D-007: Batch Reviews Per-Epic Instead of Per-Story

- **Phase**: Definition (PRD)
- **Type**: Strategic
- **Decision**: Code reviews happen after each epic is complete, not after each individual story. Only blocking findings (security vulnerabilities, broken functionality, missing acceptance criteria) trigger rework.
- **Rationale**: Per-story reviews with up to 2 retries per story create worst-case 3N review cycles for N stories. Batching reduces overhead while still catching critical issues. Advisory findings are logged for future reference but do not block progress.
- **Impact**: Task templates; orchestrator review scheduling; reviewer instructions.

### D-008: Skip Per-Epic Retrospectives

- **Phase**: Definition (PRD)
- **Type**: Tactical
- **Decision**: No retrospective between epics. A single retrospective runs at the end of the project if time permits.
- **Rationale**: A hackathon is effectively a single sprint. Inter-epic retrospectives add analysis overhead without enough remaining runway to apply learnings.
- **Impact**: Task templates; retrospective agent invocation.

### D-009: Merge Delivery into Final Implementation Sprint

- **Phase**: Definition (PRD)
- **Type**: Tactical
- **Decision**: The Delivery phase is folded into the last implementation sprint. Final review and validation happen as part of the last epic's review.
- **Rationale**: A separate delivery phase adds a phase transition gate (orchestrator coordination, context switching) without adding quality. The same validation happens either way.
- **Impact**: Phase configuration; task templates.

### D-010: Human Approval at PRD and Architecture Only

- **Phase**: Definition (PRD)
- **Type**: Strategic
- **Decision**: Human approval is required after PRD creation and after architecture creation. All other decision points are auto-resolved by the orchestrator.
- **Rationale**: PRD and architecture are the two highest-leverage decision points. A wrong product direction wastes all subsequent work. A wrong architecture requires full reimplementation. These two gates are worth the pause. All other decisions (story ordering, code patterns, review findings) can be auto-resolved without significant risk.
- **Impact**: Phase configuration; task templates; orchestrator autonomy settings.

### D-011: Create Stack Selection Guide Artifact

- **Phase**: Definition (PRD)
- **Type**: Tactical
- **Decision**: Create `methodology/webapp/stack-selection.md` as a decision framework for the architect to use when choosing the webapp technology stack.
- **Rationale**: The architect needs structured criteria for selecting rendering strategy, frontend framework, CSS approach, backend framework, database, authentication method, and hosting. Without a guide, these decisions may be made ad hoc or based on the architect agent's training biases.
- **Impact**: Architect agent references this artifact; methodology directory gains a `webapp/` subdirectory.

### D-012: Create Webapp Quality Gates Artifact

- **Phase**: Definition (PRD)
- **Type**: Tactical
- **Decision**: Create `methodology/webapp/quality-gates.md` with supplemental quality criteria for webapp artifacts.
- **Rationale**: Standard quality gates do not cover responsive design, accessibility, web performance, or API contract completeness. These are critical quality dimensions for web applications.
- **Impact**: Reviewer and QA agents reference this artifact.

### D-013: Create Webapp Patterns Library Artifact

- **Phase**: Definition (PRD)
- **Type**: Tactical
- **Decision**: Create `methodology/webapp/common-patterns.md` as a reference of common webapp implementation patterns.
- **Rationale**: Auth flows, CRUD operations, file uploads, real-time updates, pagination, search, and form validation recur in nearly every webapp. Documented patterns reduce developer agent decision-making time.
- **Impact**: Frontend-developer and backend-developer agents reference this artifact.

### D-014: Preserve D-ID Traceability System Unchanged

- **Phase**: Definition (PRD)
- **Type**: Strategic
- **Decision**: The BMAD-Teams D-ID traceability system is preserved in full. Every decision receives a D-ID that is traceable from creation through verification.
- **Rationale**: Decision traceability is a core strength of the BMAD methodology. It prevents orphaned decisions, enables the reviewer to verify compliance, and creates an audit trail. The overhead is minimal (adding D-NNN references to artifacts).
- **Impact**: All agents; all artifacts.

### D-015: No Separate UX Designer Agent

- **Phase**: Definition (PRD)
- **Type**: Strategic
- **Decision**: UX design concerns are distributed to the architect (frontend architecture section) and story engineer (UI specifications in acceptance criteria). No dedicated UX Designer agent is created.
- **Rationale**: A dedicated UX agent adds a phase between architecture and stories (or a parallel track requiring coordination). In hackathon context, the latency cost exceeds the quality benefit. The architect can define component hierarchy and page layouts; the story engineer can specify loading/error/empty states.
- **Impact**: Architect and story engineer gain UX responsibilities.

### D-016: No Separate Performance Engineer Agent

- **Phase**: Definition (PRD)
- **Type**: Strategic
- **Decision**: Performance engineering concerns are distributed to frontend-developer (client performance), backend-developer (server performance), and QA (validation against NFR targets). No dedicated Performance Engineer agent is created.
- **Rationale**: Performance is a cross-cutting concern better handled by the agents already responsible for the code. A separate agent would need to review all code, duplicating the reviewer's work with a narrower lens.
- **Impact**: Developer and QA agents include performance in their responsibilities.
