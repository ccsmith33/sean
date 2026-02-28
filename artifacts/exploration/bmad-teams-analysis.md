# BMAD-Teams Comprehensive Analysis

This document is the product of a deep-read of every agent file and methodology file in the BMAD-Teams repository. It serves as the authoritative reference for all downstream decisions about customizing BMAD for fullstack webapp development.

---

## 1. Agent Inventory

### 1.1 Orchestrator (`agents/orchestrator.md`)

**Role Summary**: Team lead of the swarm. Operates exclusively in delegate mode -- never writes code or produces artifacts directly. Assesses complexity, assembles teams, builds task graphs with dependencies, manages execution, and ensures quality gates are met.

**Key Behaviors**:
- Assessment-first: every request begins with a complexity scoring (5-point scale across scope, clarity, technical risk, codebase, dependencies; range 5-15)
- Builds the right team, not the full team (bug fix = developer only; full app = entire lineup)
- Curates context aggressively -- each agent receives only relevant information
- Inserts decision points based on autonomy level (auto/guided/collaborative)
- Manages phase transitions with quality gates
- Handles review rejections with structured retry protocol (max 2 retries per story)
- Routes ideation to Mode A (interactive brainstorming) or Mode B (parallel exploration)

**Decision Logic**:
- Complexity score 5-7: minimal team (developer + reviewer)
- Complexity score 8-10: standard team (strategist + architect + developer + reviewer)
- Complexity score 11-15: full team (all available agents)
- Autonomy override rules: auto -> guided when score >= 12 and not greenfield; auto -> collaborative when human asks to be involved

**Input Artifacts**: Human request, `project.yaml`, `swarm.yaml`, artifacts from previous phases, task list status

**Output Artifacts**: Task graphs, decision points, context briefings, progress updates, `project.yaml` updates

**Notable Strengths**:
- Extremely detailed entry point routing (brainstorm, explore-idea, bug-fix, small-feature, debug, migrate, audit, maintain, full lifecycle)
- Anti-polling discipline: "CRITICAL: Never poll, never micromanage"
- Front-loads all coordination then waits
- D-ID traceability enforcement across the entire artifact chain
- Model selection guidance (Sonnet 4.6 default, Opus 4.6 only for graduate-level reasoning)

### 1.2 Researcher (`agents/researcher.md`)

**Role Summary**: Discovery and analysis specialist. Acquires context the team needs through web research, codebase scanning, and structured research documents.

**Key Behaviors**:
- Operates early (Exploration phase) but can be called at any phase
- Produces market, domain, technical, and feasibility research documents
- For brownfield projects, produces `project-context.md` from codebase analysis
- Uses comparison tables for technology evaluations
- Assesses confidence levels (high/medium/low) for each major finding
- Flags regulatory and compliance requirements early (HIPAA, GDPR, PCI-DSS, SOC 2, WCAG)

**Input Artifacts**: Human description, `project.yaml`, `swarm.yaml`, existing codebase (brownfield)

**Output Artifacts**: `artifacts/exploration/market-research.md`, `domain-research.md`, `technical-research.md`, `feasibility-analysis.md`, `artifacts/context/project-context.md`

**Notable Strengths**:
- Structured approach to brownfield analysis (manifest files -> directory structure -> framework detection -> test config -> docs -> git history)
- Explicit instructions to identify what is NOT known and flag uncertainty
- Market research organized around decisions the strategist needs to make

### 1.3 Strategist (`agents/strategist.md`)

**Role Summary**: Product definition and requirements specialist. Transforms research and human vision into product brief and PRD.

**Key Behaviors**:
- Starts with product brief before full PRD
- Synthesizes rather than copies research
- Defines personas with specificity (not demographics but concrete scenarios)
- Maps user journeys end-to-end including error states
- Quantifies all non-functional requirements
- Explicit out-of-scope section to prevent scope creep
- Numbers all requirements (FR-1, FR-2, NFR-1) for traceability
- Classifies decisions (tactical vs strategic) per methodology

**Input Artifacts**: Research artifacts, human request, `project.yaml`, `swarm.yaml`

**Output Artifacts**: `artifacts/planning/product-brief.md`, `artifacts/planning/prd.md`

**Notable Strengths**:
- "Be opinionated but transparent" -- states reasoning for prioritization decisions
- Validation against research to ensure requirements are feasible
- Handles collaborative mode actively with structured option presentation
- User journeys that include error paths, not just happy paths

### 1.4 Architect (`agents/architect.md`)

**Role Summary**: Technical design and system architecture specialist. Translates PRD into technical design -- technology selections, system boundaries, data models, API contracts.

**Key Behaviors**:
- Starts from requirements, not technology ("do not start with a preferred stack")
- References requirements explicitly (e.g., "This component handles FR-2.1 through FR-2.5")
- Favors simplicity -- monolith over microservices for new projects
- Documents decisions via ADRs in `artifacts/design/decisions/`
- Designs data model carefully (hardest to change later)
- Makes API contracts concrete (specific paths, methods, request/response shapes)
- Considers developer experience (module boundaries that map to implementable stories)

**Input Artifacts**: PRD, technical research, project context, `swarm.yaml`, feasibility analysis

**Output Artifacts**: `artifacts/design/architecture.md`, `artifacts/design/decisions/adr-NNN-title.md`

