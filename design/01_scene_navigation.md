# Requirement 1: Scene Navigation

**User Story:** As a Player, I want to navigate between different locations in the game world, so that I can explore the environment and gather clues.

## Acceptance Criteria

1. THE SceneManager SHALL maintain a stack of visited Scenes to support back-navigation.
2. WHEN the Player clicks a valid navigation Hotspot, THE SceneManager SHALL transition to the target Scene within 500ms.
3. WHEN a Scene transition is triggered, THE SceneManager SHALL emit a `scene_changed` signal carrying the target scene path.
4. IF the target Scene resource fails to load, THEN THE SceneManager SHALL log the error and remain on the current Scene without modifying the navigation stack.
5. WHILE a Scene transition animation is playing, THE SceneManager SHALL disable all Hotspot input to prevent double-triggering.
6. THE SceneManager SHALL provide a `go_back()` method that navigates to the previously visited Scene when the back-navigation stack is non-empty.
7. WHEN `go_back()` is called and the back-navigation stack is empty, THE SceneManager SHALL take no action and SHALL NOT emit a `scene_changed` signal.
