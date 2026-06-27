# Guardrails

This document consolidates all constraints, policy violations, error handling contracts, and defensive rules defined across the requirements. Each entry references its source requirement and describes the invariant that must hold at runtime or be enforceable via static analysis or code review.

---

## 1. Input Guardrails

These rules prevent unintended or duplicate input from reaching game systems.

| ID | Rule | Source |
|----|------|--------|
| IG-01 | WHILE a Scene transition animation is playing, ALL Hotspot input SHALL be disabled to prevent double-triggering. | Req 1.5 |
| IG-02 | IF a Hotspot has already been fully interacted with (Clue collected or one-time action completed), the primary action SHALL be suppressed on subsequent interactions; hover highlight remains active. | Req 2.9 |
| IG-03 | WHEN the Accusation outcome Scene is displayed, ALL further Accusation attempts SHALL be disabled for the current game session. | Req 6.6 |
| IG-04 | IF the minimum required Deduction count (defined in Constants) has not been reached, the Accusation confirm button SHALL be disabled. | Req 6.2 |

---

## 2. Data Integrity Guardrails

These rules prevent corrupt, duplicate, or undefined data from entering game systems.

| ID | Rule | Source |
|----|------|--------|
| DI-01 | IF `InventoryManager.add_clue(clue_id)` is called with an already-present `clue_id`, no duplicate SHALL be added and no signal SHALL be emitted. | Req 3.3 |
| DI-02 | IF `InventoryManager.add_clue(clue_id)` is called with a `clue_id` not defined in the Clue data resource, the inventory SHALL NOT be modified. | Req 3.4 |
| DI-03 | IF `DialogueManager.start(dialogue_id)` is called with an unrecognized `dialogue_id`, the Dialogue UI SHALL NOT open. | Req 4.8 |
| DI-04 | IF a Dialogue branch references a Clue ID not defined in the Clue data resource, the branch SHALL be treated as unsatisfied and SHALL NOT be displayed. | Req 4.9 |
| DI-05 | WHEN a Deduction that is already recorded in GameState is attempted again, `deduction_unlocked` SHALL NOT be emitted a second time. | Req 5.5 |
| DI-06 | IF the save file is present but missing any required field (`current_scene`, `inventory`, `deductions`, `dialogues`) or contains a wrong-type value, THE GameState SHALL delete the corrupt file and initialize to default state. | Req 7.5 |

---

## 3. Error Handling Contracts

These rules define what the system must do when something goes wrong — what gets logged, what emits no signal, and what resets state.

| ID | Rule | Source |
|----|------|--------|
| EH-01 | IF a target Scene resource fails to load, THE SceneManager SHALL log the error and remain on the current Scene; the navigation stack SHALL NOT be modified. | Req 1.4 |
| EH-02 | IF `InventoryManager.add_clue(clue_id)` is called with an undefined `clue_id`, THE InventoryManager SHALL log an error. | Req 3.4 |
| EH-03 | IF `DialogueManager.start(dialogue_id)` is called with an unrecognized `dialogue_id`, THE DialogueManager SHALL log an error. | Req 4.8 |
| EH-04 | IF a filesystem write error occurs during a save, THE GameState SHALL log the error and SHALL NOT emit `state_saved`; in-memory state SHALL remain unchanged. | Req 7.3 |
| EH-05 | IF the save file is corrupt or invalid, THE GameState SHALL log the error before deleting the file and resetting to default state. | Req 7.5 |
| EH-06 | WHEN `GameState.load()` is called and no save file exists, THE GameState SHALL return without modifying any in-memory state. | Req 7.6 |

---

## 4. Code Policy Violations

These are structural rules enforceable via static analysis or code review. Violating any of these SHALL be treated as a defect.

| ID | Rule | Source |
|----|------|--------|
| CP-01 | IF any GDScript file in `res://src/` contains a hard-coded numeric or string literal that is not a local-only single-use value and is not a reference to Constants, THAT literal is a policy violation. | Req 8.6 |
| CP-02 | IF any UI node overrides a color, font size, margin, or padding inline rather than referencing the Theme resource, THAT override is a policy violation. | Req 8.3 |
| CP-03 | IF any Autoload singleton calls a method on or reads a property of another Autoload singleton directly (rather than via a signal), THAT call is a policy violation. | Req 9.6 |
| CP-04 | IF two scripts contain a method with the same name, the same parameter signature, and equivalent logical output for identical inputs, THAT duplication is a policy violation; the shared behavior SHALL be extracted into a base class or utility Autoload. | Req 9.3 |
| CP-05 | IF a script's non-blank, non-comment line count exceeds 200, THAT script requires refactoring into focused helper scripts or sub-nodes. | Req 9.4 |
| CP-06 | IF any node or script outside of GameState accesses the filesystem directly, THAT access is a policy violation. | Req 7.7 |

---

## 5. Singleton Responsibility Boundaries

Each Autoload singleton is responsible for exactly one domain. Cross-domain coupling via direct method calls is forbidden (see CP-03).

| Singleton | Sole Responsibility |
|-----------|-------------------|
| `GameState` | Storing, serializing, and deserializing all runtime state. Filesystem access is exclusive to this singleton. |
| `SceneManager` | All Scene transitions, the back-navigation stack, and the scene manifest registry. |
| `DialogueManager` | Loading, advancing, and closing Dialogue sequences. |
| `InventoryManager` | Adding, removing, and querying Clue items in the Inventory. |
| `CursorManager` | Setting cursor texture based on hover context (examine, talk, navigate, wait, default). |

---

## 6. Signal Contract Summary

These signals are the approved inter-system communication channel. Direct method calls between the singletons listed below are policy violations (CP-03).

| Signal | Emitted By | Condition |
|--------|-----------|-----------|
| `scene_changed(target_path)` | SceneManager | Every successful Scene transition |
| `clue_added(clue_id)` | InventoryManager | A new, valid Clue is added |
| `dialogue_finished(dialogue_id)` | DialogueManager | The final Dialogue line is advanced |
| `deduction_unlocked(deduction_id)` | Evidence_Board | A new Deduction rule is satisfied |
| `state_saved` | GameState | A save write completes without error |

---

## 7. UI Fallback Contracts

These rules define what the UI must display when data is absent or incomplete.

| ID | Condition | Required Fallback |
|----|-----------|-------------------|
| UF-01 | Inventory opened with zero collected Clues | Display "No evidence collected yet" |
| UF-02 | Clue item has no description defined | Display "No details available" |
| UF-03 | Hotspot has no Clue, Dialogue, or Navigation configured | Display the Hotspot's examine text in the scene description label; no other side effect |
| UF-04 | Accusation confirm disabled due to insufficient Deductions | Display message stating how many more Deductions are required |
| UF-05 | Failure Scene displayed | Display one hint referencing an uncollected or undeduced piece of evidence pointing to the correct culprit |
