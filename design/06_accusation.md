# Requirement 6: Accusation and Win/Loss Condition

**User Story:** As a Player, I want to accuse a suspect at the end of my investigation, so that I can find out if I solved the mystery correctly.

## Acceptance Criteria

1. WHEN the Player initiates an Accusation, THE Game SHALL open the Accusation UI and present a selectable list of all suspects defined in the GameState.
2. IF the Player has not yet unlocked the minimum required number of Deductions defined in Constants, THEN THE Accusation UI SHALL disable the confirm button and display a message stating how many more Deductions are required before an Accusation can be submitted.
3. WHEN the Player selects a suspect and confirms the Accusation, THE Game SHALL compare the selected suspect_id against the culprit_id stored in the GameState.
4. WHEN the accused suspect_id matches the culprit_id, THE SceneManager SHALL transition to the victory Scene, which SHALL display the culprit's name and a resolution narrative of at least one sentence.
5. WHEN the accused suspect_id does not match the culprit_id, THE SceneManager SHALL transition to the failure Scene, which SHALL display a single hint referencing one uncollected or undeduced piece of evidence that points toward the correct culprit.
6. WHEN the Accusation outcome (victory or failure) Scene is displayed, THE Game SHALL disable all further Accusation attempts for the current game session.
7. THE Accusation UI SHALL apply all typography, spacing, and color values exclusively from the Theme resource.