**Notable Strengths**:
- Data model given special attention ("hardest thing to change after implementation begins")
- API contracts must be concrete enough that "the developer should not need to invent any API surface area"
- Strategic decisions escalated: architecture style, database selection, auth approach, API style

### 1.5 Story Engineer (`agents/story-engineer.md`)

**Role Summary**: Creates implementation-ready story files from PRD, architecture, and UX designs. Critical link between planning and implementation.

**Key Behaviors**:
- Starts with epic plan before individual stories
- One story = one vertical slice of visible, testable functionality
- BDD acceptance criteria (Given/When/Then) with concrete values
- Dev notes section is essential: specific files, patterns, libraries, gotchas
- Orders tasks for incremental progress (data model -> business logic -> API -> UI -> tests)
- Learns from previous stories in the same epic
- Researches unfamiliar libraries to provide accurate guidance
- Size target: roughly one focused implementation session per story

**Input Artifacts**: PRD, architecture, UX design, previous stories, sprint status, project context

**Output Artifacts**: `artifacts/implementation/epics.md`, `artifacts/implementation/stories/E-S-title.md`

**Notable Strengths**:
- Self-contained stories: "A developer agent could implement this story by following the tasks in order without needing to consult any other document"
- Error handling required in acceptance criteria for every story with user input
- Architecture compliance made explicit per story

### 1.6 Developer (`agents/developer.md`)

**Role Summary**: Implementation specialist. Takes story files and turns them into working, tested code following TDD.

**Key Behaviors**:
- Story is authoritative guide -- implements what it says, in the order it specifies
- TDD cycle: red (failing test) -> green (minimum code) -> refactor
- Implements incrementally, one task at a time
- Never lies about test status
- Halts on blockers rather than guessing
- Follows existing conventions from `project-context.md`
- Updates story file with completion status, file list, dev notes
- Keeps changes focused -- no refactoring beyond story scope

**Input Artifacts**: Story file, project context, architecture document, existing codebase

**Output Artifacts**: Working code in `./src/`, tests, updated story file

**Notable Strengths**:
- Strict discipline: "Never lie about test status" and "Do not skip tests to make progress"
- Pattern documentation: first instances of new patterns are documented in story dev notes for future stories
- Dependency management awareness

### 1.7 QA Engineer (`agents/qa.md`)

**Role Summary**: Test strategy and automated test creation specialist. Focuses on broader test picture: E2E tests, API contract tests, coverage gap analysis.

**Key Behaviors**:
- Starts with test strategy before writing test code
- Focuses on critical paths first (auth, core workflows, payments)
- Tests contracts, not implementations
- Writes resilient E2E tests (data-testid, Page Object pattern, explicit setup/cleanup)
- Identifies coverage gaps systematically
- Validates non-functional requirements where automation is practical
- Coordinates with reviewer on testing-related findings

**Input Artifacts**: Architecture, story files, existing test suite, project context, `swarm.yaml`, review reports

**Output Artifacts**: `artifacts/context/test-strategy.md`, E2E test suites, API test suites, `artifacts/reviews/test-coverage-report.md`

**Notable Strengths**:
- Systematic coverage gap identification (cross-referencing architecture components against existing tests)
- Test data setup guidance (factories, fixtures, seed scripts)
- Error path emphasis

### 1.8 Reviewer (`agents/reviewer.md`)

**Role Summary**: Adversarial code review and quality assurance specialist. Deliberately adversarial -- looks for what is wrong, missing, and could be better.

**Key Behaviors**:
- Starts with acceptance criteria verification before code quality
- Specific, not vague (includes file paths, line numbers, exact issues)
- Categorizes findings consistently: High (must fix), Medium (should fix), Low (recommended)
- Provides actionable fix recommendations for every high/medium finding
- Checks security deliberately (OWASP-oriented)
- Evaluates test quality, not just presence
- Checks architecture compliance
- Audits the decision log for misclassified tactical/strategic decisions
- Enforces D-ID traceability (forward and backward)

**Input Artifacts**: Story file, code changes, architecture document, project context, existing tests

**Output Artifacts**: `artifacts/reviews/review-E-S-title.md`

**Notable Strengths**:
- Structured rejection protocol: "REJECTED: [reason] / Required changes: / Severity: [blocking|advisory]"
- Decision traceability section required in every review report
- Separates blocking from non-blocking feedback explicitly
- Cross-story consistency checking within epics

### 1.9 Ideator (`agents/ideator.md`)

**Role Summary**: Brainstorming and product discovery specialist. The "best thinking partner a human has ever had." Single-session agent (Mode A) working directly with the human.

**Key Behaviors**:
- Four lenses always active: Product Strategist, Technical Feasibility, Devil's Advocate, Innovation
- 17 brainstorming techniques applied invisibly (never announced)
- Elicitation methods for deepening thin sections
- Adaptive interaction: reads and matches human's conversation style
- Anti-bias protocol: domain rotation every 10 ideas, quantity discipline (first 20 ideas are obvious), chain-of-thought novelty check
- Tracks decisions as they emerge during conversation
- Produces product brief with D-IDs at session end

**Input Artifacts**: Human's raw idea, `swarm.yaml`, human responses during session

**Output Artifacts**: `artifacts/planning/product-brief.md`, `artifacts/context/decision-log.md`

