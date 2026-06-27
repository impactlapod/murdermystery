# Requirement 5: Evidence Board and Deductions

**User Story:** As a Player, I want to combine clues on an evidence board, so that I can form deductions and progress toward solving the mystery.

## Acceptance Criteria

1. WHEN the Player opens the Evidence_Board, THE Evidence_Board SHALL display all currently collected Clues as draggable cards.
2. WHEN the Player drags one Clue card onto another Clue card (or a defined drop target), THE Evidence_Board SHALL evaluate whether the combined set of Clue IDs satisfies any defined Deduction rule.
3. WHEN the evaluated Clue combination satisfies a defined Deduction rule, THE Evidence_Board SHALL unlock and display the resulting Deduction, emit a `deduction_unlocked(deduction_id)` signal, and persist the Deduction in the GameState.
4. WHEN the evaluated Clue combination does not match any defined Deduction rule, THE Evidence_Board SHALL display a "no connection found" feedback message for 2 seconds, then remove it.
5. WHEN the Player attempts to unlock a Deduction that is already recorded in the GameState, THE Evidence_Board SHALL display a "already deduced" feedback message and SHALL NOT emit `deduction_unlocked` again.
6. THE Evidence_Board SHALL read all card sizes, connection line styles, and color values exclusively from Constants and the Theme resource.
