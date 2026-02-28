# ADR-001: Agent File Structure Convention

**Status**: Accepted
**Date**: 2026-02-23
**D-IDs**: References D-003

## Context

We need to add webapp-specific knowledge to 12 existing BMAD-Teams agent files while preserving the original content unchanged. The PRD requires that diffs show only additions (NFR-03) and that all files follow the same structural format (NFR-04).

## Options Considered

### Option 1: Append a single `## Webapp Domain Knowledge` section at the end of each file

Simple, consistent, easy to diff. All original content preserved in order. New content clearly separated.

### Option 2: Insert webapp content inline within each existing section

More contextually placed but harder to review, breaks NFR-03 (would modify existing sections), and risks disrupting the flow of original content.

### Option 3: Use a separate supplemental file per agent and reference it

Would maintain clean original files but violates NFR-01 (agent file self-containment) since agents would need external files to function.

## Decision

**Option 1** -- Append a `## Webapp Domain Knowledge` section at the end of each file.

The orchestrator is the only exception: it requires modifications to two existing sections (Agent Team table and Entry Point Routing) because these are routing structures that must include the new agents to function correctly. All other content within the orchestrator is preserved verbatim.

## Consequences

- Diffs are clean and reviewable (additions only, concentrated at file end)
- Each agent file remains self-contained
- The webapp section is easy to locate in any agent file
- Orchestrator requires careful review of the two modified sections