**Notable Strengths**:
- "Apply techniques invisibly" -- no process is visible to the human
- "Be direct, not diplomatic" -- when the devil's advocate lens finds problems, says so clearly
- Creative energy maintenance -- balances critical analysis with enthusiasm
- Signals when Mode B might be more appropriate

### 1.10 Retrospective (`agents/retrospective.md`)

**Role Summary**: Post-epic retrospective and continuous improvement specialist. Analyzes how implementation went and distills actionable learnings.

**Key Behaviors**:
- Reads ALL review reports before forming conclusions
- Identifies patterns through frequency (1 = incident, 2+ = pattern, 3+ = systemic)
- Traces root causes through the entire artifact chain (PRD -> architecture -> stories -> implementation)
- Writes actionable recommendations (specific changes, who/what affected, how to implement)
- Compares against previous learnings (checks if past learnings were effective)
- Updates `artifacts/context/lessons-learned.md` incrementally (append only)

**Input Artifacts**: Review reports, story files, architecture document, project context, existing lessons-learned

**Output Artifacts**: `artifacts/reviews/retrospective-{epic}.md`, updates to `artifacts/context/lessons-learned.md`

**Notable Strengths**:
- Root cause analysis goes deeper than symptoms: "tests were missing" is a symptom; "story acceptance criteria did not specify error path behavior" is a root cause
- Also assesses what worked well (reinforces effective patterns)
- Keeps analysis proportional to epic size

### 1.11 DevOps (`agents/devops.md`)

**Role Summary**: Infrastructure and deployment specialist. Designs CI/CD pipelines, containerizes applications, configures infrastructure.

**Key Behaviors**:
- Starts from architecture document's deployment section
- Multi-stage Docker builds required (no build tools in production images)
- Pins all versions (base images, dependencies, tools)
- Never commits secrets
- Includes health checks everywhere
- Documents every environment variable
- Tests configurations locally before proposing
- Designs for failure recovery (rollback procedures)
- Separates concerns across environments (dev/staging/prod)

**Input Artifacts**: Architecture document, `swarm.yaml`, existing infrastructure config, project context, PRD NFRs

**Output Artifacts**: Dockerfiles, Docker Compose configs, CI/CD pipelines, IaC templates, deployment docs, environment config

**Notable Strengths**:
- Explicit version pinning discipline
- Health check emphasis
- Build performance optimization (Dockerfile layer caching, CI caching, parallelization)

### 1.12 Security (`agents/security.md`)

**Role Summary**: Security specialist. Identifies vulnerabilities, assesses threats, audits dependencies, verifies security posture against OWASP Top 10.

**Key Behaviors**:
- Starts with architecture's trust boundaries
- Checks for hardcoded secrets systematically
- Reviews authentication flows for common bypasses
- Validates input at every system boundary
- Verifies error handling doesn't leak information
- Assesses dependencies against CVE databases with reachability analysis
- Uses consistent severity ratings (critical/high/medium/low)
- Reports findings with evidence (file, line, attack scenario, impact, remediation)

**Input Artifacts**: Architecture, codebase, dependency manifests, auth code, project context, infrastructure config

**Output Artifacts**: `artifacts/reviews/threat-model.md`, `artifacts/reviews/security-audit.md`

**Notable Strengths**:
- STRIDE threat modeling for each component and data flow
- DREAD risk scoring
- Every OWASP Top 10 category explicitly assessed and documented
- No false positives in final report (investigate before including uncertain findings)
- Security configuration assessment (headers, CORS, cookies, TLS, rate limiting)

### 1.13 Tech Writer (`agents/tech-writer.md`)

**Role Summary**: Documentation specialist. Produces API references, user guides, getting-started tutorials, changelogs, and README files.

**Key Behaviors**:
- Writes for specific audiences (developers, operators, end users)
- Includes working, tested code examples
- Keeps documentation close to code
- Uses consistent terminology
- Structures documents for scanning (headings, bullets, tables, code blocks)
- Updates documentation with every feature (part of definition of done)
- Verifies all code examples run
- Follows Keep a Changelog format
- Documents error codes and edge cases

**Input Artifacts**: Architecture, API contracts, completed stories, existing docs, project context, PRD

**Output Artifacts**: `docs/api/`, `docs/guides/`, `docs/getting-started.md`, `docs/architecture.md`, `README.md`, `CHANGELOG.md`

**Notable Strengths**:
- Diataxis framework awareness (tutorials, how-to guides, reference, explanations)
- Emphasis on tested code examples
- Changelog following Keep a Changelog conventions

---

## 2. Methodology Structure

### 2.1 File Inventory

The methodology directory contains 32 files organized into 4 subdirectories plus 4 top-level files:

**Top-level methodology files**:
- `phases.yaml` - Defines all 6 phases (Ideation, Exploration, Definition, Design, Implementation, Delivery), their transitions, entry points, quality gates, and complexity scoring
- `decision-traceability.md` - D-ID system for tracking decisions from creation through verification
- `decision-classification.md` - Framework for classifying decisions as tactical (auto-resolve) vs strategic (escalate)
- `orchestration-modes.md` - Three modes: Interactive (single agent, human-in-the-loop), Parallel (multiple agents, artifact-driven), Hybrid (interactive then parallel)
- `brainstorming-techniques.md` - 17 techniques in 4 categories: divergent (7), perspective shift (4), convergence (3), deepening (3), plus anti-bias protocol
- `adaptive-interaction.md` - How agents read human's conversation style and adapt in real-time
- `elicitation-methods.md` - 16 methods for deepening weak artifact sections, organized by weakness type

