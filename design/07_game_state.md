# Requirement 7: Game State Persistence

**User Story:** As a Player, I want my progress to be saved, so that I can resume the game after closing the application.

## Acceptance Criteria

1. THE GameState SHALL serialize all runtime state — current Scene path (String), Inventory clue IDs (Array of Strings), unlocked Deduction IDs (Array of Strings), and completed Dialogue IDs (Array of Strings) — to a JSON file at the path defined in Constants.
2. WHEN the Player triggers a save action or a Scene transition occurs, THE GameState SHALL write the serialized state to disk and, on success, emit a `state_saved` signal.
3. IF a filesystem write error occurs during a save, THEN THE GameState SHALL log the error and SHALL NOT emit `state_saved`; the in-memory state SHALL remain unchanged.
4. WHEN the Game launches and a save file is present at the configured path, THE GameState SHALL deserialize and restore the saved state before the first Scene is loaded.
5. IF the save file is present but is missing any required field (`current_scene`, `inventory`, `deductions`, `dialogues`) or contains a value of the wrong type, THEN THE GameState SHALL log the error, delete the corrupt file, and initialize to the same default initial state as a first-time launch with no save file.
6. WHEN `GameState.load()` is called and no save file exists at the configured path, THE GameState SHALL return without modifying any in-memory state.
7. THE GameState SHALL expose `save()` and `load()` methods and SHALL NOT access the filesystem from any other node or script.
