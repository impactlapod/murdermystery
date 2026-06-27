# Implementation Plan Overview

This directory contains the ordered implementation plan for Murder on the Orient Express — a 2D point-and-click mystery game built in Godot 4. Each phase file is self-contained and lists its tasks, dependencies, and acceptance criteria references.

## Phase Order

| Phase | File | Description |
|-------|------|-------------|
| 1 | `01_foundation.md` | Project settings, constants, theme resource, autoload registration |
| 2 | `02_core_singletons.md` | GameState, SceneManager (+ manifest loader), InventoryManager, DialogueManager, CursorManager |
| 3 | `03_game_data.md` | MVP + full-game JSON data files (clues, suspects, dialogues, deductions, scene manifests) |
| 4 | `04_atoms.md` | Hotspot (Area2D), ClueIcon, DialogueLine atomic components |
| 5 | `05_molecules.md` | ClueCard, DialogueChoice, SuspectEntry molecule components |
| 6 | `06_organisms.md` | InventoryPanel, DialogueBox, EvidenceBoard, AccusationUI organisms |
| 7 | `07_scenes.md` | MainMenu, generic InvestigationScene (data-driven), Victory, Failure |
| 8 | `08_integration.md` | End-to-end wiring, transition animation, save/load, guardrail audit, placeholder art |
| — | `09_2d_specifics.md` | 2D conventions: node types, CanvasLayer rules, cursor system, z-index, coordinate system |

## MVP Scope

The MVP is fully playable with:
- **3 locations:** Victim's Compartment, Corridor, MacQueen's Compartment
- **2 clues:** `broken_watch`, `mcqueen_letter`
- **1 deduction:** `macqueen_had_motive`
- **2 suspects:** MacQueen (culprit), Conductor Pierre (decoy)
- **3 dialogues:** `macqueen_intro`, `macqueen_confronted`, `conductor_intro`

Full game expands to 7 locations, 10 clues, 5 deductions, 6 suspects. All scenario data is in JSON — no code changes needed to expand content.

## Key Architectural Decisions

- **One generic `InvestigationScene`** handles all locations. It reads a scene manifest JSON at runtime and spawns hotspots/NPCs dynamically. Adding a new location = add one JSON file.
- **`SceneManager.go_to_scene_id(id)`** translates manifest IDs to `res://` paths. Hotspots and manifests never store hardcoded engine paths.
- **`CanvasLayer` is mandatory** for all HUD/UI elements in game scenes. Direct `Control` children of `Node2D` will not render correctly.
- **`CursorManager`** is a dedicated Autoload that changes cursor texture (examine/talk/navigate/wait) based on hotspot context.

## Dependency Rules

- Each phase depends on all prior phases being complete.
- Within a phase, tasks marked with `[DEPENDS ON: X]` must follow task X.
- `09_2d_specifics.md` applies across all phases — read it before implementing anything in Phases 4–7.

## Definition of Done (per task)

A task is complete when:
1. File(s) exist at the correct path per `design/09_architecture.md`.
2. Implementation satisfies all referenced acceptance criteria.
3. No guardrail rules in `design/10_guardrails.md` are violated.
4. The script contains a top-level comment stating its single responsibility.
5. No script exceeds 200 non-blank non-comment lines (CP-05).

## Key References

| Document | Purpose |
|----------|---------|
| `design/00_intro_glossary.md` | Term definitions |
| `design/09_architecture.md` | Folder structure and naming conventions |
| `design/10_guardrails.md` | All constraints and policy violations |
| `design/11_data_schemas.md` | JSON schema for every data file type |
| `design/12_game_content.md` | Scene-by-scene player experience, MVP definition |
| `plan/09_2d_specifics.md` | 2D node rules, cursor, CanvasLayer, coordinates |