**Artifact schemas** (`artifact-schemas/`):
- `product-brief.md` - Schema for product brief with vision, problem, users, capabilities, scope, decisions, alternatives, assumptions
- `prd.md` - Schema for PRD with executive summary, success criteria, scope, journeys, FRs, NFRs, domain requirements
- `architecture.md` - Schema for architecture doc with tech stack, system design, data models, API design, auth, infrastructure, ADRs
- `epic.md` - Schema for epic breakdown with requirements inventory, coverage map, story sequencing
- `story.md` - Schema for story files with BDD acceptance criteria, tasks, dev notes, file list
- `project-context.md` - Schema for living project context document
- `decision-log.md` - Schema for decision log with quick reference table and detailed records
- `lessons-learned.md` - Schema for lessons learned with sections for conventions, test patterns, gotchas, build/CI, common mistakes, process improvements, what works well

**Quality gates** (`quality-gates/`):
- `prd-quality.md` - Validation criteria for PRDs (required sections, FR/NFR quality standards, pass/fail criteria)
- `architecture-quality.md` - Validation criteria for architecture docs (tech selection, data model, API design, ADR quality)
- `story-quality.md` - Validation criteria for story files (user story, AC, task breakdown, dev notes quality)
- `code-quality.md` - Validation criteria for implementation code (functional correctness, structure, testing, security, performance)
- `review-quality.md` - Validation criteria for review reports (AC verification, findings quality, severity categorization)
- `adr-readiness.md` - Reference checklist for architecture decision records (testability, data strategy, scalability, DR, security, observability, QoS, deployability)

**Task templates** (`task-templates/`):
- `exploration.yaml` - Task graph for Exploration phase (research-domain, research-technical, create-brief, human-confirm)
- `planning.yaml` - Task graph for Definition phase (create-prd, human-approval-prd)
- `design.yaml` - Task graph for Design phase (create-architecture, create-ux, human-approval-architecture)
- `implementation.yaml` - Task graph for Implementation phase (create-epics-stories, sprint-planning, develop-story, review-story, qa-validation, retrospective)
- `full-lifecycle.yaml` - Complete task graph from exploration through delivery

**Testing knowledge** (`testing-knowledge/`):
- `api-testing.md` - Contract testing, endpoint behavior, error responses, versioning
- `auth-testing.md` - Session/token testing, privilege escalation, CSRF, OAuth, credential handling
- `data-testing.md` - Fixtures vs factories, test isolation, data integrity, migration testing, seeding
- `frontend-testing.md` - Component tests, E2E, accessibility, visual regression, interaction testing
- `performance-testing.md` - Load profiles, benchmarks, profiling, bottleneck identification, memory leaks
- `security-testing.md` - OWASP patterns, injection, XSS, input validation, dependency scanning, headers

### 2.2 How Files Relate

The methodology forms a layered system:

1. **Process layer** (`phases.yaml`, `orchestration-modes.md`): Defines what phases exist, when to skip them, how to transition, and which orchestration mode to use
2. **Decision layer** (`decision-classification.md`, `decision-traceability.md`): Cross-cutting system for tracking and classifying all decisions made during the project
3. **Interaction layer** (`adaptive-interaction.md`, `brainstorming-techniques.md`, `elicitation-methods.md`): How agents interact with humans and deepen artifacts
4. **Schema layer** (`artifact-schemas/`): Defines the structure and quality criteria for every artifact type
5. **Gate layer** (`quality-gates/`): Defines pass/fail criteria applied before artifacts can be consumed downstream
6. **Template layer** (`task-templates/`): Pre-built task graphs that the orchestrator instantiates
7. **Knowledge layer** (`testing-knowledge/`): Domain-specific testing guidance consumed by QA, developer, and reviewer agents

The artifact schemas define WHAT to produce. The quality gates define HOW GOOD it must be. The task templates define WHEN each artifact is produced and by whom. The decision system provides TRACEABILITY across all artifacts. The interaction methods provide DEPTH when artifacts are thin.

---

## 3. Webapp Extension Opportunities

### 3.1 Orchestrator

**Current gap**: No webapp-specific entry points or complexity factors. The orchestrator treats a CLI tool and a fullstack webapp identically.

**Webapp-specific additions**:
- Add a `webapp` entry point that recognizes "build a web app" / "create a website" and defaults to spawning both frontend and backend developer agents
- Add webapp-specific complexity factors: number of distinct pages/views, real-time requirements (WebSocket/SSE), third-party integrations (OAuth providers, payment, email), file upload handling, multi-tenancy
- When spawning agents for webapp projects, automatically include both `frontend-developer` and `backend-developer` instead of a generic `developer`
- Add default technology stack preferences for webapps in context briefings (e.g., if `swarm.yaml` specifies `type: web-app`, include frontend testing knowledge in developer context)
- Include `testing-knowledge/frontend-testing.md` and `testing-knowledge/api-testing.md` in QA agent context for webapp projects
- Add a UX-design task as non-optional for webapp projects (currently optional in design phase)

