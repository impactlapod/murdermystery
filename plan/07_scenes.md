# Phase 7: Scenes

Game-scenes are playable locations in the 2D world. The key architectural decision is that **there is one generic `InvestigationScene` template** that reads a scene manifest JSON at runtime and builds itself — hotspots, NPCs, background, and navigation — from data. This means adding a new location requires only a new JSON manifest, not a new Godot scene file.

**Design refs:** `01_scene_navigation.md`, `02_hotspot_interaction.md`, `06_accusation.md`, `09_architecture.md`, `12_game_content.md`  
**Guardrail refs:** IG-01, IG-02, IG-03, UF-03, UF-04, UF-05

---

## Task 7.1 — MainMenu

**Files:**
- `res://src/scenes/main_menu/main_menu.tscn`
- `res://src/scenes/main_menu/main_menu.gd`

**Single responsibility:** Entry point. Offers New Game and Continue options; loads GameState.

### Node structure
```
MainMenu (Control)                        ← full-screen Control, no Node2D needed
├── TextureRect (background)              ← stretches to fill viewport
└── CanvasLayer                           ← ensures UI renders on top
    └── CenterContainer
        └── VBoxContainer
            ├── Label (title)
            ├── Button (new_game_button)
            └── Button (continue_button)
```

### Behaviour
- On `_ready`: call `GameState.load()`.
  - If save file produced a non-default `current_scene` in GameState: enable `continue_button`.
  - Otherwise disable it.
