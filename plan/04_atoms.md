# Phase 4: Atoms

Atoms are the smallest reusable UI building blocks — a single `Control` or `Node2D` with one primary exported property. They have no knowledge of game systems; they only emit signals and expose properties.

**Design refs:** `02_hotspot_interaction.md`, `03_clue_inventory.md`, `04_npc_dialogue.md`, `08_theming_constants.md`, `09_architecture.md`  
**Guardrail refs:** CP-01, CP-02, IG-01, IG-02

---

## Task 4.1 — Hotspot

**Files:**
- `res://src/ui/atoms/hotspot/hotspot.tscn`
- `res://src/ui/atoms/hotspot/hotspot.gd`

**Single responsibility:** Detect player clicks within a collision area and manage visual states (default, highlight, exhausted).

### Node structure
```
Hotspot (Area2D)
├── CollisionShape2D
└── Sprite2D (or ColorRect for debug visualization)
```

### Exported properties
```gdscript
@export var clue_id: String = ""           # if set, collecting this triggers InventoryManager
@export var dialogue_id: String = ""       # if set, triggers DialogueManager
@export var target_scene_id: String = ""   # scene manifest ID — SceneManager.go_to_scene_id() resolves to path
@export var examine_text: String = ""      # fallback text when no action configured
@export var one_time_only: bool = true     # if true, marks exhausted after first interaction
```

**Note on `target_scene_id`:** Hotspot stores a manifest ID (e.g. `"corridor"`), not a `res://` path. It calls `SceneManager.go_to_scene_id(target_scene_id)` which performs the ID → path resolution. This keeps data files free of hardcoded engine paths.

### Signals
- `interacted`

### Behaviour
- On `mouse_entered`: apply highlight color from Theme unless `_exhausted`. (Req 2.2)
- On `mouse_exited`: revert to default visual state. (Req 2.3)
- On `input_event` (left click):
  1. If `SceneManager.is_transitioning()`, ignore. (IG-01)
  2. If `_exhausted`, suppress primary action; hover still works. (IG-02, Req 2.9)
  3. Emit `interacted`.
  4. Resolve actions in priority order: clue → dialogue → navigation. (Req 2.7)
  5. If none configured, emit `examine_requested(examine_text)`. (Req 2.8)
  6. If `one_time_only`, set `_exhausted = true` in GameState and update visual. (Req 2.9)

### Exhausted state persistence
- On `_ready`: check `GameState` for whether this hotspot's ID has been marked exhausted.
- The hotspot's unique key in GameState is its `clue_id` (if set) or a node path.

### Visual states
All colors read from Theme or Constants — no inline values (CP-01, CP-02):
- Default: no tint
- Highlight: `theme.get_color("hotspot_highlight")`
- Exhausted: `theme.get_color("hotspot_exhausted")`

**Acceptance criteria:** Req 2.1–2.10, IG-01, IG-02

---

## Task 4.2 — ClueIcon

**Files:**
- `res://src/ui/atoms/clue_icon/clue_icon.tscn`
- `res://src/ui/atoms/clue_icon/clue_icon.gd`

**Single responsibility:** Display a single clue's icon and name label.

### Node structure
```
ClueIcon (PanelContainer)
├── VBoxContainer
│   ├── TextureRect (icon)
│   └── Label (name)
```

### Exported properties
```gdscript
@export var clue_id: String = ""
```

### Behaviour
- On `_ready` or when `clue_id` is set: call `InventoryManager.get_clue_data(clue_id)` and populate `TextureRect` and `Label`.
- On click: emit `clue_selected(clue_id)`.
- Font size and spacing from Constants/Theme only. (CP-01, CP-02)

### Signals
- `clue_selected(clue_id: String)`

**Acceptance criteria:** Req 3.5, 3.8

---

## Task 4.3 — DialogueLine

**Files:**
- `res://src/ui/atoms/dialogue_line/dialogue_line.tscn`
- `res://src/ui/atoms/dialogue_line/dialogue_line.gd`

**Single responsibility:** Display a single line of dialogue text with a speaker label.

### Node structure
```
DialogueLine (PanelContainer)
├── VBoxContainer
│   ├── Label (speaker_label)
│   └── RichTextLabel (text_label)
```

### Exported properties
```gdscript
@export var speaker: String = ""
@export var text: String = ""
```

### Behaviour
- Update `speaker_label.text` and `text_label.text` when properties are set.
- All font sizes and colors from Theme. (CP-02)
- No game logic — purely presentational.

**Acceptance criteria:** Req 4.2, 4.3, 8.3

---

## Phase 4 Checklist

- [ ] `hotspot.tscn` / `hotspot.gd` — click detection, 3 visual states, priority action resolution, exhaustion persistence
- [ ] `clue_icon.tscn` / `clue_icon.gd` — displays icon + name from InventoryManager data, emits `clue_selected`
- [ ] `dialogue_line.tscn` / `dialogue_line.gd` — displays speaker + text, no game logic
- [ ] All three atoms use only Theme/Constants for visual values — zero inline overrides
- [ ] Hotspot correctly ignores input during scene transitions (checks `SceneManager.is_transitioning()`)