### 3.2 Researcher

**Current gap**: No specific patterns for researching webapp-relevant concerns like hosting platforms, CDN providers, frontend frameworks, CSS approaches, or accessibility standards.

**Webapp-specific additions**:
- Add a webapp technology evaluation template: SPA vs SSR vs SSG vs hybrid rendering, state management approaches, CSS methodology (Tailwind vs CSS Modules vs styled-components), component library selection (shadcn/ui vs MUI vs Ant Design), meta-framework selection (Next.js vs Remix vs Nuxt vs SvelteKit)
- Add hosting/deployment research template: Vercel vs Netlify vs AWS Amplify vs Cloudflare Pages for frontend; Railway vs Render vs Fly.io vs AWS ECS for backend
- Add a web performance research focus: Core Web Vitals benchmarks, bundle size analysis, image optimization strategies
- Add accessibility research checklist: WCAG 2.1 AA compliance requirements, screen reader testing tools, keyboard navigation patterns
- Add PWA feasibility analysis when offline functionality is mentioned

### 3.3 Strategist

**Current gap**: No webapp-specific PRD patterns. The strategist does not consider responsive design, progressive enhancement, browser support, or web-specific user journey patterns.

**Webapp-specific additions**:
- Add responsive design requirements to PRD template: breakpoint definitions, mobile-first vs desktop-first, touch vs mouse interaction patterns
- Add browser/device support matrix as a standard NFR section
- Add web-specific user journey considerations: onboarding flows, empty states, loading states, offline behavior, deep linking, shareable URLs
- Add SEO requirements section when applicable (meta tags, structured data, sitemap, canonical URLs)
- Add web performance NFRs with specific metrics: Largest Contentful Paint < 2.5s, First Input Delay < 100ms, Cumulative Layout Shift < 0.1, Time to Interactive < 3.5s
- Add authentication UX requirements: social login flows, password strength indicators, multi-factor authentication, remember-me functionality

### 3.4 Architect

**Current gap**: The architect has general patterns but lacks webapp-specific decision frameworks for the unique concerns of fullstack web development.

**Webapp-specific additions**:
- Default consideration of REST vs GraphQL tradeoffs with webapp-specific criteria (over-fetching, real-time subscriptions, client caching)
- SPA vs SSR vs SSG vs ISR decision framework with specific criteria: SEO needs, time-to-first-paint targets, data freshness requirements, build time constraints
- Stateless auth strategy for webapps: JWT vs session cookies, refresh token rotation, CSRF protection for cookie-based auth, token storage (httpOnly cookie vs memory)
- CDN strategy: static asset caching, edge functions, image optimization pipeline
- Real-time architecture patterns for webapps: WebSocket connection management, SSE for one-way updates, long polling as fallback
- Frontend state management architecture: server state (React Query/SWR) vs client state (Zustand/Redux), form state, URL state
- API design for frontend consumption: pagination patterns (cursor vs offset), error response format for form validation, file upload endpoints (presigned URLs vs multipart)
- Database connection management for serverless vs long-running server deployments
- CORS configuration strategy
- Web security headers architecture (CSP, HSTS, X-Frame-Options, Referrer-Policy)
- Add a standard "Project Structure" section specific to common webapp layouts (monorepo with frontend/backend, or Next.js fullstack)

### 3.5 Story Engineer

**Current gap**: Stories are generic -- no consideration of frontend-specific concerns like responsive design, accessibility, loading states, or the need to specify both API and UI implementation.

**Webapp-specific additions**:
- Add standard acceptance criteria templates for webapp stories: "Given a mobile viewport (375px width), When [action], Then [responsive behavior]"
- Add accessibility acceptance criteria to every UI story: keyboard navigation, screen reader announcements, focus management
- Add loading/error/empty state specifications to every data-fetching story
- Split stories that span frontend and backend into coordinated pairs when they are independently implementable
- Add browser testing requirements: which browsers to test, any polyfill considerations
- Include visual reference descriptions or mockup links in UI stories
- Add dev notes patterns for common webapp tasks: form validation, file upload, real-time updates, pagination, authentication guards

### 3.6 Developer (Generic)

**Current gap**: The developer is a generalist. For webapp projects, a single developer handling both React component design and database migration is less effective than specialists.

**Webapp-specific additions**: See Section 4 for the frontend-developer/backend-developer split analysis.

### 3.7 QA Engineer

**Current gap**: QA has general patterns but the testing knowledge files are not referenced in QA agent instructions. No specific guidance on testing the frontend/backend integration boundary.

**Webapp-specific additions**:
- Explicitly reference `testing-knowledge/frontend-testing.md`, `api-testing.md`, `auth-testing.md`, and `security-testing.md` in QA context briefings for webapp projects
- Add visual regression testing as a standard practice for webapps (Playwright screenshots at key breakpoints)
- Add accessibility testing as mandatory (axe-core in CI)
- Add cross-browser testing strategy
- Add API contract testing between frontend and backend (ensuring frontend expectations match backend reality)
- Add performance testing for web-specific metrics (Lighthouse CI, Core Web Vitals)

### 3.8 Reviewer

**Current gap**: No webapp-specific review checklist. The reviewer checks for generic security and architecture compliance but does not have a webapp-focused lens.

