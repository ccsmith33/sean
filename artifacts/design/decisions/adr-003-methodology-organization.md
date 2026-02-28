# ADR-003: Methodology File Organization

**Status**: Accepted
**Date**: 2026-02-23
**D-IDs**: References D-011, D-012, D-013

## Context

The PRD requires three new methodology files for webapp support (D-011, D-012, D-013). We need to determine where they go and how they relate to the existing BMAD-Teams methodology files.

## Options Considered

### Option 1: Place in `methodology/webapp/` subdirectory

Creates a clear namespace for webapp-specific methodology that does not interfere with the base BMAD methodology files.

### Option 2: Place in the root `methodology/` directory alongside existing files

Simpler path structure but mixes webapp-specific files with base methodology, making it harder to distinguish.

### Option 3: Place in `.claude/rules/` as project-specific rules

Would make them auto-loaded but removes them from the methodology directory where agents expect to find methodology files.

## Decision

**Option 1** -- Place in `methodology/webapp/`.

This creates a clean separation between the base BMAD-Teams methodology (which is not modified) and the webapp-specific additions. Agents reference these files by their full path (`methodology/webapp/stack-selection.md`). The base methodology files in `methodology/` remain unchanged, consistent with the principle that webapp knowledge is additive (D-003).

## Consequences

- Base BMAD methodology is untouched
- Webapp methodology files are clearly namespaced
- New methodology directories can be created for other project types in the future (e.g., `methodology/cli/`, `methodology/mobile/`)
- Agents must use the full path when referencing webapp methodology files
