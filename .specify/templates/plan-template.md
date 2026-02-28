# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]
**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: [e.g., GDScript (Godot 4.x) or NEEDS CLARIFICATION]  
**Primary Dependencies**: [e.g., Godot built-ins, addons/plugins or NEEDS CLARIFICATION]  
**Storage**: [if applicable, e.g., PostgreSQL, CoreData, files or N/A]  
**Testing**: [e.g., GUT/WAT + scene/integration tests or NEEDS CLARIFICATION]  
**Target Platform**: [e.g., Linux/Windows/macOS desktop or NEEDS CLARIFICATION]
**Project Type**: [e.g., Godot game project (2D/3D) or NEEDS CLARIFICATION]  
**Performance Goals**: [domain-specific, e.g., stable 60 FPS gameplay or NEEDS CLARIFICATION]  
**Constraints**: [domain-specific, e.g., <200ms p95, <100MB memory, offline-capable or NEEDS CLARIFICATION]  
**Scale/Scope**: [domain-specific, e.g., 10k users, 1M LOC, 50 screens or NEEDS CLARIFICATION]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- [ ] **Gameplay-First Vertical Slices**: Plan maps each task group to a player-visible
  outcome and defines a smallest shippable slice.
- [ ] **Self-Documenting GDScript & Scenes**: Naming, typing, and documentation standards
  for touched scripts/scenes are listed.
- [ ] **Automated Testing & Deterministic Validation**: Automated tests are defined for
  each impacted behavior; deterministic setup is specified where randomness/time exists.
- [ ] **Data-Driven Content & Reuse Over Toil**: Reuse strategy is explicit (components,
  resources, shared data contracts) and avoids duplication.
- [ ] **Performance & Observability Budgets**: Performance risk, profiling approach, and
  acceptance budget are documented.

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```text
scripts/
├── globals/
├── state_machine/
└── [feature scripts]

scenes/
├── characters/
├── components/
├── objects/
└── [feature scenes]

tests/
├── unit/
├── integration/
└── scene/
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