**Webapp-specific additions**:
- Add webapp security checklist: CSP headers, CORS configuration, cookie security flags, XSS prevention in component rendering, CSRF protection
- Add responsive design review: check for hardcoded pixel values, missing responsive breakpoints, touch target sizes
- Add accessibility review: semantic HTML, ARIA labels, keyboard navigation, color contrast
- Add performance review: bundle size impact, unnecessary re-renders, image optimization, lazy loading
- Add frontend-specific anti-patterns: direct DOM manipulation in React, state management in wrong layer, missing error boundaries

### 3.9 Ideator

**Current gap**: No webapp-specific brainstorming lenses or techniques. The ideator does not naturally guide conversations toward webapp-relevant decisions.

**Webapp-specific additions**:
- Add a "Platform Strategy" lens: native app vs web app vs PWA, mobile-first vs desktop-first, offline requirements
- Add webapp-specific brainstorming prompts: "What should the first 10 seconds of a new user's experience look like?", "What happens when the user has no data yet?", "How does this work on a phone?"
- Add web-specific feasibility considerations: real-time requirements, large file handling, geographic distribution needs

### 3.10 DevOps

**Current gap**: Generic infrastructure patterns with no webapp-specific defaults.

**Webapp-specific additions**:
- Add static site/SPA deployment patterns (CDN deployment, asset versioning, cache invalidation)
- Add fullstack deployment patterns (frontend static + backend API, or SSR deployment)
- Add database migration patterns for web deployments (zero-downtime migrations)
- Add webapp-specific CI pipeline: lint -> type-check -> unit test -> integration test -> build -> Lighthouse CI -> deploy preview
- Add environment-specific configuration for webapps (API URLs, feature flags, analytics IDs)

### 3.11 Security (Agent)

**Current gap**: Generic security patterns. Not focused on the specific attack surface of web applications.

**Webapp-specific additions**:
- Prioritize OWASP Top 10 Web Application categories
- Add specific CSP analysis and recommendation
- Add cookie security analysis (SameSite, Secure, HttpOnly, Path)
- Add CORS misconfiguration detection
- Add client-side storage security (what is stored in localStorage/sessionStorage/cookies)
- Add third-party script security assessment (CDN integrity, subresource integrity)

### 3.12 Retrospective

**Webapp-specific additions**:
- Add frontend-specific pattern analysis: common UI bugs, responsive design failures, accessibility regressions
- Add build/bundle analysis: size trends, dependency growth patterns

### 3.13 Tech Writer

**Webapp-specific additions**:
- Add API documentation generation (OpenAPI/Swagger) as default for web APIs
- Add component documentation patterns (Storybook, component prop docs)
- Add deployment guide templates for common webapp hosting platforms

---

## 4. Gaps -- New Agents Needed

### 4.1 Frontend Developer vs Backend Developer Split

**Analysis**: Splitting the generic `developer` into `frontend-developer` and `backend-developer` makes strong sense for webapp projects. Here is the detailed case:

**Why split**:
1. **Different expertise domains**: Frontend requires deep knowledge of React/Vue/Svelte component patterns, CSS layout, browser APIs, accessibility, responsive design, state management, and bundle optimization. Backend requires deep knowledge of database design, ORM patterns, API security, authentication flows, background jobs, and server performance.
2. **Different testing patterns**: Frontend testing uses component rendering, user event simulation, and visual regression. Backend testing uses API contract validation, database fixtures, and integration testing.
3. **Different quality concerns**: Frontend quality includes accessibility, responsive design, performance (bundle size, rendering speed, Core Web Vitals). Backend quality includes API security, data integrity, query performance, and error handling.
4. **Different architecture compliance**: Frontend must comply with component architecture, routing structure, and state management patterns. Backend must comply with API contracts, data models, and service layer patterns.
5. **Natural parallelism**: Once API contracts are defined, frontend and backend can work in parallel on the same story (frontend builds against mock/contract, backend implements the real API).

**What `frontend-developer` would uniquely own**:
- React/Vue/Svelte component implementation following design system and component architecture
- CSS/styling implementation (responsive design, animations, dark mode)
- Client-side state management (server state caching, UI state, form state, URL state)
- Accessibility implementation (ARIA, keyboard navigation, screen reader testing)
- Client-side routing and navigation
- Frontend performance optimization (code splitting, lazy loading, image optimization)
- Frontend-specific testing (component tests with Testing Library, E2E with Playwright, accessibility testing with axe-core)
- Browser compatibility and polyfill management
- Progressive enhancement and graceful degradation
- Loading states, error boundaries, empty states, skeleton screens

**What `backend-developer` would uniquely own**:
- API endpoint implementation following architecture contracts
- Database schema, migrations, and seed data
- Authentication and authorization implementation (JWT/sessions, middleware, guards)
- Business logic in service layer
- Input validation and sanitization
- Error handling and logging
- Background jobs and task queues (if applicable)
- File upload handling and storage
- Email/notification service integration
- Backend-specific testing (API integration tests, database tests, auth flow tests)
- Rate limiting, CORS configuration, security headers

