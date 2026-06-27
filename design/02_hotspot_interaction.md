# Requirement 2: Hotspot Interaction

**User Story:** As a Player, I want to click on objects and areas within a scene, so that I can examine them and discover clues or trigger events.

## Acceptance Criteria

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
