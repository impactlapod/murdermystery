# Requirement 8: Theming and Constants System

**User Story:** As a developer, I want all visual and numeric values defined in one place, so that the game can be restyled consistently without hunting for magic numbers across the codebase.

## Acceptance Criteria

1. THE Constants file (`res://src/core/constants.gd`) SHALL define all shared numeric values (timings, sizes, counts) as typed constants using `SCREAMING_SNAKE_CASE` names.
2. THE Theme resource (`res://src/ui/theme/main_theme.tres`) SHALL define all font, color, and style box values used by the UI.
3. WHEN a UI node requires a color, font size, margin, or padding, THE node SHALL reference the Theme resource rather than using inline overrides.
4. WHEN a numeric or string literal is referenced in two or more distinct scripts or scenes, THE scripts SHALL reference the corresponding entry in Constants rather than repeating the literal.
5. THE Game SHALL apply the Theme resource at the root viewport level so that all child UI nodes inherit it automatically.
6. IF any GDScript file in `res://src/` contains a hard-coded numeric or string literal that is not a local-only single-use value and is not a reference to Constants, THEN that literal SHALL be considered a policy violation detectable by static analysis or code review.
