# Requirement 3: Clue Collection and Inventory

**User Story:** As a Player, I want to collect clues and review them in my inventory, so that I can track what evidence I have gathered.

## Acceptance Criteria

1. THE InventoryManager SHALL store Clue items in a persistent collection such that all clues present before a `GameState.save()` call are present after a subsequent `GameState.load()` call.
2. WHEN a Clue is added via `InventoryManager.add_clue(clue_id)`, THE InventoryManager SHALL emit a `clue_added(clue_id)` signal.
3. IF `InventoryManager.add_clue(clue_id)` is called with an already-present clue_id, THEN THE InventoryManager SHALL not add a duplicate and SHALL emit no signal.
4. IF `InventoryManager.add_clue(clue_id)` is called with a clue_id not defined in the Clue data resource, THEN THE InventoryManager SHALL log an error and SHALL not modify the inventory.
5. WHEN the Player opens the Inventory UI, THE Inventory SHALL display all collected Clue items using their icon and name as defined in the Clue data resource; IF no Clues have been collected, THE Inventory SHALL display a "No evidence collected yet" placeholder message.
6. WHEN the Player clicks a Clue item in the Inventory UI, THE Inventory SHALL display the Clue's full description text; IF the Clue has no description defined, THE Inventory SHALL display a "No details available" fallback.
7. THE InventoryManager SHALL expose a `has_clue(clue_id)` method that returns a boolean without side effects.
8. THE Inventory UI SHALL apply layout spacing and font sizes exclusively from Constants and the Theme resource.