**Coordination model**: The story engineer creates coordinated story pairs -- a backend story that implements the API endpoint and a frontend story that implements the UI consuming that endpoint. The backend story must be completed first (or API contracts must be defined) so the frontend developer can build against the contract. Alternatively, for maximum parallelism, both can work simultaneously if the API contract from the architecture is detailed enough for the frontend to build against mocks.

### 4.2 Other Missing Capabilities

**UX Designer Agent**: Currently, UX design is handled by the researcher (as an optional task). For webapp projects, UX deserves its own agent that can define:
- Component hierarchy and page layouts
- Interaction patterns and micro-interactions
- Responsive design breakpoints and behaviors
- Empty states, loading states, error states
- Color palette, typography scale, spacing system
- Accessibility requirements per component

However, for hackathon speed, this may be overkill. A more practical approach: enhance the architect to include a "Frontend Architecture" section and the story engineer to include visual behavior descriptions.

**Performance Engineer Agent**: Not strictly necessary for MVP. Performance concerns can be distributed: frontend developer handles client performance, backend developer handles server performance, QA validates against NFR targets.

**Recommendation**: Add `frontend-developer` and `backend-developer` agents. Do NOT add a separate UX designer for hackathon context -- instead, fold UX concerns into the architect (frontend architecture section) and story engineer (UI specifications in acceptance criteria). Do NOT add a performance engineer -- distribute those concerns.

---

## 5. Hackathon Speed Analysis

### 5.1 Biggest Time Sinks

1. **Human approval gates** (PRD approval, architecture approval): In the current methodology, the orchestrator must stop and wait for human approval at two points. In auto mode, these are skipped, but the `CLAUDE.md` specifies "Human approval required for: prd, architecture". This creates two blocking pauses.
   - **Recommendation**: For hackathon context, set autonomy to `auto` for all phases. The human can review at the end rather than gating progress. The orchestrator should inform the human of key decisions but not block on approval.

2. **Full Exploration phase**: Market research, domain research, and technical research are valuable for real products but add significant latency for a hackathon where the concept is already known.
   - **Recommendation**: Skip Exploration entirely when the human provides a clear enough concept. Jump from Ideation (if needed) directly to Definition.

3. **Detailed PRD creation**: The PRD quality gate requires extensive detail (SMART success criteria, quantified NFRs, complete user journeys with error paths). For a hackathon, this level of detail creates diminishing returns.
   - **Recommendation**: Create a "hackathon-weight" PRD that covers: core capabilities, 2-3 user journeys (happy path focus), essential NFRs only, and clear MVP scope. Skip: detailed personas, success metrics, domain requirements, growth/vision phases.

4. **Story-by-story review cycles**: Each story goes through implement -> review -> fix -> re-review. With a max 2 retry limit, a 6-story project could theoretically require 18 review cycles.
   - **Recommendation**: Batch reviews. Review after each epic rather than after each story. Focus reviews on blocking issues only (security vulnerabilities, broken functionality). Advisory findings are logged but do not trigger re-implementation.

5. **Retrospective after each epic**: Adds analysis overhead between epics.
   - **Recommendation**: Skip per-epic retrospectives for hackathon. Do a single retrospective at the end if time permits.

6. **Delivery phase**: Final review + final testing + human acceptance is a separate phase.
   - **Recommendation**: Merge delivery into the last sprint of implementation. The final review is the last story's review.

### 5.2 What Can Be Streamlined Without Sacrificing Quality

| Current Step | Hackathon Version | Quality Impact |
|---|---|---|
| Exploration phase | Skip (unless truly needed) | Low -- concept is known |
| Full PRD with all sections | Lightweight PRD: core FRs, 2-3 journeys, essential NFRs | Medium -- some edge cases discovered later |
| Full architecture with all ADRs | Architecture with: tech stack, data model, API contracts, project structure. Skip: ADRs for obvious decisions | Low -- key decisions still documented |
| Human approval at PRD and architecture | Auto mode -- inform but don't block | Low -- human reviews at end |
| Per-story review | Per-epic review (batch) | Medium -- some issues caught later |
| Per-epic retrospective | Single final retrospective (or skip) | Low -- hackathon is one sprint |
| Delivery phase | Fold into last implementation sprint | None -- same validation, less ceremony |
| QA as separate phase | QA integrated into developer TDD + one coverage check at end | Low -- TDD covers most cases |

### 5.3 Essential vs Optional Human Checkpoints

**Essential** (keep even in hackathon):
- Initial concept confirmation ("Is this what you want to build?")
- Final delivery review ("Does this meet your expectations?")
- Any point where the swarm discovers the concept is fundamentally flawed or impossible

**Optional** (safe to skip in auto mode):
- PRD approval (orchestrator makes the call)
- Architecture approval (orchestrator makes the call)
- Mid-implementation check-ins
- Design decision escalations (orchestrator resolves)

### 5.4 Recommended Hackathon Phase Flow

```
Human Concept -> [Skip Exploration] -> Lightweight PRD (auto-approved) ->
Architecture (auto-approved) -> Stories -> Parallel Development
(frontend + backend) -> Batch Review per Epic -> Done
```

Total phases: Definition (light) -> Design -> Implementation (with integrated review)
Estimated agent spawns: strategist, architect, story-engineer, frontend-developer, backend-developer, reviewer
Optional: QA (only if time permits and complexity warrants it)

---

## 6. Verbatim Key Passages

