---

description: "Task list template for feature implementation"
---

# Tasks: [FEATURE NAME]

**Input**: Design documents from `/specs/[###-feature-name]/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: Automated tests are MANDATORY for gameplay-affecting changes. Include unit, integration, or scene tests as defined by spec.md.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Godot project**: `scripts/`, `scenes/`, `assets/`, `tests/` at repository root
- **Script types**: shared logic in `scripts/`, scene-specific logic adjacent to feature scenes
- **Tests**: `tests/unit/`, `tests/integration/`, `tests/scene/`
- Paths shown below are examples - adjust based on plan.md structure

<!-- 
  ============================================================================
  IMPORTANT: The tasks below are SAMPLE TASKS for illustration purposes only.
  
  The /speckit.tasks command MUST replace these with actual tasks based on:
  - User stories from spec.md (with their priorities P1, P2, P3...)
  - Feature requirements from plan.md
  - Entities from data-model.md
  - Endpoints from contracts/
  
  Tasks MUST be organized by user story so each story can be:
  - Implemented independently
  - Tested independently
  - Delivered as an MVP increment
  
  DO NOT keep these sample tasks in the generated tasks.md file.
  ============================================================================
-->

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create project structure per implementation plan
- [ ] T002 Initialize [language] project with [framework] dependencies
- [ ] T003 [P] Configure linting and formatting tools

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

Examples of foundational tasks (adjust based on your project):

- [ ] T004 Setup database schema and migrations framework
- [ ] T005 [P] Implement authentication/authorization framework
- [ ] T006 [P] Setup API routing and middleware structure
- [ ] T007 Create base models/entities that all stories depend on
- [ ] T008 Configure error handling and logging infrastructure
- [ ] T009 Setup environment configuration management

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - [Title] (Priority: P1) 🎯 MVP

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 1 (MANDATORY) ✅

> **NOTE: Define tests first and verify they fail before implementation when feasible**

- [ ] T010 [P] [US1] Unit test for [logic/system] in tests/unit/test_[name].gd
- [ ] T011 [P] [US1] Integration or scene test for [user journey] in tests/integration/test_[name].gd

### Implementation for User Story 1

- [ ] T012 [P] [US1] Create shared data/resource script in scripts/globals/[entity1].gd
- [ ] T013 [P] [US1] Create feature logic script in scripts/[feature]/[entity2].gd
- [ ] T014 [US1] Implement gameplay service/state logic in scripts/[feature]/[service].gd (depends on T012, T013)
- [ ] T015 [US1] Implement scene behavior in scenes/[location]/[feature].tscn + companion script
- [ ] T016 [US1] Add validation and error handling
- [ ] T017 [US1] Update script/scene self-documentation for user story 1 changes

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - [Title] (Priority: P2)

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 2 (MANDATORY) ✅

- [ ] T018 [P] [US2] Unit test for [logic/system] in tests/unit/test_[name].gd
- [ ] T019 [P] [US2] Integration or scene test for [user journey] in tests/integration/test_[name].gd

### Implementation for User Story 2

- [ ] T020 [P] [US2] Create shared data/resource script in scripts/globals/[entity].gd
- [ ] T021 [US2] Implement gameplay service/state logic in scripts/[feature]/[service].gd
- [ ] T022 [US2] Implement scene behavior in scenes/[location]/[feature].tscn + companion script
- [ ] T023 [US2] Integrate with User Story 1 components (if needed)

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - [Title] (Priority: P3)

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 3 (MANDATORY) ✅

- [ ] T024 [P] [US3] Unit test for [logic/system] in tests/unit/test_[name].gd
- [ ] T025 [P] [US3] Integration or scene test for [user journey] in tests/integration/test_[name].gd

### Implementation for User Story 3

- [ ] T026 [P] [US3] Create shared data/resource script in scripts/globals/[entity].gd
- [ ] T027 [US3] Implement gameplay service/state logic in scripts/[feature]/[service].gd
- [ ] T028 [US3] Implement scene behavior in scenes/[location]/[feature].tscn + companion script

**Checkpoint**: All user stories should now be independently functional

---

[Add more user story phases as needed, following the same pattern]

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] TXXX [P] Documentation and self-documentation updates in scripts/scenes and docs/
- [ ] TXXX Code cleanup and refactoring
- [ ] TXXX Performance profiling and optimization across all stories
- [ ] TXXX [P] Additional deterministic regression tests in tests/
- [ ] TXXX Security hardening
- [ ] TXXX Run quickstart.md validation

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - May integrate with US1 but should be independently testable
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - May integrate with US1/US2 but should be independently testable

### Within Each User Story

- Tests MUST be defined and validated against expected failure before implementation when feasible
- Models before services
- Services before endpoints
- Core implementation before integration
- Self-documentation updates and profiling notes before story closure

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- All tests for a user story marked [P] can run in parallel
- Models within a story marked [P] can run in parallel
- Different user stories can be worked on in parallel by different team members

---

## Parallel Example: User Story 1

```bash
# Launch all tests for User Story 1 together:
Task: "Unit test for [logic/system] in tests/unit/test_[name].gd"
Task: "Integration/scene test for [user journey] in tests/integration/test_[name].gd"

# Launch all models for User Story 1 together:
Task: "Create shared data/resource script in scripts/globals/[entity1].gd"
Task: "Create feature logic script in scripts/[feature]/[entity2].gd"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test User Story 1 independently
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Add User Story 3 → Test independently → Deploy/Demo
5. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1
   - Developer B: User Story 2
   - Developer C: User Story 3
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Verify tests fail before implementing
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence
