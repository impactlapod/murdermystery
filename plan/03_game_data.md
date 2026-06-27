# Phase 3: Game Data

Create all static JSON data files for the Orient Express murder mystery scenario. These files have no logic — they are pure data consumed by the singletons at runtime.

**Design refs:** `11_data_schemas.md`, `00_intro_glossary.md`  
**Guardrail refs:** DI-01 through DI-06, ID uniqueness rules in `11_data_schemas.md §7`

---

## Scenario Summary

**Victim:** Samuel Ratchett (a ruthless businessman)  
**Culprit:** Hector MacQueen (Ratchett's secretary)  
**Setting:** The Orient Express, snowbound in Yugoslavia, 1934  
**Full scenario definition:** `design/12_game_content.md`

---

## MVP vs Full Game

**MVP (implement first):** 3 locations, 2 clues, 1 deduction, 2 suspects. See `design/12_game_content.md §MVP Scope`.  
**Full game:** 7 locations, 10 clues, 5 deductions, 6 suspects.

All MVP data files are marked **[MVP]**. Full-game-only files are marked **[FULL]**.

---

## Task 3.1 — Clue Data Files

**Directory:** `res://src/data/clues/`  
**Schema ref:** `11_data_schemas.md §1`

### MVP clues [MVP — implement these first]

| File | id | name |
|------|----|------|
| `broken_watch.json` | `broken_watch` | Broken Watch |
| `mcqueen_letter.json` | `mcqueen_letter` | MacQueen's Letter |

### Full game clues [FULL — implement after MVP is playable]

| File | id | name |
|------|----|------|
| `poison_vial.json` | `poison_vial` | Poison Vial |
| `monogrammed_handkerchief.json` | `monogrammed_handkerchief` | Monogrammed Handkerchief |
| `pipe_cleaner.json` | `pipe_cleaner` | Pipe Cleaner |
| `train_ticket.json` | `train_ticket` | Train Ticket (Second Class) |
| `false_beard.json` | `false_beard` | False Beard |
| `grease_stain.json` | `grease_stain` | Grease Stain on Uniform |
| `victims_will.json` | `victims_will` | Victim's Will |
| `ratchett_dossier.json` | `ratchett_dossier` | Ratchett's Dossier |

Each file: `id`, `name`, `description`, `icon` (`res://assets/images/ui/<id>.png`).

Example:
```json
{
  "id": "broken_watch",
  "name": "Broken Watch",
  "description": "A pocket watch stopped at 1:15. Found under the victim's body. The time of death — or a deliberate plant?",
  "icon": "res://assets/images/ui/broken_watch.png"
}
```

---

## Task 3.2 — Suspect Data Files

**Directory:** `res://src/data/suspects/`  
**Schema ref:** `11_data_schemas.md §2`

### MVP suspects [MVP]

| File | id | name | is_culprit |
|------|----|------|-----------|
| `hector_macqueen.json` | `hector_macqueen` | Hector MacQueen | **true** |
| `conductor_pierre.json` | `conductor_pierre` | Conductor Pierre | false |

### Full game suspects [FULL]

| File | id | name | is_culprit |
|------|----|------|-----------|
| `colonel_arbuthnot.json` | `colonel_arbuthnot` | Colonel Arbuthnot | false |
| `mary_debenham.json` | `mary_debenham` | Mary Debenham | false |
| `princess_dragomiroff.json` | `princess_dragomiroff` | Princess Dragomiroff | false |
| `count_andrenyi.json` | `count_andrenyi` | Count Andrenyi | false |
| `countess_andrenyi.json` | `countess_andrenyi` | Countess Andrenyi | false |

Each file: `id`, `name`, `portrait` (`res://assets/images/characters/<id>.png`), `description`, `is_culprit`. Exactly one file across all suspects must have `"is_culprit": true`.

---

## Task 3.3 — Deduction Data Files

**Directory:** `res://src/data/deductions/`  
**Schema ref:** `11_data_schemas.md §4`

### MVP deductions [MVP]

| File | id | required_clues | name |
|------|----|---------------|------|
| `macqueen_had_motive.json` | `macqueen_had_motive` | `["broken_watch", "mcqueen_letter"]` | MacQueen Had Motive |

`MIN_DEDUCTIONS_FOR_ACCUSATION = 1` in Constants for MVP.

### Full game deductions [FULL]

| File | id | required_clues | name |
|------|----|---------------|------|
| `macqueen_had_access.json` | `macqueen_had_access` | `["mcqueen_letter", "ratchett_dossier"]` | MacQueen Had Access to Ratchett |
| `time_of_death_planted.json` | `time_of_death_planted` | `["broken_watch", "poison_vial"]` | Time of Death Was Staged |
| `disguise_used.json` | `disguise_used` | `["false_beard", "grease_stain"]` | A Disguise Was Used |
| `multiple_conspirators.json` | `multiple_conspirators` | `["train_ticket", "monogrammed_handkerchief"]` | Multiple People Were Involved |
| `victim_identity.json` | `victim_identity` | `["ratchett_dossier", "victims_will"]` | Ratchett Was Living Under a False Identity |

`MIN_DEDUCTIONS_FOR_ACCUSATION = 3` in Constants for full game. All `required_clues` entries must exist in `src/data/clues/`.

---

## Task 3.4 — Dialogue Data Files

**Directory:** `res://src/data/dialogues/`  
**Schema ref:** `11_data_schemas.md §3`

### MVP dialogues [MVP]

| File | id | NPC | Notes |
|------|----|-----|-------|
| `macqueen_intro.json` | `macqueen_intro` | Hector MacQueen | Initial — no clue required |
| `macqueen_confronted.json` | `macqueen_confronted` | Hector MacQueen | Triggered when `mcqueen_letter` is in inventory |
| `conductor_intro.json` | `conductor_intro` | Conductor Pierre | Corridor flavour — no clue gating |

### Full game dialogues [FULL]

| File | id | NPC | Notes |
|------|----|-----|-------|
| `arbuthnot_intro.json` | `arbuthnot_intro` | Colonel Arbuthnot | Initial |
| `arbuthnot_pipe.json` | `arbuthnot_pipe` | Colonel Arbuthnot | Requires `pipe_cleaner` |
| `mary_debenham_intro.json` | `mary_debenham_intro` | Mary Debenham | Initial |
| `mary_debenham_watch.json` | `mary_debenham_watch` | Mary Debenham | Requires `broken_watch` |
| `princess_dragomiroff_intro.json` | `princess_dragomiroff_intro` | Princess Dragomiroff | Initial |
| `princess_handkerchief.json` | `princess_handkerchief` | Princess Dragomiroff | Requires `monogrammed_handkerchief` |

### Dialogue structure rules
- Each line must have either `text` (non-null) or `choices` (non-null).
- Choice lists: 2–8 entries. All `next_line` values must be valid zero-based indices.
- All `requires_clue` values must match an `id` in `src/data/clues/`.

Example (`macqueen_intro.json`):
```json
{
  "id": "macqueen_intro",
  "lines": [
    {
      "speaker": "Hector MacQueen",
      "text": "I've been Ratchett's secretary for two years. I handled all his correspondence.",
      "choices": null
    },
    {
      "speaker": "Player",
      "text": null,
      "choices": [
        {
          "label": "Ask about his relationship with Ratchett",
          "next_line": 2,
          "requires_clue": null
        },
        {
          "label": "Ask where he was last night",
          "next_line": 3,
          "requires_clue": null
        }
      ]
    },
    {
      "speaker": "Hector MacQueen",
      "text": "We were... professional. He paid well and asked no questions.",
      "choices": null
    },
    {
      "speaker": "Hector MacQueen",
      "text": "In my compartment. Alone. I have no alibi, if that's what you're asking.",
      "choices": null
    }
  ]
}
```

---

## Task 3.5 — Scene Manifest Files

**Directory:** `res://src/data/scenes/`  
**Schema ref:** `11_data_schemas.md §8`  
**Loaded by:** `SceneManager` on scene transition.

Scene manifests make the game fully data-driven — hotspot positions, clue placements, NPC dialogue routing, and navigation exits are all defined here, not in the Godot scene tree.

### MVP manifests (already created)

| File | id | Locations |
|------|----|-----------|
| `victims_compartment.json` | `victims_compartment` | 2 clue hotspots + door to corridor |
| `corridor.json` | `corridor` | Conductor NPC + 2 navigation doors |
| `macqueen_compartment.json` | `macqueen_compartment` | MacQueen NPC (clue-gated dialogue) + door back |

### Full game manifests [FULL]
`dining_car.json`, `andrenyi_compartment.json`, `arbuthnot_seat.json`, `luggage_car.json`

### Validation checklist per manifest
- [ ] `id` matches filename
- [ ] All `clue_id` values exist in `src/data/clues/`
- [ ] All `dialogue_id` values exist in `src/data/dialogues/`
- [ ] All `target_scene` values exist in `src/data/scenes/`
- [ ] All `suspect_id` values exist in `src/data/suspects/`
- [ ] No hotspot has all three of `clue_id`, `dialogue_id`, `target_scene` null simultaneously (would be a dead hotspot with only examine text — allowed but should be intentional)

---

## Phase 3 Checklist

- [ ] **[MVP]** 2 clue JSON files: `broken_watch.json`, `mcqueen_letter.json`
- [ ] **[MVP]** 2 suspect JSON files: `hector_macqueen.json` (culprit), `conductor_pierre.json`
- [ ] **[MVP]** 1 deduction JSON file: `macqueen_had_motive.json`
- [ ] **[MVP]** 3 dialogue JSON files: `macqueen_intro.json`, `macqueen_confronted.json`, `conductor_intro.json`
- [ ] **[MVP]** 3 scene manifest JSON files: `victims_compartment.json`, `corridor.json`, `macqueen_compartment.json`
- [ ] **[FULL]** Remaining 8 clues, 4 suspects, 4 deductions, 5 dialogues, 4 scene manifests
- [ ] Cross-reference integrity: every ID referenced across all files resolves to an existing file
