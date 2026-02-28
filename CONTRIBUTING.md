# Contributing to Farmland

Thanks for helping improve Farmland.

## Ground Rules

- Keep changes focused and small when possible.
- Respect the existing folder organization and naming style.
- Discuss larger gameplay/system changes in an issue before implementation.
- Be respectful in all collaboration.

## Development Setup

1. Install **Godot 4.6+**.
2. Fork this repository.
3. Clone your fork and open the project in Godot.
4. Use scenes under `scenes/test/` for targeted verification while developing.

## Branching and Commits

- Create a branch from `main`:
  - `feature/<short-description>`
  - `fix/<short-description>`
  - `docs/<short-description>`
- Write clear commit messages in imperative form (example: `Add watering state transition fix`).

## Code Style (GDScript)

- Follow Godot/GDScript conventions and keep formatting consistent with existing files.
- Prefer descriptive names over abbreviations.
- Keep scripts single-purpose and reusable.
- When adding systems, favor extending shared base scripts in `scripts/state_machine/` when appropriate.

## Assets and Scenes

- Place new visual assets in the matching folder under `assets/`.
- Place gameplay scenes in `scenes/` by feature/domain (characters, houses, objects, components, test).
- Keep test scenes updated when behavior changes.

## Pull Request Checklist

Before opening a pull request:

- [ ] Project opens cleanly in Godot 4.6+.
- [ ] Changed scenes/scripts run without new errors.
- [ ] Related test scene(s) in `scenes/test/` are updated or validated.
- [ ] Documentation is updated when behavior or structure changes.
- [ ] License terms are respected for any added third-party assets/code.

## Pull Request Content

Include:

- What changed
- Why it changed
- How it was tested
- Screenshots or short recordings (for visual/gameplay changes)

## Licensing Reminder

By contributing, you agree that your contribution is licensed under this repository's license in [LICENSE](LICENSE).
