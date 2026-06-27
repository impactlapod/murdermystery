# Requirement 4: NPC Dialogue

**User Story:** As a Player, I want to converse with characters in the game, so that I can gather information and advance the investigation.

## Acceptance Criteria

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
