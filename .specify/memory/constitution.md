<!--
Sync Impact Report
- Version change: 0.0.0-template → 1.0.0
- Modified principles:
  - Template Principle 1 → I. Gameplay-First Vertical Slices
  - Template Principle 2 → II. Self-Documenting GDScript & Scenes
  - Template Principle 3 → III. Automated Testing & Deterministic Validation (NON-NEGOTIABLE)
  - Template Principle 4 → IV. Data-Driven Content & Reuse Over Toil
  - Template Principle 5 → V. Performance & Observability Budgets
- Added sections:
  - Technical Standards
  - Workflow & Quality Gates
- Removed sections:
  - None
- Templates requiring updates:
  - ✅ updated: .specify/templates/plan-template.md
  - ✅ updated: .specify/templates/spec-template.md
  - ✅ updated: .specify/templates/tasks-template.md
  - ⚠ pending (not found): .specify/templates/commands/*.md
- Deferred items:
  - None
-->

# Farmland Constitution

## Core Principles

### I. Gameplay-First Vertical Slices
Every change MUST map to a player-visible outcome and be deliverable as a small, testable
vertical slice (input → game state → feedback). Work that does not directly support a
validated slice MUST be deferred. Rationale: delivering thin slices reduces rework,
shortens feedback loops, and limits development toil.

### II. Self-Documenting GDScript & Scenes
Gameplay scripts MUST be self-documenting: typed variables where practical, explicit
names for nodes/signals/actions, and concise doc comments on exported properties,
public methods, and non-obvious state transitions. Scene and script responsibilities
MUST remain single-purpose. Rationale: clear intent in code and scenes lowers onboarding
cost and avoids repetitive clarification work.

### III. Automated Testing & Deterministic Validation (NON-NEGOTIABLE)
Every gameplay-affecting change MUST include automated validation before merge (unit,
integration, or scene-level test). Bug fixes MUST include a regression test. Systems
with randomness or time dependence MUST provide deterministic test setup (fixed seeds,
controlled tick/step conditions). Rationale: reliable automation prevents regressions and
reduces manual verification toil.

### IV. Data-Driven Content & Reuse Over Toil
New mechanics MUST prefer reusable components, resources, and state-machine patterns over
copy-pasted logic. Shared constants, enums, and interaction contracts MUST live in
centralized script modules or resources. Rationale: data-driven reuse minimizes duplicate
maintenance and keeps content expansion predictable.

### V. Performance & Observability Budgets
Gameplay code MUST preserve smooth runtime on target hardware (default budget: stable
60 FPS during normal gameplay scenarios) and avoid unnecessary per-frame allocations in
hot paths. New systems MUST include profiler evidence or lightweight runtime diagnostics
when performance risk exists. Rationale: proactive performance discipline reduces late,
high-toil optimization cycles.

## Technical Standards

- Engine baseline MUST be Godot 4.x project conventions already in this repository.
- Source layout MUST separate reusable code under `scripts/` and scene-specific behavior
	under `scenes/` unless a documented exception is approved in the plan.
- Input actions MUST be defined centrally and consumed through shared input abstraction
	scripts when available.
- Public interfaces between systems (signals, data contracts, autoload APIs) MUST be
	explicit and versioned through named methods/typed payloads.
- Asset naming MUST be stable and descriptive to preserve discoverability and avoid
	repeated manual cleanups.

## Workflow & Quality Gates

Work MUST flow through spec → plan → tasks before implementation for non-trivial changes.
Each plan MUST include a Constitution Check with pass/fail evidence for all five core
principles. Each user story in a spec MUST define independent test criteria. Task lists
MUST include explicit tasks for automated tests, documentation updates, and profiling when
relevant.

A change is merge-ready only when:
- automated tests for impacted behavior pass locally or in CI;
- self-documentation expectations are met in modified scripts/scenes;
- profiling evidence is captured for performance-sensitive changes;
- reviewer confirms constitutional compliance in the PR checklist.

## Governance
This Constitution is the highest-priority process document for this repository. If any
other guidance conflicts, this document takes precedence.

Amendments require: (1) a documented rationale, (2) explicit impact assessment on templates
under `.specify/templates/`, and (3) maintainer approval in review. Versioning policy uses
semantic versioning:
- MAJOR for incompatible governance or principle redefinition/removal,
- MINOR for new principles/sections or materially expanded guidance,
- PATCH for clarifications and wording-only refinements.

Compliance review expectations:
- Every implementation plan and PR MUST include a Constitution Check.
- Violations MUST be recorded in the Complexity Tracking section with a time-bounded
	remediation plan.
- Governance review SHOULD occur at least once per release milestone to reduce process toil
	and keep rules practical.

**Version**: 1.0.0 | **Ratified**: 2026-02-28 | **Last Amended**: 2026-02-28
