# Phase 2: Core Singletons

Implement the four Autoload singletons. Each has a single domain responsibility. No singleton may call methods on or read properties of another singleton directly — all cross-singleton communication goes via signals (CP-03).

**Design refs:** `01_scene_navigation.md`, `03_clue_inventory.md`, `04_npc_dialogue.md`, `07_game_state.md`  
**Guardrail refs:** CP-03, CP-06, EH-01 through EH-06, DI-01 through DI-06

---

## Task 2.1 — GameState

**File:** `res://src/core/game_state.gd`

**Single responsibility:** Store, serialize, and deserialize all runtime state. Only node with filesystem access.

### Properties
```gdscript
var current_scene: String
var inventory: Array[String]       # clue_ids
var deductions: Array[String]      # deduction_ids
var dialogues: Array[String]       # completed dialogue_ids
var accusation_made: bool          # set true after win/loss to lock further accusations
```

### Methods
- `save()` — serialize state to JSON at `Constants.SAVE_FILE_PATH`. Emit `state_saved` on success. Log error and do NOT emit on write failure. (Req 7.2, 7.3, EH-04)
- `load()` — read JSON from `Constants.SAVE_FILE_PATH`. If file missing, return without modifying state (Req 7.6, EH-06). If file present but invalid/missing fields, log error, delete file, reset to defaults (Req 7.5, EH-05).
- `reset()` — set all fields to default initial state (`Constants.DEFAULT_SCENE`, empty arrays, `false`).

### Signals
- `state_saved`

### Default initial state
- `current_scene` = `Constants.DEFAULT_SCENE`
- `inventory` = `[]`
- `deductions` = `[]`
- `dialogues` = `[]`
- `accusation_made` = `false`

### Validation on load
Required fields: `current_scene` (String), `inventory` (Array), `deductions` (Array), `dialogues` (Array).  
Any missing field or wrong type → delete file, call `reset()`.

**Acceptance criteria:** Req 7.1–7.7, CP-06

---

## Task 2.2 — SceneManager

**File:** `res://src/core/scene_manager.gd`

**Single responsibility:** All scene transitions, back-navigation stack, and scene manifest registry.

### Properties
```gdscript
var _nav_stack: Array[String]          # visited scene res:// paths
var _transitioning: bool               # true while transition animation plays
var _manifest_registry: Dictionary     # scene_id (String) -> manifest dict
var current_manifest_id: String        # ID of the currently loaded scene manifest
```

### Methods

**Navigation:**
- `go_to(scene_path: String)` — transition to a scene by full `res://` path. If `_transitioning`, ignore. Play fade animation, swap scene. On load fail: log error, stay on current scene, do NOT modify stack (EH-01). On success: push previous path to `_nav_stack`, emit `scene_changed(scene_path)`, set `_transitioning = false`. Must complete within `Constants.TRANSITION_MAX_MS` ms. (Req 1.2–1.5, IG-01)
- `go_to_scene_id(scene_id: String)` — look up `scene_id` in `_manifest_registry`. If not found, log error and return. Otherwise set `current_manifest_id = scene_id` and call `go_to(Constants.INVESTIGATION_SCENE_PATH)`. This is the method used for all data-driven location navigation.
- `go_back()` — if `_nav_stack` is empty, do nothing, do NOT emit `scene_changed` (Req 1.7). Otherwise pop stack and call `go_to()`. (Req 1.6)
- `is_transitioning() -> bool` — returns `_transitioning`. Called by Hotspot atoms before processing input.

**Manifest access:**
- `get_manifest(scene_id: String) -> Dictionary` — return the parsed manifest dict for `scene_id`. Returns empty dict if not found. Called by `InvestigationScene._ready()`.
- `_load_manifest_registry()` — called in `_ready()`. Reads all `.json` files from `Constants.SCENE_DATA_PATH` and populates `_manifest_registry` keyed by `id` field.

### Signals
- `scene_changed(target_path: String)`

### Transition animation
- Add a `ColorRect` (full viewport, black) to the scene tree root via `get_tree().root.add_child()`.
- On `go_to()`: `Tween` alpha `0 → 1`, swap scene, `Tween` alpha `1 → 0`.
- `_transitioning = true` for the entire duration of both fades.
- Total fade duration = `Constants.SCENE_TRANSITION_DURATION * 2`. Must be ≤ `Constants.TRANSITION_MAX_MS` ms.

### Constants to add (Task 1.2 addendum)
```gdscript
const SCENE_DATA_PATH: String = "res://src/data/scenes/"
const INVESTIGATION_SCENE_PATH: String = "res://src/scenes/investigation/investigation.tscn"
const MAIN_MENU_SCENE: String = "res://src/scenes/main_menu/main_menu.tscn"
const VICTORY_SCENE: String = "res://src/scenes/victory/victory.tscn"
const FAILURE_SCENE: String = "res://src/scenes/failure/failure.tscn"
const GAME_START_SCENE_ID: String = "victims_compartment"
```

**Acceptance criteria:** Req 1.1–1.7, IG-01

---

## Task 2.3 — InventoryManager

**File:** `res://src/core/inventory_manager.gd`

**Single responsibility:** Add, remove, and query clue items. Reads from GameState inventory array via signal subscription — does NOT call GameState methods directly.

### Properties
```gdscript
var _clue_registry: Dictionary     # clue_id -> clue data dict, loaded at startup from src/data/clues/
```

