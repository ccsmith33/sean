# ADR-002: Developer Split Implementation Approach

**Status**: Accepted
**Date**: 2026-02-23
**D-IDs**: References D-001, D-002

## Context

The PRD requires replacing the generic `developer` agent with `frontend-developer` and `backend-developer` for webapp projects (D-001). We need to determine how these new agents are structured relative to the original developer agent.

## Options Considered

### Option 1: Create two entirely new agent files, each based on the original developer but specialized

Each file starts from the developer agent's structure and replaces generic content with specialized content. The original developer agent is not included in the webapp swarm.

### Option 2: Copy the original developer file twice and append specialization sections

Same approach as other agents -- copy + append. But this would leave generic developer instructions that could conflict with the specialized boundary rules.

### Option 3: Create two new files from scratch with the same section structure as the original developer

Same structural format (Role, Expertise, Inputs, Outputs, Quality Criteria, Behavioral Rules) but with content written specifically for frontend and backend contexts.

## Decision

**Option 3** -- Create two new agent files from scratch with the same section structure.

The frontend-developer and backend-developer have fundamentally different ownership boundaries, testing approaches, and quality criteria compared to the generic developer. Appending specialization to generic instructions would create contradictions (e.g., the generic developer's instructions to "write code to the project's source directory" conflicts with the frontend-developer's restriction to browser-side code only). Fresh files with the same structure maintain format consistency (NFR-04) while providing clear, non-contradictory instructions.

## Consequences

- No confusion from generic developer instructions that conflict with specialization
- Clear ownership boundaries enforced from the top of each file
- The generic `developer` agent is not included in the webapp swarm's agent roster
- Both new files follow the original developer's section order: Role, Expertise, Inputs, Outputs, Quality Criteria, Behavioral Rules
