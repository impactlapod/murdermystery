# Phase 6: Organisms

Organisms are complete, self-contained UI sections composed of one or more molecules. They connect to the Autoload singletons via signals and contain the bulk of UI interaction logic.

**Design refs:** `03_clue_inventory.md`, `04_npc_dialogue.md`, `05_evidence_board.md`, `06_accusation.md`, `08_theming_constants.md`  
**Guardrail refs:** CP-01, CP-02, CP-03, DI-05, IG-03, IG-04, UF-01 through UF-05

---

## Task 6.1 — InventoryPanel

**Files:**
- `res://src/ui/organisms/inventory_panel/inventory_panel.tscn`
- `res://src/ui/organisms/inventory_panel/inventory_panel.gd`

**Single responsibility:** Display all collected clues and show a selected clue's detail.

### Node structure
```
InventoryPanel (PanelContainer)
├── VBoxContainer
│   ├── Label (title — "Evidence")
│   ├── GridContainer (clue_grid) — populated with ClueIcon instances
│   ├── Label (empty_label — "No evidence collected yet")
│   └── PanelContainer (detail_panel)
│       ├── Label (detail_name)
│       └── RichTextLabel (detail_description)
```

### Behaviour
- On `_ready`: connect to `InventoryManager.clue_added` signal.
- `_refresh()`: clear `clue_grid`, instantiate one `ClueIcon` per entry from `InventoryManager.get_all_collected()`. Show `empty_label` if collection is empty. (Req 3.5, UF-01)
- On `ClueIcon.clue_selected(clue_id)`: populate `detail_panel` with clue name and description. If no description, show "No details available". (Req 3.6, UF-02)
- All spacing, font sizes from Constants/Theme. (CP-01, CP-02)
- Panel is hidden by default; shown/hidden by the parent scene via `show()` / `hide()`.

**Acceptance criteria:** Req 3.5, 3.6, 3.8, UF-01, UF-02

---

## Task 6.2 — DialogueBox

**Files:**
- `res://src/ui/organisms/dialogue_box/dialogue_box.tscn`
- `res://src/ui/organisms/dialogue_box/dialogue_box.gd`

**Single responsibility:** Render dialogue lines and choices, wired to DialogueManager.

### Node structure
```
DialogueBox (PanelContainer)
├── VBoxContainer
│   ├── DialogueLine (instance — atoms/dialogue_line)
│   ├── Button (advance_button — "Continue")
│   └── VBoxContainer (choices_container) — populated with DialogueChoice instances
```

### Behaviour
- On `_ready`: connect to `DialogueManager.dialogue_started`, `dialogue_advanced`, `dialogue_finished`.
- On `dialogue_started`: show panel, call `_render_current_line()`.
- `_render_current_line()`:
  1. Get current line from `DialogueManager.get_current_line()`.
  2. Set `DialogueLine.speaker` and `DialogueLine.text`.
  3. Get available choices from `DialogueManager.get_available_choices()`.
  4. If choices present: hide `advance_button`, clear and repopulate `choices_container` with `DialogueChoice` instances. Connect each `DialogueChoice.choice_selected` to `DialogueManager.select_choice`.
  5. If no choices: show `advance_button`, hide `choices_container`.
- On `advance_button` pressed: call `DialogueManager.advance()`.
- On `dialogue_finished`: hide panel. (Req 4.4)
- All font sizes, colors, panel dimensions from Theme. (CP-02, Req 4.10)

**Acceptance criteria:** Req 4.2–4.10

---

## Task 6.3 — EvidenceBoard

**Files:**
- `res://src/ui/organisms/evidence_board/evidence_board.tscn`
- `res://src/ui/organisms/evidence_board/evidence_board.gd`

**Single responsibility:** Display collected clues as draggable cards, evaluate deduction combinations, display feedback.

### Node structure
```
EvidenceBoard (PanelContainer)
├── Label (title — "Evidence Board")
├── Container (card_area) — populated with ClueCard instances
├── Label (feedback_label) — shown temporarily for "no connection" / "already deduced"
└── VBoxContainer (deductions_list) — shows unlocked Deduction names
```