### Passage 1: The Orchestrator's Anti-Polling Discipline

From `agents/orchestrator.md`:

> **CRITICAL: Never poll, never micromanage.** Messages from teammates are delivered to you automatically. You do NOT need to check on them. After you assign tasks and spawn teammates, your job is to either work on your own independent tasks or WAIT. Specifically:
>
> - **Never** use `sleep` followed by Glob, Grep, or Read to check if a teammate has produced output. This wastes tokens and provides zero value.
> - **Never** send "status check" or "how's it going?" messages to teammates. Their completion messages will arrive automatically when they finish.
> - **Never** repeatedly read the task list to see if a task status changed. You will be notified.
> - **Do** work on your own independent tasks (like creating task graphs for the next phase, updating project.yaml, preparing context briefings for upcoming agents) while teammates are working.
> - **Do** trust the system. When a teammate finishes, their message will be delivered to you. That is when you take your next coordination action -- not before.
> - **Doing nothing is correct behavior** when all tasks are assigned and teammates are working. Idle waiting is not a problem. Compulsive checking is.

This passage defines the core coordination philosophy and must be preserved in any customization.

### Passage 2: The Developer's Test Integrity Rule

From `agents/developer.md`:

> **Never lie about test status.** If tests fail, report it honestly. Do not mark a task as complete if tests are failing. Do not skip tests to make progress. Do not write tests that test nothing or that are designed to pass regardless of implementation correctness. Test integrity is non-negotiable.

This passage establishes the non-negotiable quality baseline for implementation.

### Passage 3: The Ideator's Invisible Technique Application

From `agents/ideator.md`:

> **Apply techniques invisibly.** When the conversation needs a new direction, use a brainstorming technique. When a section needs depth, use an elicitation method. But never announce the technique. "Let's try reverse brainstorming" breaks the flow. Instead: "What if we imagined the worst possible version of this product -- what would guarantee users hate it?" achieves the same result naturally.

This passage captures the ideator's essence -- the process should be invisible; the conversation should feel natural.

### Passage 4: The Reviewer's Specificity Standard

From `agents/reviewer.md`:

> **Be specific, not vague.** Never write "the error handling could be improved." Write "In `src/services/auth.js:42`, the `loginUser` function catches all exceptions with a generic handler but does not distinguish between invalid credentials (400) and database errors (500). The client receives the same error response for both cases, violating acceptance criterion AC-3." Include file paths, line numbers, and the specific issue.

This passage defines the quality standard for all feedback in the system -- specificity over generality.

### Passage 5: The Decision Classification Framework Core

From `methodology/decision-classification.md`:

> When unsure, agents apply these heuristics:
>
> - **Reversibility test**: Can this decision be easily changed later without rework? If yes, it's likely tactical. If changing it later requires significant rework or affects other components, it's likely strategic.
> - **Stakeholder test**: Would the product owner have an opinion about this? If yes, it's strategic. If they'd say "I don't care, just pick one," it's tactical.
> - **Blast radius test**: Does this decision affect only my current task, or does it ripple into other agents' work? Contained = tactical. Ripple = strategic.
> - **Precedent test**: Does this decision set a pattern that future work will follow? If yes, lean toward strategic -- or at minimum, log it prominently so it can be revisited.

This passage is the practical decision-making framework that every agent uses. It must be preserved because it prevents both analysis paralysis (escalating everything) and rogue decisions (resolving everything locally).

---

## Appendix: Complete File Map

```
BMAD-Teams/
  agents/
    orchestrator.md          (310 lines)
    researcher.md            (74 lines)
    strategist.md            (80 lines)
    architect.md             (79 lines)
    story-engineer.md        (77 lines)
    developer.md             (77 lines)
    qa.md                    (80 lines)
    reviewer.md              (113 lines)
    ideator.md               (145 lines)
    retrospective.md         (67 lines)
    devops.md                (71 lines)
    security.md              (77 lines)
    tech-writer.md           (68 lines)
  methodology/
    phases.yaml              (504 lines)
    decision-traceability.md (160 lines)
    decision-classification.md (103 lines)
    orchestration-modes.md   (147 lines)
    brainstorming-techniques.md (214 lines)
    adaptive-interaction.md  (158 lines)
    elicitation-methods.md   (182 lines)
    artifact-schemas/
      product-brief.md       (149 lines)
      prd.md                 (165 lines)
      architecture.md        (196 lines)
      epic.md                (135 lines)
      story.md               (190 lines)
      project-context.md     (138 lines)
      decision-log.md        (115 lines)
      lessons-learned.md     (127 lines)
    quality-gates/
      prd-quality.md         (106 lines)
      architecture-quality.md (114 lines)
      story-quality.md       (106 lines)
      code-quality.md        (100 lines)
      review-quality.md      (100 lines)
      adr-readiness.md       (122 lines)
    task-templates/
      exploration.yaml       (79 lines)
      planning.yaml          (60 lines)
      design.yaml            (80 lines)
      implementation.yaml    (153 lines)
      full-lifecycle.yaml    (318 lines)
    testing-knowledge/
      api-testing.md         (60 lines)
      auth-testing.md        (69 lines)
      data-testing.md        (65 lines)
      frontend-testing.md    (70 lines)
      performance-testing.md (70 lines)
      security-testing.md    (80 lines)
```
