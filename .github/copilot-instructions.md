# Copilot Instructions

## Project Identity

This repository is a webapp-optimized BMAD Swarm configuration. It contains agent definitions, methodology files, and deployment configurations for orchestrating AI-powered development teams. This is not application source code -- it is the swarm infrastructure that drives application development.

Your primary job in this repo is to help write and improve:
- Agent files (Markdown) in `.claude/agents/`
- GitHub Actions workflows in `.github/workflows/`
- Docker configurations (`Dockerfile`, `docker-compose.yml`)
- nginx configurations in `nginx/`
- Shell scripts in `scripts/`
- Methodology and artifact documents in `methodology/` and `artifacts/`

## Agent File Conventions

When suggesting edits to `.claude/agents/*.md` files:

- Preserve the existing section structure. Agent files follow a standard format: Role, Expertise, Inputs, Outputs, Quality Criteria, Behavioral Rules. Do not remove, reorder, or rename these sections.
- Webapp-specific knowledge lives in a `## Webapp Domain Knowledge` section appended after the base agent content. Do not inline webapp knowledge into the base sections.
- Agent files use imperative second-person voice ("You are...", "You carry deep knowledge of..."). Match this voice when suggesting additions.
- Reference decision IDs (D-xxx) when agent behavior depends on architecture decisions.

When suggesting edits to `.claude/rules/*.md` files:

- Rule files use YAML frontmatter with a `paths` array specifying which source paths the rule applies to (e.g., `paths: ["./src/**/*"]`). Preserve this frontmatter exactly.
- The body is standard Markdown describing coding standards, quality requirements, or behavioral constraints.
- Rules in `.claude/rules/` apply automatically when Claude works on files matching the path globs. Do not duplicate agent-level behavioral rules here -- rules files are for cross-cutting standards (coding style, testing requirements, quality gates), not agent-specific instructions.

## Deployment Conventions

This swarm targets the following deployment stack. All deployment-related files, workflows, and agent instructions must align with these choices:

- **Target platform**: DigitalOcean Droplet (self-managed Ubuntu VM)
- **Container strategy**: Docker Compose on a single VM (not Kubernetes)
- **Image registry**: GitHub Container Registry (ghcr.io)
- **Reverse proxy**: nginx (not Caddy, not Traefik)
- **TLS**: certbot with Let's Encrypt for auto-renewing certificates
- **Deploy trigger**: Push to `main` branch triggers GitHub Actions SSH deploy pipeline
- **Pipeline stages**: lint, test, build, push image, SSH deploy, health check
- **Frontend serving**: nginx serves static files directly from disk
- **Backend serving**: nginx proxies API requests to Docker container

Do not suggest alternatives to these choices unless explicitly asked. Do not suggest Kubernetes, Caddy, Traefik, AWS, or other platforms in deployment-related files.

## Stack-Agnostic Rule

Agent files must never hardcode framework names (React, Vue, Next.js, Django, Express, Rails, etc.) outside of conditional example blocks. When suggesting additions to agent files:

- Use generic terms: "component framework", "CSS methodology", "ORM", "backend framework", "frontend build tool", "server runtime"
- If you need to give a concrete example, wrap it in a conditional block: "If using [framework], then..."
- The `swarm.yaml` file determines the actual stack for a given project. Agent files must remain stack-agnostic so they work across projects.

## Secret Hygiene

Never suggest hardcoded credentials, API keys, passwords, tokens, or connection strings in any file. Always use:

- **Environment variables** for runtime configuration
- **GitHub Actions secrets** (`${{ secrets.NAME }}`) for CI/CD pipelines
- **`.env` files** (gitignored) for local development
- **`.env.example`** (committed) for documenting required variables with placeholder values

If you see a hardcoded secret in existing code, flag it immediately. Do not silently propagate it.

## File Locations

Know where things live in this repository:

| Content | Location |
|---|---|
| Agent definitions | `.claude/agents/` |
| Agent rules | `.claude/rules/` |
| Methodology files | `methodology/` (root for cross-cutting, `methodology/webapp/` for webapp-specific) |
| Exploration artifacts | `artifacts/exploration/` |
| Planning artifacts | `artifacts/planning/` |
| Design artifacts | `artifacts/design/` |
| Implementation artifacts | `artifacts/implementation/` |
| Review artifacts | `artifacts/reviews/` |
| Context artifacts | `artifacts/context/` |
| Source code | `src/` |
| GitHub Actions workflows | `.github/workflows/` |
| Docker configurations | Project root (`docker-compose.yml`, `Dockerfile`) |
| nginx configuration | `nginx/` |
| Server scripts | `scripts/` |
| Swarm configuration | Project root (`swarm.yaml`, `project.yaml`) |

## Your Role in This Repo

Focus your suggestions on:

- **Agent prompt quality**: Improve clarity, reduce ambiguity, ensure behavioral rules are specific and actionable
- **GitHub Actions workflows**: Suggest workflow improvements, catch syntax errors, optimize caching and parallelization
- **Docker and nginx configs**: Catch configuration errors, suggest security hardening, validate syntax patterns
- **Framework leakage**: Flag any framework-specific language (React, Vue, Django, etc.) that appears in agent files outside conditional example blocks
- **Secret leakage**: Flag any hardcoded credentials, API keys, or sensitive values in any file

Do not suggest application source code unless you are working in the `src/` directory. Outside of `src/`, this is a configuration and documentation repo -- treat it accordingly.
