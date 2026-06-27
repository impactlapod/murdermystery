# Phase 1: Foundation

Establish the project-wide infrastructure that every other phase depends on. Nothing else should be implemented until this phase is complete.

**Design refs:** `08_theming_constants.md`, `09_architecture.md`  
**Guardrail refs:** CP-01, CP-02, CP-06

---

## Task 1.1 — Configure project.godot

**File:** `project.godot`

- Set `application/config/name` to `"Murder on the Orient Express"`
- Set `display/window/size/viewport_width` and `viewport_height` to the target resolution (1280×720)
- Set `application/run/main_scene` to `"res://src/scenes/main_menu/main_menu.tscn"`
- Register all five Autoload singletons in the `[autoload]` section:
  - `GameState` → `res://src/core/game_state.gd`
  - `SceneManager` → `res://src/core/scene_manager.gd`
  - `InventoryManager` → `res://src/core/inventory_manager.gd`
  - `DialogueManager` → `res://src/core/dialogue_manager.gd`
  - `CursorManager` → `res://src/core/cursor_manager.gd`
- Set stretch mode: `display/window/stretch/mode = "canvas_items"`, `aspect = "expand"`

**Acceptance criteria:** Req 9.5 — each singleton registered for exactly one domain.

---

## Task 1.2 — Create constants.gd

**File:** `res://src/core/constants.gd`

Define all shared values as typed constants in `SCREAMING_SNAKE_CASE`. Complete list:

```gdscript
# res://src/core/constants.gd
# Single responsibility: central registry of all shared numeric, string, and path constants.

class_name Constants

# ── Scenes ──────────────────────────────────────────────────────────────────
const MAIN_MENU_SCENE: String       = "res://src/scenes/main_menu/main_menu.tscn"
const INVESTIGATION_SCENE_PATH: String = "res://src/scenes/investigation/investigation.tscn"
const VICTORY_SCENE: String         = "res://src/scenes/victory/victory.tscn"
const FAILURE_SCENE: String         = "res://src/scenes/failure/failure.tscn"
const DEFAULT_SCENE: String         = MAIN_MENU_SCENE
const GAME_START_SCENE_ID: String   = "victims_compartment"   # manifest ID, not a res:// path

# ── Data paths ───────────────────────────────────────────────────────────────
const SAVE_FILE_PATH: String        = "user://save.json"
const CLUE_DATA_PATH: String        = "res://src/data/clues/"
const DIALOGUE_DATA_PATH: String    = "res://src/data/dialogues/"
const DEDUCTION_DATA_PATH: String   = "res://src/data/deductions/"
const SUSPECT_DATA_PATH: String     = "res://src/data/suspects/"
const SCENE_DATA_PATH: String       = "res://src/data/scenes/"

# ── Cursor assets ────────────────────────────────────────────────────────────
const CURSOR_DEFAULT_PATH: String   = "res://assets/images/ui/cursor_default.png"
const CURSOR_EXAMINE_PATH: String   = "res://assets/images/ui/cursor_examine.png"
const CURSOR_TALK_PATH: String      = "res://assets/images/ui/cursor_talk.png"
const CURSOR_NAVIGATE_PATH: String  = "res://assets/images/ui/cursor_navigate.png"
const CURSOR_WAIT_PATH: String      = "res://assets/images/ui/cursor_wait.png"

# ── Timing (seconds) ─────────────────────────────────────────────────────────
const SCENE_TRANSITION_DURATION: float = 0.3   # per fade (total = ×2)
const FEEDBACK_MESSAGE_DURATION: float = 2.0
const EXAMINE_TEXT_CLEAR_DELAY: float  = 3.0

# ── Scene navigation ─────────────────────────────────────────────────────────
const TRANSITION_MAX_MS: int        = 500

# ── Gameplay ──────────────────────────────────────────────────────────────────
const MIN_DEDUCTIONS_FOR_ACCUSATION: int = 1   # MVP value; set to 3 for full game

# ── Dialogue ─────────────────────────────────────────────────────────────────
const DIALOGUE_MIN_CHOICES: int     = 2
const DIALOGUE_MAX_CHOICES: int     = 8

# ── Failure hint ─────────────────────────────────────────────────────────────
const CULPRIT_HINT_CLUES: Array[String] = ["mcqueen_letter", "broken_watch"]
const CULPRIT_HINT_DEDUCTION: String    = "macqueen_had_motive"

# ── Architecture ─────────────────────────────────────────────────────────────
const MAX_SCRIPT_LINES: int         = 200
```

**Acceptance criteria:** Req 8.1 — all shared literals defined here, not inline.

---

## Task 1.3 — Create main_theme.tres

**File:** `res://src/ui/theme/main_theme.tres`

Create a Godot `Theme` resource with the following defined:

- **Fonts:** A default body font and a heading font (can be the built-in font initially; replace with custom font later).
- **Colors:**
  - `panel_background` — dark navy (`#1a1a2e`)
  - `text_primary` — off-white (`#e8e0d0`)
  - `text_secondary` — muted gold (`#c9a84c`)
  - `hotspot_highlight` — warm amber (`#f5a623`) with 50% alpha
  - `hotspot_exhausted` — desaturated grey (`#555555`)
  - `accent` — deep red (`#8b1a1a`)
- **StyleBoxes:** A default panel stylebox using `panel_background`.
- **Font sizes:** body = 16px, heading = 24px, dialogue = 18px.

Apply this theme at the root viewport in `project.godot`:  
`gui/theme/custom_theme = "res://src/ui/theme/main_theme.tres"`

**Acceptance criteria:** Req 8.2, 8.5 — theme applied globally at viewport level.

---

## Task 1.4 — Verify .gitignore covers generated files

**File:** `.gitignore`

Confirm the following are excluded:
- `.godot/` — Godot engine cache (already present)
- `*.import` files optionally (leave included — Godot needs these for non-editor builds)
- `user://` data lives outside the project root, so no action needed for save files

No code changes required if `.gitignore` already excludes `.godot/`.

---

## Phase 1 Checklist

- [ ] `project.godot` — correct window size (1280×720), stretch mode `canvas_items/expand`, main scene, all 5 autoloads registered
- [ ] `src/core/constants.gd` — all constants in the complete list above, no others scattered elsewhere
- [ ] `src/ui/theme/main_theme.tres` — exists and referenced in project settings at viewport level
- [ ] OS cursor hidden on startup via `Input.MOUSE_MODE_HIDDEN` (set in project autoexec or `_ready` of a root node)
- [ ] No inline magic numbers or colors exist anywhere in the project yet