- On `new_game_button` pressed: `GameState.reset()` → `SceneManager.go_to_scene_id("victims_compartment")`.
- On `continue_button` pressed: `SceneManager.go_to(GameState.current_scene)` (uses full res:// path from saved state).

**Note on scene navigation:** New Game uses `go_to_scene_id()` (ID → manifest path lookup). Continue uses `go_to()` directly with the stored res:// path. See Task 2.2 addendum for both methods.

---

## Task 7.2 — InvestigationScene (Generic Template)

**Files:**
- `res://src/scenes/investigation/investigation.tscn`
- `res://src/scenes/investigation/investigation.gd`

**Single responsibility:** A reusable 2D scene that loads a scene manifest by ID and populates itself with the correct background, hotspots, and NPCs. All three MVP locations (`victims_compartment`, `corridor`, `macqueen_compartment`) use this single scene file.

### Node structure
```
Investigation (Node2D)                    ← root is Node2D for 2D world
├── TextureRect (background)             ← fills viewport, z-index = 0
├── Node2D (hotspot_container)           ← all spawned Hotspot atoms go here
├── Node2D (npc_container)               ← all spawned NPC hotspots go here
└── CanvasLayer (hud)                    ← always renders on top of 2D world
    ├── Label (description_label)        ← examine text display
    ├── Label (location_label)           ← current location display_name
    ├── HBoxContainer (toolbar)
    │   ├── Button (inventory_button)
    │   ├── Button (evidence_button)
    │   └── Button (accuse_button)
    ├── InventoryPanel (hidden)
    ├── EvidenceBoard (hidden)
    ├── AccusationUI (hidden)
    └── DialogueBox (hidden)
```

### Behaviour

**Loading a manifest:**
- On `_ready`: read `SceneManager.current_manifest_id` (set by SceneManager before transitioning).
- Call `SceneManager.get_manifest(manifest_id)` → returns parsed manifest dict.
- Set `background` texture from `manifest.background`.
- Set `location_label.text` from `manifest.display_name`.
- Call `_spawn_hotspots(manifest.hotspots)`.
- Call `_spawn_npcs(manifest.npcs)`.
- If `manifest.ambient_dialogue` is non-null: call `DialogueManager.start(manifest.ambient_dialogue)`.
- Update `GameState.current_scene` to this scene's res:// path + store manifest ID, call `GameState.save()`.

**Spawning hotspots (`_spawn_hotspots`):**
- For each entry in `manifest.hotspots`:
  - Instantiate `hotspot.tscn`.
  - Set exported properties: `clue_id`, `dialogue_id`, `target_scene_id`, `examine_text`, `one_time_only`.
  - Set `position` from manifest `{ "x", "y" }`.
  - Connect `hotspot.interacted` → `_on_hotspot_interacted(hotspot)`.
  - Connect `hotspot.examine_requested` → `_on_examine_requested(text)`.
  - Add to `hotspot_container`.

**Spawning NPCs (`_spawn_npcs`):**
- For each entry in `manifest.npcs`:
  - Instantiate `hotspot.tscn` (NPCs are also Hotspot atoms — they just trigger dialogue).
  - Set `dialogue_id` = the appropriate dialogue based on clue-gated logic (check `InventoryManager.has_clue()` for each `clue_gated_dialogues` entry in priority order; fall back to `initial_dialogue_id`).
  - Set `position`, `examine_text` = suspect name.
  - Connect `hotspot.interacted` → `_on_npc_interacted(npc_entry)`.
  - Add to `npc_container`.

**NPC interaction (`_on_npc_interacted`):**
- Re-evaluate clue-gated dialogue at interaction time (inventory may have changed since spawn).
- Call `DialogueManager.start(resolved_dialogue_id)`.

**HUD wiring:**
- `inventory_button.pressed` → toggle `InventoryPanel` visibility.
- `evidence_button.pressed` → toggle `EvidenceBoard` visibility.
- `accuse_button.pressed` → toggle `AccusationUI` visibility (only if `!GameState.accusation_made`).
- `DialogueManager.dialogue_started` → show `DialogueBox`.
- `DialogueManager.dialogue_finished` → hide `DialogueBox`.
- On any `examine_requested(text)`: set `description_label.text = text`, clear after 3 seconds.
- Hide `accuse_button` if `GameState.accusation_made`. (IG-03)

### How new locations are added
1. Add a JSON file to `src/data/scenes/<new_id>.json`.
2. Add background art to `assets/images/backgrounds/`.
3. No new `.tscn` or `.gd` file required.

**Acceptance criteria:** Req 1.1–1.7, Req 2.1–2.10, IG-01, IG-02, IG-03, UF-03

---

## Task 7.3 — Add Scene Folders for MVP Locations

**Purpose:** Even though all locations share `investigation.tscn`, the `src/scenes/` folder structure should reflect each location for clarity and future per-scene scripts if needed.

Create placeholder `.gitkeep` files in:
- `res://src/scenes/investigation/` ← the shared template lives here
- `res://src/scenes/victims_compartment/` ← reserved for future location-specific overrides
- `res://src/scenes/corridor/` ← reserved
- `res://src/scenes/macqueen_compartment/` ← reserved

The actual scene file (`investigation.tscn`) lives in `src/scenes/investigation/`.

---

## Task 7.4 — Victory Scene

**Files:**
- `res://src/scenes/victory/victory.tscn`
- `res://src/scenes/victory/victory.gd`

**Single responsibility:** Display the win state — culprit name and resolution narrative.

### Node structure
```
Victory (Control)
├── TextureRect (background)
└── CanvasLayer
    └── VBoxContainer
        ├── Label (title — "Case Solved!")
        ├── Label (culprit_label)
        ├── RichTextLabel (narrative_label)
        └── Button (main_menu_button — "Return to Menu")
```

### Behaviour
- On `_ready`:
  - Load all suspect JSON files from `Constants.SUSPECT_DATA_PATH`.
  - Find the entry with `is_culprit: true`.
  - Set `culprit_label.text = "The culprit was: " + suspect.name`.
  - Set `narrative_label.text` to the resolution narrative string (defined in `Constants.VICTORY_NARRATIVE` or hardcoded here as a single-use string — acceptable exception to CP-01).
- On `main_menu_button` pressed: `GameState.reset()` → `SceneManager.go_to(Constants.MAIN_MENU_SCENE)`.

**Acceptance criteria:** Req 6.4, 6.6

---

## Task 7.5 — Failure Scene

**Files:**
- `res://src/scenes/failure/failure.tscn`
- `res://src/scenes/failure/failure.gd`

**Single responsibility:** Display the loss state with a hint pointing toward the correct culprit.

### Node structure
```
Failure (Control)
├── TextureRect (background)
└── CanvasLayer
    └── VBoxContainer
        ├── Label (title — "Wrong Accusation")
        ├── RichTextLabel (hint_label)
        └── Button (main_menu_button — "Return to Menu")
```

### Behaviour
- On `_ready`:
  - Iterate `Constants.CULPRIT_HINT_CLUES` — find first entry not in `GameState.inventory`.
  - If found: hint = that clue's `examine_text` from its JSON.
  - If all hint clues collected but deduction not made: hint = "You have all the evidence. Look more carefully at what connects them."
  - Set `hint_label.text`. (Req 6.5, UF-05)
- On `main_menu_button` pressed: `GameState.reset()` → `SceneManager.go_to(Constants.MAIN_MENU_SCENE)`.

**Acceptance criteria:** Req 6.5, 6.6, UF-05

---

## Phase 7 Checklist

- [ ] `main_menu.tscn` / `main_menu.gd` — New Game, Continue (disabled if no save), CanvasLayer HUD
- [ ] `investigation.tscn` / `investigation.gd` — generic template, loads manifest by ID, spawns hotspots + NPCs dynamically
- [ ] MVP: `victims_compartment`, `corridor`, `macqueen_compartment` all render correctly via the same `investigation.tscn`
- [ ] `victory.tscn` / `victory.gd` — culprit name from data, narrative, return to menu
- [ ] `failure.tscn` / `failure.gd` — hint from uncollected clue data, return to menu
- [ ] All scene UIs rendered inside `CanvasLayer` nodes so they draw on top of 2D world
- [ ] `GameState.current_scene` updated and saved on each investigation scene load
- [ ] `accuse_button` hidden when `GameState.accusation_made` is true
