# Requirements Document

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
- **Constants**: The centralized GDScript constants file (res://src/core/constants.gd) defining all shared numeric, string, and color values.
- **SceneManager**: The singleton Autoload node responsible for all Scene transitions.
- **DialogueManager**: The singleton Autoload node responsible for loading and advancing Dialogue sequences.
- **InventoryManager**: The singleton Autoload node responsible for adding, removing, and querying Clue items.

---

## Requirements

### Requirement 1: Scene Navigation (REFINED)

**User Story:** As a Player, I want to navigate between different locations in the game world, so that I can explore the environment and gather clues.

#### Acceptance Criteria

1. THE SceneManager SHALL maintain a stack of visited Scenes to support back-navigation.
2. WHEN the Player clicks a valid navigation Hotspot, THE SceneManager SHALL transition to the target Scene within 500ms.
3. WHEN a Scene transition is triggered, THE SceneManager SHALL emit a `scene_changed` signal carrying the target scene path.
4. IF the target Scene resource fails to load, THEN THE SceneManager SHALL log the error and remain on the current Scene without modifying the navigation stack.
5. WHILE a Scene transition animation is playing, THE SceneManager SHALL disable all Hotspot input to prevent double-triggering.
6. THE SceneManager SHALL provide a `go_back()` method that navigates to the previously visited Scene when the back-navigation stack is non-empty.
7. WHEN `go_back()` is called and the back-navigation stack is empty, THE SceneManager SHALL take no action and SHALL NOT emit a `scene_changed` signal.

---

### Requirement 2: Hotspot Interaction (REFINED)

**User Story:** As a Player, I want to click on objects and areas within a scene, so that I can examine them and discover clues or trigger events.

#### Acceptance Criteria

1. WHEN the Player clicks within a Hotspot's collision area, THE Hotspot SHALL emit an `interacted` signal.
2. WHEN the Player's cursor enters a Hotspot collision area, THE Hotspot SHALL display a highlight visual state defined in the Theme.
3. WHEN the Player's cursor exits a Hotspot collision area, THE Hotspot SHALL revert to its default visual state.
4. WHEN a Hotspot is interacted with and it contains a collectible Clue, THE Hotspot SHALL notify the InventoryManager to add the Clue.
5. WHEN a Hotspot is interacted with and it is configured as a navigation trigger, THE Hotspot SHALL notify the SceneManager to transition to the configured target Scene.
6. WHEN a Hotspot is interacted with and it is configured as a dialogue trigger, THE Hotspot SHALL notify the DialogueManager to start the configured Dialogue sequence.
7. WHEN a Hotspot is configured with more than one action type (Clue, Dialogue, Navigation), THE Hotspot SHALL resolve actions in priority order: Clue collection first, then Dialogue, then Navigation.
8. WHEN a Hotspot has no Clue, Dialogue, or Navigation configured, THEN interacting with it SHALL display the Hotspot's examine text in the scene's description label and produce no other side effect.
9. IF a Hotspot has already been fully interacted with (its Clue collected or one-time action completed), THEN THE Hotspot SHALL display an exhausted visual state persisted in GameState; hover highlight SHALL still apply, but the primary action SHALL be suppressed.
10. THE Hotspot SHALL read all size, color, and timing values exclusively from Constants and the Theme resource.

---

### Requirement 3: Clue Collection and Inventory (REFINED)

**User Story:** As a Player, I want to collect clues and review them in my inventory, so that I can track what evidence I have gathered.

#### Acceptance Criteria

1. THE InventoryManager SHALL store Clue items in a persistent collection such that all clues present before a `GameState.save()` call are present after a subsequent `GameState.load()` call.
2. WHEN a Clue is added via `InventoryManager.add_clue(clue_id)`, THE InventoryManager SHALL emit a `clue_added(clue_id)` signal.
3. IF `InventoryManager.add_clue(clue_id)` is called with an already-present clue_id, THEN THE InventoryManager SHALL not add a duplicate and SHALL emit no signal.
4. IF `InventoryManager.add_clue(clue_id)` is called with a clue_id not defined in the Clue data resource, THEN THE InventoryManager SHALL log an error and SHALL not modify the inventory.
5. WHEN the Player opens the Inventory UI, THE Inventory SHALL display all collected Clue items using their icon and name as defined in the Clue data resource; IF no Clues have been collected, THE Inventory SHALL display a "No evidence collected yet" placeholder message.
6. WHEN the Player clicks a Clue item in the Inventory UI, THE Inventory SHALL display the Clue's full description text; IF the Clue has no description defined, THE Inventory SHALL display a "No details available" fallback.
7. THE InventoryManager SHALL expose a `has_clue(clue_id)` method that returns a boolean without side effects.
8. THE Inventory UI SHALL apply layout spacing and font sizes exclusively from Constants and the Theme resource.

---

### Requirement 4: NPC Dialogue (REFINED)

**User Story:** As a Player, I want to converse with characters in the game, so that I can gather information and advance the investigation.

#### Acceptance Criteria

1. THE DialogueManager SHALL load Dialogue data from a structured JSON or GDScript resource file identified by a dialogue_id.
2. WHEN a Dialogue sequence is started via `DialogueManager.start(dialogue_id)`, THE DialogueManager SHALL display the first line of dialogue in the Dialogue UI.
3. WHEN the Player advances a Dialogue line and a subsequent line exists, THE DialogueManager SHALL display the next line.
4. WHEN the Player advances the final line of a Dialogue sequence, THE DialogueManager SHALL close the Dialogue UI and emit a `dialogue_finished(dialogue_id)` signal.
5. WHERE a Dialogue line contains a player choice, THE DialogueManager SHALL display between 2 and 8 choice options and wait for the Player's selection before advancing.
6. WHEN a Dialogue line is associated with a Clue unlock condition and the required Clue is present in the Inventory, THE DialogueManager SHALL include the associated dialogue branch as a selectable option in the choice list.
7. IF a Dialogue line is associated with a Clue unlock condition and the required Clue is NOT present in the Inventory, THEN THE DialogueManager SHALL not display the associated dialogue branch in the choice list.
8. IF `DialogueManager.start(dialogue_id)` is called with an unrecognized dialogue_id, THEN THE DialogueManager SHALL log an error and not open the Dialogue UI.
9. IF a Dialogue branch references a Clue ID not defined in the Clue data resource, THEN THE DialogueManager SHALL treat the condition as unsatisfied and not display the branch.
10. THE Dialogue UI SHALL apply all font sizes, colors, and panel dimensions exclusively from the Theme resource.

---

### Requirement 5: Evidence Board and Deductions (REFINED)

**User Story:** As a Player, I want to combine clues on an evidence board, so that I can form deductions and progress toward solving the mystery.

#### Acceptance Criteria

1. WHEN the Player opens the Evidence_Board, THE Evidence_Board SHALL display all currently collected Clues as draggable cards.
2. WHEN the Player drags one Clue card onto another Clue card (or a defined drop target), THE Evidence_Board SHALL evaluate whether the combined set of Clue IDs satisfies any defined Deduction rule.
3. WHEN the evaluated Clue combination satisfies a defined Deduction rule, THE Evidence_Board SHALL unlock and display the resulting Deduction, emit a `deduction_unlocked(deduction_id)` signal, and persist the Deduction in the GameState.
4. WHEN the evaluated Clue combination does not match any defined Deduction rule, THE Evidence_Board SHALL display a "no connection found" feedback message for 2 seconds, then remove it.
5. WHEN the Player attempts to unlock a Deduction that is already recorded in the GameState, THE Evidence_Board SHALL display a "already deduced" feedback message and SHALL NOT emit `deduction_unlocked` again.
6. THE Evidence_Board SHALL read all card sizes, connection line styles, and color values exclusively from Constants and the Theme resource.

---

### Requirement 6: Accusation and Win/Loss Condition (REFINED)

**User Story:** As a Player, I want to accuse a suspect at the end of my investigation, so that I can find out if I solved the mystery correctly.

#### Acceptance Criteria

1. WHEN the Player initiates an Accusation, THE Game SHALL open the Accusation UI and present a selectable list of all suspects defined in the GameState.
2. IF the Player has not yet unlocked the minimum required number of Deductions defined in Constants, THEN THE Accusation UI SHALL disable the confirm button and display a message stating how many more Deductions are required before an Accusation can be submitted.
3. WHEN the Player selects a suspect and confirms the Accusation, THE Game SHALL compare the selected suspect_id against the culprit_id stored in the GameState.
4. WHEN the accused suspect_id matches the culprit_id, THE SceneManager SHALL transition to the victory Scene, which SHALL display the culprit's name and a resolution narrative of at least one sentence.
5. WHEN the accused suspect_id does not match the culprit_id, THE SceneManager SHALL transition to the failure Scene, which SHALL display a single hint referencing one uncollected or undeduced piece of evidence that points toward the correct culprit.
6. WHEN the Accusation outcome (victory or failure) Scene is displayed, THE Game SHALL disable all further Accusation attempts for the current game session.
7. THE Accusation UI SHALL apply all typography, spacing, and color values exclusively from the Theme resource.

---

### Requirement 7: Game State Persistence (REFINED)

**User Story:** As a Player, I want my progress to be saved, so that I can resume the game after closing the application.

#### Acceptance Criteria

1. THE GameState SHALL serialize all runtime state — current Scene path (String), Inventory clue IDs (Array of Strings), unlocked Deduction IDs (Array of Strings), and completed Dialogue IDs (Array of Strings) — to a JSON file at the path defined in Constants.
2. WHEN the Player triggers a save action or a Scene transition occurs, THE GameState SHALL write the serialized state to disk and, on success, emit a `state_saved` signal.
3. IF a filesystem write error occurs during a save, THEN THE GameState SHALL log the error and SHALL NOT emit `state_saved`; the in-memory state SHALL remain unchanged.
4. WHEN the Game launches and a save file is present at the configured path, THE GameState SHALL deserialize and restore the saved state before the first Scene is loaded.
5. IF the save file is present but is missing any required field (current_scene, inventory, deductions, dialogues) or contains a value of the wrong type, THEN THE GameState SHALL log the error, delete the corrupt file, and initialize to the same default initial state as a first-time launch with no save file.
6. WHEN `GameState.load()` is called and no save file exists at the configured path, THE GameState SHALL return without modifying any in-memory state.
7. THE GameState SHALL expose `save()` and `load()` methods and SHALL NOT access the filesystem from any other node or script.

---

### Requirement 8: Theming and Constants System (REFINED)

**User Story:** As a developer, I want all visual and numeric values defined in one place, so that the game can be restyled consistently without hunting for magic numbers across the codebase.

#### Acceptance Criteria

1. THE Constants file (res://src/core/constants.gd) SHALL define all shared numeric values (timings, sizes, counts) as typed constants using SCREAMING_SNAKE_CASE names.
2. THE Theme resource (res://src/ui/theme/main_theme.tres) SHALL define all font, color, and style box values used by the UI.
3. WHEN a UI node requires a color, font size, margin, or padding, THE node SHALL reference the Theme resource rather than using inline overrides.
4. WHEN a numeric or string literal is referenced in two or more distinct scripts or scenes, THE scripts SHALL reference the corresponding entry in Constants rather than repeating the literal.
5. THE Game SHALL apply the Theme resource at the root viewport level so that all child UI nodes inherit it automatically.
6. IF any GDScript file in res://src/ contains a hard-coded numeric or string literal that is not a local-only single-use value and is not a reference to Constants, THEN that literal SHALL be considered a policy violation detectable by static analysis or code review.

---

### Requirement 9: Atomic Scene and Script Architecture (REFINED)

**User Story:** As a developer, I want scenes and scripts to follow atomic, single-responsibility principles, so that the codebase remains maintainable and free of duplication.

#### Acceptance Criteria

1. THE Game SHALL organize scenes into atomic categories — atoms (a single Control or Node2D with one exported property set), molecules (two to five atom instances composed into a reusable component), organisms (one or more molecules forming a complete UI section), and game-scenes (one organism or more arranged in a playable location) — and each scene file SHALL reside in a directory named after its category.
2. WHEN a UI element is needed in more than one context, THE developer SHALL create a reusable atomic scene rather than duplicating the node tree.
3. IF two scripts contain a method with the same name, the same parameter signature, and equivalent logical output for identical inputs, THEN the shared behavior SHALL be extracted into a common base class or utility Autoload and the duplicate method SHALL be removed.
4. WHEN a script's non-blank, non-comment line count exceeds 200, THE developer SHALL refactor it by extracting responsibilities into focused helper scripts or sub-nodes, each of which addresses a single identifiable responsibility stated in a script-level comment.
5. THE Game's Autoload singletons (GameState, SceneManager, DialogueManager, InventoryManager) SHALL each be responsible for exactly one domain.
6. IF any Autoload singleton calls a method on or reads a property of another Autoload singleton directly (rather than via a signal), THEN that call SHALL be considered a policy violation.
