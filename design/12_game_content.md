# Game Content: Murder on the Orient Express

This document defines the player-facing narrative, scene-by-scene experience, MVP scope, and full game scope. It is the source of truth for what the player sees and does — the "game designer's bible." All scenario data is expressed as JSON files in `src/data/` so the story can be modified without touching code.

---

## The Mystery

**Victim:** Samuel Ratchett — a ruthless American businessman found dead in his locked compartment.  
**Setting:** The Orient Express, snowbound in Yugoslavia, 1934.  
**Culprit (MVP):** Hector MacQueen — Ratchett's secretary, who secretly hated him.

The player is Hercule Poirot, called upon by the conductor to investigate before the police arrive.

---

## MVP Scope (3 Locations, 1 Deduction, 1 Suspect)

The MVP proves the full game loop works end-to-end:
- Player explores 3 locations
- Collects 2 clues
- Combines them on the Evidence Board to form 1 deduction
- Accuses the correct suspect to win

### MVP Locations

| # | Scene ID | Name | Purpose |
|---|----------|------|---------|
| 1 | `victims_compartment` | Victim's Compartment | Find the two clues |
| 2 | `corridor` | Train Corridor | Navigate between compartments, find one NPC |
| 3 | `macqueen_compartment` | MacQueen's Compartment | Talk to the suspect |

### MVP Clues (2)

| id | Name | Found In | How |
|----|------|----------|-----|
| `broken_watch` | Broken Watch | Victim's Compartment | Click hotspot on the floor |
| `mcqueen_letter` | MacQueen's Letter | Victim's Compartment | Click hotspot on the desk |

### MVP Deduction (1)

| id | Name | Required Clues |
|----|------|---------------|
| `macqueen_had_motive` | MacQueen Had Motive | `broken_watch` + `mcqueen_letter` |

`MIN_DEDUCTIONS_FOR_ACCUSATION = 1` in Constants for MVP.

### MVP Suspects (1 + 1 decoy)

| id | Name | Culprit |
|----|------|---------|
| `hector_macqueen` | Hector MacQueen | ✅ Yes |
| `conductor_pierre` | Conductor Pierre | No (decoy) |

### MVP Dialogues (2)

| id | NPC | Trigger | Clue-gated branch |
|----|-----|---------|------------------|
| `macqueen_intro` | MacQueen | Click MacQueen hotspot in his compartment | None |
| `macqueen_confronted` | MacQueen | Available after `mcqueen_letter` collected | Yes — shows accusation hint |

### MVP Win Condition
Player combines `broken_watch` + `mcqueen_letter` → unlocks `macqueen_had_motive` → accuses `hector_macqueen` → Victory.

### MVP Lose Condition
Player accuses `conductor_pierre` → Failure scene with hint.

---

## MVP Scene-by-Scene Player Experience

### Scene 1: Victim's Compartment (`victims_compartment`)

**The player starts here.**

The player sees a dark, cramped train compartment. Ratchett lies dead. The conductor has left the player to investigate.

**Hotspots:**
- `floor_near_body` → collects `broken_watch` → examine text: *"A pocket watch, stopped at 1:15. Was this when he died?"*
- `writing_desk` → collects `mcqueen_letter` → examine text: *"A crumpled letter. It's addressed to Ratchett — signed 'H.M.'"*
- `door_to_corridor` → navigates to `corridor`

**After collecting both clues:** Nothing forces the player forward — they can open the inventory, check the evidence board, or head to the corridor.

---

### Scene 2: Train Corridor (`corridor`)

A narrow passage between compartments. Dimly lit. The conductor passes by.

**Hotspots:**
- `conductor_pierre` (NPC) → dialogue: `conductor_intro` — Pierre nervously confirms he heard nothing unusual. No clue gating.
- `door_to_victims_compartment` → navigates back to `victims_compartment`
- `door_to_macqueen_compartment` → navigates to `macqueen_compartment`

**Purpose:** Pacing beat. The player must pass through here to reach MacQueen. The conductor dialogue is flavour — no clues, no deductions.

---

### Scene 3: MacQueen's Compartment (`macqueen_compartment`)

MacQueen sits rigidly, avoiding eye contact.

**Hotspots:**
- `macqueen_npc` → triggers dialogue:
  - If `mcqueen_letter` NOT in inventory: `macqueen_intro` — MacQueen is evasive but not panicked.
  - If `mcqueen_letter` IS in inventory: `macqueen_confronted` — the clue-gated branch appears, MacQueen becomes defensive.
- `door_to_corridor` → navigates back to `corridor`

**Purpose:** Payoff scene. The player confronts MacQueen. Talking to him is not required to solve the puzzle — the Evidence Board deduction alone is sufficient — but the confrontation adds narrative satisfaction.

---

## How to Make an Accusation (MVP Flow)

1. Player opens Evidence Board (button in HUD, available from any scene).
2. Drags `broken_watch` onto `mcqueen_letter` → `macqueen_had_motive` deduction unlocked.
3. Player opens Accusation UI (button in HUD).
4. Selects `Hector MacQueen` → clicks Confirm → Victory.
5. OR selects `Conductor Pierre` → clicks Confirm → Failure with hint.

---

## Full Game Scope (Post-MVP)

These locations and content exist in the full design but are NOT required for MVP.

### Additional Locations

| Scene ID | Name | Key Content |
|----------|------|-------------|
| `dining_car` | Dining Car | Find poison vial, talk to Princess Dragomiroff |
| `andrenyi_compartment` | Andrenyi Compartment | Find monogrammed handkerchief, evasive Count |
| `arbuthnot_seat` | Colonel's Seat | Find pipe cleaner, alibi conversation |
| `luggage_car` | Luggage Car | Find false beard, grease stain |

### Additional Clues (full game)
`poison_vial`, `monogrammed_handkerchief`, `pipe_cleaner`, `false_beard`, `grease_stain`, `train_ticket`, `victims_will`, `ratchett_dossier`

### Additional Deductions (full game)
`time_of_death_planted`, `disguise_used`, `multiple_conspirators`, `victim_identity`

### Additional Suspects (full game)
`colonel_arbuthnot`, `mary_debenham`, `princess_dragomiroff`, `count_andrenyi`, `countess_andrenyi`

`MIN_DEDUCTIONS_FOR_ACCUSATION = 3` for the full game.

---

## Design Principles for Content Authors

- **All scenario content lives in JSON.** No narrative text, clue names, or dialogue is hardcoded in GDScript.
- **Adding a new location** = add one `src/data/scenes/<scene_id>.json` manifest + one Godot scene file. No engine code changes.
- **Adding a new clue** = add one file to `src/data/clues/`. No engine code changes.
- **Adding a new deduction** = add one file to `src/data/deductions/`. No engine code changes.
- **Adding a new dialogue** = add one file to `src/data/dialogues/`. No engine code changes.
- **Changing the culprit** = change `is_culprit` in one suspect JSON file.
- **Changing the win threshold** = change `MIN_DEDUCTIONS_FOR_ACCUSATION` in `constants.gd` (one line).
