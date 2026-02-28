# Farmland

Farmland is a 2D farming game project built with **Godot 4.6**.  
The repository currently includes core player movement/action states, reusable scene components, tilesets, and test scenes used to iterate quickly on gameplay and world-building.

## Project Goals

- Build a modular farming-game foundation that is easy to expand.
- Keep gameplay code organized around state machines and reusable components.
- Support collaboration as the project grows.

## Current Structure

- `project.godot` — project configuration and input mappings.
- `assets/` — sprites, object textures, tiles, and imported art resources.
- `scenes/` — playable and reusable scenes:
  - `characters/player/` — player scene and action states (idle, walk, chopping, tilling, watering).
  - `components/` — shared scene components (e.g., interactible component).
  - `houses/` and `objects/` — world objects and structures.
  - `test/` — test scenes for validating player, tilemap, and objects.
- `scripts/` — shared game scripts (input events, state-machine base scripts, globals).
- `Tilesets/` — Godot tile set resources.

## Requirements

- [Godot Engine 4.6+](https://godotengine.org/)

## Running the Project

1. Open Godot 4.6.
2. Import this folder as a project (or open `project.godot`).
3. Run the main scene from the editor.
4. Optional: open scenes under `scenes/test/` for focused testing.

## Input (Current)

- Movement: `WASD` and arrow keys (`walk_up`, `walk_down`, `walk_left`, `walk_right`)
- Action: left mouse button (`hit`)

## Contributing

Contributions are welcome. Please read the contribution guide before opening changes:

- [CONTRIBUTING.md](CONTRIBUTING.md)

## License

This project is licensed under a **custom Attribution-NonCommercial license**:

- Reproduction and modification are allowed.
- Credit to the original author is required.
- Commercial use is not allowed without explicit written permission from the author.

See full terms in:

- [LICENSE](LICENSE)
