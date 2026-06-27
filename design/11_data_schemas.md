# Data Schemas

All static game data lives under `res://src/data/`. No GDScript logic belongs in these files — they are pure data loaded by the Autoload singletons at runtime. All IDs are lowercase `snake_case` strings and must be globally unique within their type.

---

## 1. Clue

**Location:** `res://src/data/clues/<clue_id>.json`  
**Loaded by:** `InventoryManager`  
**One file per clue.**

```json
{
  "id": "poison_vial",
  "name": "Poison Vial",
  "description": "A small glass vial with residue of an unknown poison. Found near the victim's berth.",
  "icon": "res://assets/images/ui/clue_poison_vial.png"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | String | Yes | Unique identifier. Must match the filename (e.g. `poison_vial.json`). |
| `name` | String | Yes | Display name shown in the Inventory UI. |
| `description` | String | No | Full detail text shown when the Player clicks the clue. Fallback: "No details available". |
| `icon` | String (res:// path) | Yes | Path to the clue's icon image in `assets/images/ui/`. |

---

## 2. Suspect

**Location:** `res://src/data/suspects/<suspect_id>.json`  
**Loaded by:** `GameState` at startup.  
**One file per suspect.**

```json
{
  "id": "colonel_arbuthnot",
  "name": "Colonel Arbuthnot",
  "portrait": "res://assets/images/characters/colonel_arbuthnot.png",
  "description": "A retired British military officer. Reserved and precise.",
  "is_culprit": false
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | String | Yes | Unique identifier. Must match the filename. |
| `name` | String | Yes | Display name shown in the Accusation UI. |
| `portrait` | String (res:// path) | Yes | Path to the character portrait in `assets/images/characters/`. |
| `description` | String | No | Short bio shown in the Accusation UI suspect list. |
| `is_culprit` | Boolean | Yes | Exactly one suspect file in the dataset SHALL have `true`. GameState reads this to resolve Accusations. |

---

## 3. Dialogue

**Location:** `res://src/data/dialogues/<dialogue_id>.json`  
**Loaded by:** `DialogueManager`  
**One file per dialogue sequence.**

```json
{
  "id": "arbuthnot_intro",
  "lines": [
    {
      "speaker": "Colonel Arbuthnot",
      "text": "I have nothing to say to you, detective.",
      "choices": null
    },
    {
      "speaker": "Player",
      "text": null,
      "choices": [
        {
          "label": "Ask about the victim",
          "next_line": 2,
          "requires_clue": null
        },
        {
          "label": "Show the poison vial",
          "next_line": 3,
          "requires_clue": "poison_vial"
        }
      ]
    },
    {
      "speaker": "Colonel Arbuthnot",
      "text": "I barely knew the man. We shared a compartment, nothing more.",
      "choices": null
    },
    {
      "speaker": "Colonel Arbuthnot",
      "text": "Where did you find that? I... I can explain.",
      "choices": null
    }
  ]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | String | Yes | Unique identifier. Must match the filename. |
| `lines` | Array of Line | Yes | Ordered array of dialogue lines. Index 0 is always the first line displayed. |

**Line object:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `speaker` | String | Yes | Display name of the speaking character, or `"Player"` for player lines. |
| `text` | String or null | Yes | Dialogue text to display. Set to `null` on choice lines where the player selects an option. |
| `choices` | Array of Choice or null | Yes | Present when this line requires the Player to make a selection. `null` on non-choice lines. Advancing a non-choice line moves to the next index in the array. |

**Choice object:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `label` | String | Yes | Text displayed on the choice button. |
| `next_line` | Integer | Yes | Zero-based index of the line to jump to when this choice is selected. |
| `requires_clue` | String or null | Yes | `clue_id` that must be present in the Inventory for this choice to be shown. `null` means always shown. |

**Constraints:**
- A line must have either `text` (non-null) or `choices` (non-null), not both null simultaneously.
- A choice list must contain between 2 and 8 entries (Req 4.5).
- `next_line` must be a valid index within the `lines` array.
- When a non-choice line has no subsequent index, it is the final line and triggers `dialogue_finished`.

---

## 4. Deduction Rule

**Location:** `res://src/data/deductions/<deduction_id>.json`  
**Loaded by:** `EvidenceBoard`  
**One file per deduction.**

```json
{
  "id": "arbuthnot_motive",
  "name": "Arbuthnot Had Motive",
  "description": "The Colonel's pocket watch and the victim's will together reveal a clear financial motive.",
  "required_clues": ["pocket_watch", "victims_will"],
  "hint_on_failure": "There must be a connection between the Colonel's belongings and the victim's paperwork."
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | String | Yes | Unique identifier. Must match the filename. |
| `name` | String | Yes | Short display title shown when the deduction is unlocked. |
| `description` | String | Yes | Full narrative explanation shown on the Evidence Board after unlocking. |
| `required_clues` | Array of String | Yes | Ordered array of `clue_id` values. All must be present in the Inventory and combined on the board to unlock this deduction. Minimum 2 entries. |
| `hint_on_failure` | String | No | Not currently displayed in-game; reserved for future hint system. |

**Constraints:**
- `required_clues` must contain at least 2 entries.
- All `clue_id` values in `required_clues` must correspond to files in `src/data/clues/`.
- No two deduction files may share the same `required_clues` set.

---

## 5. Save File

**Location:** `user://save.json` (path defined in `Constants.SAVE_FILE_PATH`)  
**Read/written exclusively by:** `GameState`  
**Not a source file — generated at runtime.**

```json
{
  "current_scene": "res://src/scenes/orient_express/orient_express.tscn",
  "inventory": ["poison_vial", "pocket_watch"],
  "deductions": ["arbuthnot_motive"],
  "dialogues": ["arbuthnot_intro"]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `current_scene` | String (res:// path) | Yes | The scene path to load on resume. |
| `inventory` | Array of String | Yes | All `clue_id` values currently held by the Player. May be empty array. |
| `deductions` | Array of String | Yes | All `deduction_id` values unlocked so far. May be empty array. |
| `dialogues` | Array of String | Yes | All `dialogue_id` values the Player has fully completed. May be empty array. |

**Validation rules (applied on load by GameState):**
- All four fields must be present.
- `current_scene` must be a non-empty String.
- `inventory`, `deductions`, and `dialogues` must be Arrays (may be empty).
- Any field missing or of the wrong type causes the entire file to be deleted and state reset to defaults (Req 7.5 / DI-06).

---

## 6. Default Initial State

When no save file exists or a corrupt file is deleted, `GameState` initializes to:

| Field | Default Value |
|-------|--------------|
| `current_scene` | `"res://src/scenes/main_menu/main_menu.tscn"` |
| `inventory` | `[]` |
| `deductions` | `[]` |
| `dialogues` | `[]` |

The default `current_scene` value SHALL be defined as `Constants.DEFAULT_SCENE`.

---

## 7. ID Uniqueness and Cross-Reference Rules

| Rule | Description |
|------|-------------|
| Clue IDs are globally unique | No two files in `src/data/clues/` may share the same `id` value. |
| Suspect IDs are globally unique | No two files in `src/data/suspects/` may share the same `id` value. |
| Exactly one culprit | Exactly one suspect file SHALL have `"is_culprit": true`. |
| Dialogue clue references must resolve | Every `requires_clue` value in any dialogue file must match an `id` in `src/data/clues/`. |
| Deduction clue references must resolve | Every entry in `required_clues` in any deduction file must match an `id` in `src/data/clues/`. |
| Dialogue line indices must be in-bounds | Every `next_line` value must be a valid zero-based index within its parent `lines` array. |
