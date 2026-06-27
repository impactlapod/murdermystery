# Introduction & Glossary

## Introduction

A single-player murder mystery point-and-click adventure game built in the Godot game engine. The player investigates a crime scene by exploring locations, interacting with characters and objects, collecting clues, and piecing together evidence to identify the culprit. The game follows atomic design principles, enforces DRY code practices, and uses a centralized theming and constants system for all visual and gameplay values.

---

## Glossary

- **Game**: The murder mystery point-and-click application as a whole.
- **Player**: The human user controlling the protagonist investigator.
- **Scene**: A distinct Godot scene representing a location the Player can visit and explore.
- **Hotspot**: An interactive area or object within a Scene that the Player can click to trigger an action.
- **Inventory**: The persistent collection of Clue items held by the Player.
- **Clue**: An item or piece of information collected from a Hotspot and stored in the Inventory.
- **Dialogue**: A scripted conversation sequence between the Player and an NPC.
- **NPC**: A non-player character the Player can interact with during the investigation.
- **Evidence_Board**: The UI panel where the Player combines and reviews collected Clues to form Deductions.
- **Deduction**: A logical conclusion unlocked on the Evidence_Board when the required Clues are combined.
- **Accusation**: The Player's final selection of a suspect as the culprit.
- **GameState**: The singleton Autoload node that stores and persists all runtime game data.
- **Theme**: The centralized Godot Theme resource applied globally to all UI nodes.
- **Constants**: The centralized GDScript constants file (`res://src/core/constants.gd`) defining all shared numeric, string, and color values.
- **SceneManager**: The singleton Autoload node responsible for all Scene transitions.
- **DialogueManager**: The singleton Autoload node responsible for loading and advancing Dialogue sequences.
- **InventoryManager**: The singleton Autoload node responsible for adding, removing, and querying Clue items.
