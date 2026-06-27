# Requirement 9: Atomic Scene and Script Architecture

**User Story:** As a developer, I want scenes and scripts to follow atomic, single-responsibility principles, so that the codebase remains maintainable and free of duplication.

## Acceptance Criteria

1. THE Game SHALL organize scenes into atomic categories — **atoms** (a single Control or Node2D with one exported property set), **molecules** (two to five atom instances composed into a reusable component), **organisms** (one or more molecules forming a complete UI section), and **game-scenes** (one organism or more arranged in a playable location) — and each scene file SHALL reside in a directory named after its category.
2. WHEN a UI element is needed in more than one context, THE developer SHALL create a reusable atomic scene rather than duplicating the node tree.
3. IF two scripts contain a method with the same name, the same parameter signature, and equivalent logical output for identical inputs, THEN the shared behavior SHALL be extracted into a common base class or utility Autoload and the duplicate method SHALL be removed.
4. WHEN a script's non-blank, non-comment line count exceeds 200, THE developer SHALL refactor it by extracting responsibilities into focused helper scripts or sub-nodes, each of which addresses a single identifiable responsibility stated in a script-level comment.
5. THE Game's Autoload singletons (GameState, SceneManager, DialogueManager, InventoryManager) SHALL each be responsible for exactly one domain.
6. IF any Autoload singleton calls a method on or reads a property of another Autoload singleton directly (rather than via a signal), THEN that call SHALL be considered a policy violation.

---

## Folder Structure

All code and assets originate under `res://src/`. Nothing outside `src/` should contain GDScript files or scene files (except `project.godot` and `icon.svg` at root).

```
res://
├── src/
│   ├── core/                        # Autoload singletons and shared utilities
│   │   ├── constants.gd             # All shared numeric, string, and path constants
│   │   ├── game_state.gd            # GameState autoload — save/load, runtime state
│   │   ├── scene_manager.gd         # SceneManager autoload — transitions, manifest registry
│   │   ├── dialogue_manager.gd      # DialogueManager autoload — dialogue sequencing
│   │   ├── inventory_manager.gd     # InventoryManager autoload — clue collection
│   │   └── cursor_manager.gd        # CursorManager autoload — cursor state and texture
│   │
│   ├── ui/
│   │   ├── theme/
│   │   │   └── main_theme.tres      # Root Theme resource applied at viewport level
│   │   ├── atoms/                   # Single-node UI components with one exported property
│   │   │   ├── clue_icon/
│   │   │   │   ├── clue_icon.tscn
│   │   │   │   └── clue_icon.gd
│   │   │   ├── hotspot/
│   │   │   │   ├── hotspot.tscn
│   │   │   │   └── hotspot.gd
│   │   │   └── dialogue_line/
│   │   │       ├── dialogue_line.tscn
│   │   │       └── dialogue_line.gd
│   │   ├── molecules/               # 2–5 atoms composed into a reusable component
│   │   │   ├── clue_card/
│   │   │   │   ├── clue_card.tscn
│   │   │   │   └── clue_card.gd
│   │   │   ├── dialogue_choice/
│   │   │   │   ├── dialogue_choice.tscn
│   │   │   │   └── dialogue_choice.gd
│   │   │   └── suspect_entry/
│   │   │       ├── suspect_entry.tscn
│   │   │       └── suspect_entry.gd
│   │   └── organisms/               # Complete UI sections made of one or more molecules
│   │       ├── inventory_panel/
│   │       │   ├── inventory_panel.tscn
│   │       │   └── inventory_panel.gd
│   │       ├── dialogue_box/
│   │       │   ├── dialogue_box.tscn
│   │       │   └── dialogue_box.gd
│   │       ├── evidence_board/
│   │       │   ├── evidence_board.tscn
│   │       │   └── evidence_board.gd
│   │       └── accusation_ui/
│   │           ├── accusation_ui.tscn
│   │           └── accusation_ui.gd
│   │
│   ├── scenes/                      # Playable game-scenes (one or more organisms)
│   │   ├── investigation/           # Generic data-driven location template (all locations share this)
│   │   │   ├── investigation.tscn
│   │   │   └── investigation.gd
│   │   ├── main_menu/
│   │   │   ├── main_menu.tscn
│   │   │   └── main_menu.gd
│   │   ├── victory/
│   │   │   ├── victory.tscn
│   │   │   └── victory.gd
│   │   └── failure/
│   │       ├── failure.tscn
│   │       └── failure.gd
│   │
│   └── data/                        # Static game data resources (no logic)
│       ├── clues/                   # One .json per clue definition
│       ├── dialogues/               # One .json per dialogue sequence
│       ├── deductions/              # One .json per deduction rule
│       ├── suspects/                # One .json per suspect definition
│       └── scenes/                  # One .json scene manifest per location
│
├── assets/                          # Raw art and audio (no GDScript)
│   ├── fonts/
│   │   ├── ui/              # Fonts for UI panels, buttons, labels
│   │   └── dialogue/        # Font for dialogue boxes
│   ├── images/
│   │   ├── backgrounds/     # Full-scene backgrounds (1280×720 px, one per scene_id)
│   │   ├── characters/      # NPC portraits (256×256 px, one per suspect_id)
│   │   ├── clues/           # Clue item icons (64×64 px, one per clue_id)
│   │   └── ui/
│   │       ├── cursors/     # Custom cursor images (32×32 px)
│   │       ├── icons/       # Misc UI icons (32×32 px)
│   │       └── panels/      # Panel decorations and borders
│   └── audio/
│       ├── music/           # Background music (.ogg)
│       └── sfx/             # Sound effects (.ogg)
│
├── design/                          # Design and requirements documentation
├── project.godot
└── icon.svg
```

### Placement Rules

| What | Where |
|------|-------|
| Autoload singletons | `src/core/` |
| Shared constants | `src/core/constants.gd` |
| Root Theme resource | `src/ui/theme/main_theme.tres` |
| Single-node reusable UI | `src/ui/atoms/<name>/` |
| Multi-atom reusable component | `src/ui/molecules/<name>/` |
| Complete UI panel or section | `src/ui/organisms/<name>/` |
| Playable location scenes | `src/scenes/<location_name>/` |
| Victory / failure / menu scenes | `src/scenes/<scene_name>/` |
| Clue, dialogue, deduction data | `src/data/<type>/` |
| Scene manifests | `src/data/scenes/` |
| Fonts, images, audio | `assets/` — no `.gd` files here |

### Naming Conventions

- Scene files and directories: `snake_case`
- GDScript files: `snake_case.gd`, matching their scene name
- Autoload singletons: registered in `project.godot` using `PascalCase` (e.g. `GameState`, `SceneManager`)
- Constants: `SCREAMING_SNAKE_CASE` inside `constants.gd`
- Signals: `snake_case` verb phrases (e.g. `clue_added`, `scene_changed`)