### Methods
- `add_clue(clue_id: String)` — if `clue_id` already in `GameState.inventory`, do nothing and emit no signal (DI-01). If `clue_id` not in `_clue_registry`, log error and return (DI-02, EH-02). Otherwise append to `GameState.inventory` and emit `clue_added(clue_id)`. (Req 3.2, 3.3, 3.4)
- `has_clue(clue_id: String) -> bool` — return whether `clue_id` is in `GameState.inventory`. No side effects. (Req 3.7)
- `get_clue_data(clue_id: String) -> Dictionary` — return the clue data dict for UI display. Returns empty dict if not found.
- `get_all_collected() -> Array[Dictionary]` — return data dicts for all clue_ids in `GameState.inventory`.
- `_load_clue_registry()` — called in `_ready()`. Reads all `.json` files from `Constants.CLUE_DATA_PATH` and populates `_clue_registry`.

### Signals
- `clue_added(clue_id: String)`

**Acceptance criteria:** Req 3.1–3.8, DI-01, DI-02, EH-02

---

## Task 2.4 — DialogueManager

**File:** `res://src/core/dialogue_manager.gd`

**Single responsibility:** Load, advance, and close dialogue sequences.

### Properties
```gdscript
var _dialogue_registry: Dictionary   # dialogue_id -> parsed dialogue data
var _current_dialogue_id: String
var _current_line_index: int
var _active: bool
```

### Methods
- `start(dialogue_id: String)` — if `dialogue_id` not in `_dialogue_registry`, log error and return without opening UI (DI-03, EH-03). Otherwise set `_current_dialogue_id`, `_current_line_index = 0`, `_active = true`, emit `dialogue_started(dialogue_id)`. (Req 4.2)
- `advance()` — if current line has choices, do nothing (wait for `select_choice`). Otherwise move to next line index. If no next line exists, call `_finish()`. (Req 4.3, 4.4)
- `select_choice(choice_index: int)` — validate index, jump `_current_line_index` to `choice.next_line`, emit `dialogue_advanced`. (Req 4.5)
- `get_current_line() -> Dictionary` — return the current line object for the UI to render.
- `get_available_choices() -> Array[Dictionary]` — filter current line's choices by `requires_clue` using `InventoryManager.has_clue()`. (Req 4.6, 4.7, DI-04)
- `_finish()` — set `_active = false`, emit `dialogue_finished(dialogue_id)`, append `dialogue_id` to `GameState.dialogues`. (Req 4.4)
- `_load_dialogue_registry()` — called in `_ready()`. Reads all `.json` files from `Constants.DIALOGUE_DATA_PATH`.

### Signals
- `dialogue_started(dialogue_id: String)`
- `dialogue_advanced`
- `dialogue_finished(dialogue_id: String)`

### Note on InventoryManager dependency
`DialogueManager` calls `InventoryManager.has_clue()` inside `get_available_choices()`. This is the one permitted cross-singleton read — it is a pure query with no side effects. All other cross-singleton communication uses signals.

**Acceptance criteria:** Req 4.1–4.10, DI-03, DI-04, EH-03

---

## Task 2.5 — CursorManager

**File:** `res://src/core/cursor_manager.gd`

**Single responsibility:** Set cursor texture based on current hover context.

### Enums
```gdscript
enum CursorState { DEFAULT, EXAMINE, TALK, NAVIGATE, WAIT }
```

### Methods
- `set_state(state: CursorState)` — load the texture for the given state from Constants and call `Input.set_custom_mouse_cursor(texture, Input.CURSOR_ARROW, hotspot)`. Use `Vector2(8, 8)` as the hotspot offset for all cursors.
- `_ready()` — hide OS cursor via `Input.set_mouse_mode(Input.MOUSE_MODE_HIDDEN)`. Set initial state to `DEFAULT`.

### Cursor path lookup (internal)
```gdscript
const _CURSOR_PATHS = {
    CursorState.DEFAULT:  Constants.CURSOR_DEFAULT_PATH,
    CursorState.EXAMINE:  Constants.CURSOR_EXAMINE_PATH,
    CursorState.TALK:     Constants.CURSOR_TALK_PATH,
    CursorState.NAVIGATE: Constants.CURSOR_NAVIGATE_PATH,
    CursorState.WAIT:     Constants.CURSOR_WAIT_PATH,
}
```

### Hotspot integration
Called by Hotspot atom on `mouse_entered` / `mouse_exited`:
- Clue hotspot (`clue_id` set) → `EXAMINE`
- Dialogue hotspot (`dialogue_id` set) → `TALK`
- Navigation hotspot (`target_scene_id` set) → `NAVIGATE`
- Mouse exited any hotspot → `DEFAULT`

Called by SceneManager:
- Transition starts → `WAIT`
- Transition ends → `DEFAULT`

**Note:** `CursorManager` has no signals and no dependencies on other singletons. It is purely a display utility.

**Acceptance criteria:** `09_2d_specifics.md §3`

---

## Phase 2 Checklist

- [ ] `game_state.gd` — save, load, reset, state_saved signal, filesystem-only access
- [ ] `scene_manager.gd` — go_to, go_to_scene_id, go_back, transition animation, _transitioning guard, manifest registry loaded from data/scenes/
- [ ] `inventory_manager.gd` — add_clue, has_clue, clue registry loaded from data/clues/
- [ ] `dialogue_manager.gd` — start, advance, select_choice, choice filtering by clue
- [ ] `cursor_manager.gd` — 5 cursor states, OS cursor hidden, `set_state()` works
- [ ] `SceneManager.go_to_scene_id("victims_compartment")` correctly loads `investigation.tscn` with the right manifest
- [ ] No singleton calls another singleton's methods directly except `DialogueManager → InventoryManager.has_clue()`
- [ ] All singletons emit only the signals listed, nothing else
