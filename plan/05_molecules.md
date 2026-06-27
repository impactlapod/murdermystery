# Phase 5: Molecules

Molecules compose 2–5 atoms into a reusable interactive component. They may connect to game systems via signals but should not hold significant game logic themselves.

**Design refs:** `03_clue_inventory.md`, `04_npc_dialogue.md`, `06_accusation.md`, `08_theming_constants.md`, `09_architecture.md`  
**Guardrail refs:** CP-01, CP-02

---

## Task 5.1 — ClueCard

**Files:**
- `res://src/ui/molecules/clue_card/clue_card.tscn`
- `res://src/ui/molecules/clue_card/clue_card.gd`

**Single responsibility:** A draggable card representing a collected clue on the Evidence Board. Composes a `ClueIcon` atom with a drag handle and a description panel.

### Node structure
```
ClueCard (PanelContainer)
├── ClueIcon (instance of atoms/clue_icon)
└── DragHandle (Control) — invisible drag trigger area
```

### Exported properties
```gdscript
@export var clue_id: String = ""
```

### Behaviour
- On `_ready`: set inner `ClueIcon.clue_id = clue_id`.
- Implements Godot's `_get_drag_data()` and `_can_drop_data()` / `_drop_data()` for Evidence Board drag-and-drop.
- `_get_drag_data()` returns `{ "clue_id": clue_id }`.
- Card size from Constants only. (CP-01)

### Signals
- `card_dropped_on(target_clue_id: String)` — emitted when this card is dropped onto another card or drop target.

**Acceptance criteria:** Req 5.1, 5.2

---

## Task 5.2 — DialogueChoice

**Files:**
- `res://src/ui/molecules/dialogue_choice/dialogue_choice.tscn`
- `res://src/ui/molecules/dialogue_choice/dialogue_choice.gd`

**Single responsibility:** Display a single selectable dialogue choice button. Composes a styled `Button` atom.

### Node structure
```
DialogueChoice (PanelContainer)
├── Button (choice_button)
```

### Exported properties
```gdscript
@export var label: String = ""
@export var choice_index: int = 0
```

### Behaviour
- Set `choice_button.text = label` on ready.
- On button pressed: emit `choice_selected(choice_index)`.
- Font size and button style from Theme only. (CP-02)
- Hidden by default; shown only when a choice line is active.

### Signals
- `choice_selected(choice_index: int)`

**Acceptance criteria:** Req 4.5

---

## Task 5.3 — SuspectEntry

**Files:**
- `res://src/ui/molecules/suspect_entry/suspect_entry.tscn`
- `res://src/ui/molecules/suspect_entry/suspect_entry.gd`

**Single responsibility:** Display a single suspect in the Accusation UI with portrait, name, and a selectable state.

### Node structure
```
SuspectEntry (PanelContainer)
├── HBoxContainer
│   ├── TextureRect (portrait)
│   └── VBoxContainer
│       ├── Label (name_label)
│       └── Label (description_label)
```

### Exported properties
```gdscript
@export var suspect_id: String = ""
@export var suspect_name: String = ""
@export var portrait_path: String = ""
@export var description: String = ""
```

### Behaviour
- On `_ready`: populate portrait and labels from exported properties.
- On click: emit `suspect_selected(suspect_id)`.
- Visually highlight when selected (use Theme accent color for border/background).
- Only one entry may be selected at a time — parent organism manages deselection.

### Signals
- `suspect_selected(suspect_id: String)`

**Acceptance criteria:** Req 6.1

---

## Phase 5 Checklist

- [ ] `clue_card.tscn` / `clue_card.gd` — draggable, uses ClueIcon atom, emits drop signal
- [ ] `dialogue_choice.tscn` / `dialogue_choice.gd` — one button per choice, emits `choice_selected`
- [ ] `suspect_entry.tscn` / `suspect_entry.gd` — portrait + name + description, emits `suspect_selected`, highlights when active
- [ ] All molecules use only Theme/Constants for visual values