### Behaviour
- On `_ready`: connect to `InventoryManager.clue_added`. Load all deduction rules from `Constants.DEDUCTION_DATA_PATH` into `_deduction_rules` dict.
- `_refresh_cards()`: clear `card_area`, instantiate one `ClueCard` per clue in `InventoryManager.get_all_collected()`. (Req 5.1)
- On `ClueCard.card_dropped_on(target_clue_id)`:
  1. Collect the set of both clue IDs.
  2. Evaluate against `_deduction_rules` — check if any rule's `required_clues` is a subset of or equal to the combined set.
  3. If match found AND deduction not already in `GameState.deductions`:
     - Add `deduction_id` to `GameState.deductions`.
     - Emit `deduction_unlocked(deduction_id)`.
     - Update `deductions_list`. (Req 5.3)
  4. If match found AND already in `GameState.deductions`: show "already deduced" feedback. Do NOT re-emit signal. (Req 5.5, DI-05)
  5. If no match: show "no connection found" feedback for `Constants.FEEDBACK_MESSAGE_DURATION` seconds, then hide. (Req 5.4)
- All card sizes, colors from Constants/Theme. (Req 5.6, CP-01, CP-02)

### Signals
- `deduction_unlocked(deduction_id: String)`

**Acceptance criteria:** Req 5.1–5.6, DI-05

---

## Task 6.4 — AccusationUI

**Files:**
- `res://src/ui/organisms/accusation_ui/accusation_ui.tscn`
- `res://src/ui/organisms/accusation_ui/accusation_ui.gd`

**Single responsibility:** Display suspect list, enforce deduction minimum, process accusation and outcome.

### Node structure
```
AccusationUI (PanelContainer)
├── Label (title — "Make Your Accusation")
├── VBoxContainer (suspects_list) — populated with SuspectEntry instances
├── Label (deduction_warning_label)
├── Button (confirm_button — "Accuse")
└── Label (status_label)
```

### Behaviour
- On `_ready`: populate `suspects_list` by reading all suspect JSON files from `Constants.SUSPECT_DATA_PATH`. Instantiate one `SuspectEntry` per suspect. Connect each `SuspectEntry.suspect_selected` to `_on_suspect_selected`.
- `_refresh_confirm_state()`:
  - Count unlocked deductions in `GameState.deductions`.
  - If count < `Constants.MIN_DEDUCTIONS_FOR_ACCUSATION`: disable `confirm_button`, show `deduction_warning_label` with remaining count. (Req 6.2, IG-04, UF-04)
  - If count >= minimum AND a suspect is selected: enable `confirm_button`.
- On `confirm_button` pressed:
  1. Compare `_selected_suspect_id` against the suspect with `is_culprit: true` loaded from data.
  2. Set `GameState.accusation_made = true` to lock further accusations. (IG-03, Req 6.6)
  3. If correct: call `SceneManager.go_to(victory scene path)`. (Req 6.4)
  4. If wrong: call `SceneManager.go_to(failure scene path)`. (Req 6.5)
- All typography, spacing, colors from Theme. (Req 6.7, CP-02)
- On `_ready`: if `GameState.accusation_made` is true, disable entire UI immediately. (IG-03)

### Properties
```gdscript
var _selected_suspect_id: String = ""
```

**Acceptance criteria:** Req 6.1–6.7, IG-03, IG-04, UF-04

---

## Phase 6 Checklist

- [ ] `inventory_panel` — clue grid, detail panel, empty state fallback, refreshes on `clue_added` signal
- [ ] `dialogue_box` — renders lines + choices, advances on button, hides on `dialogue_finished`
- [ ] `evidence_board` — drag-and-drop evaluation, deduction unlock, "no connection" / "already deduced" feedback
- [ ] `accusation_ui` — suspect list, deduction gate, correct/wrong outcome routing, accusation lock
- [ ] All organisms emit/consume signals only — no direct singleton method calls except permitted reads
