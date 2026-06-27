# Phase 8: Integration and Polish

Wire all systems together, verify end-to-end flows, implement transition animations, and ensure all guardrails are enforced. This phase produces a playable, complete game loop.

**Design refs:** All design docs  
**Guardrail refs:** All guardrails in `10_guardrails.md`

---

## Task 8.1 — Scene Transition Animation

**File:** `res://src/core/scene_manager.gd` (update)

Implement the full transition animation described in `02_core_singletons.md §Task 2.2`:

- Add a `ColorRect` overlay (full viewport size, color `#000000`) as a direct child of the root viewport via `get_tree().root`.
- On `go_to()`: create a `Tween`, fade overlay alpha `0 → 1` over `Constants.SCENE_TRANSITION_DURATION`, swap scene, fade `1 → 0`.
- `_transitioning` is `true` from fade-start to fade-complete.
- Verify total duration stays within `Constants.TRANSITION_MAX_MS` ms. (Req 1.2)

---

## Task 8.2 — End-to-End Save/Load Flow

Verify the complete save/load cycle works across a full session:

1. Start new game → `GameState.reset()` → `SceneManager.go_to(orient_express)`.
2. Collect a clue → `InventoryManager.add_clue()` → `GameState.save()` auto-triggered.
3. Close and reopen game → `GameState.load()` → confirm inventory is restored.
4. Load resumes at correct scene (`GameState.current_scene`).
5. Corrupt the save file manually → confirm GameState deletes it and starts fresh. (Req 7.5, DI-06)

**Files to verify:** `game_state.gd`, `scene_manager.gd`, `main_menu.gd`

---

## Task 8.3 — Full Dialogue Flow Verification

Verify the complete dialogue path:

1. Player clicks NPC Hotspot → `DialogueManager.start("macqueen_intro")` → `DialogueBox` appears.
2. Player advances through lines.
3. Player reaches a choice line → 2 choices shown (no clue required).
4. Player collects `mcqueen_letter` clue → re-enters dialogue `macqueen_confronted` → 3 choices shown (clue-gated branch now visible). (Req 4.6)
5. Player advances to final line → `DialogueBox` hides, `dialogue_finished` emitted, `GameState.dialogues` updated.

---

## Task 8.4 — Evidence Board Deduction Flow Verification

Verify drag-and-drop deduction:

1. Collect `mcqueen_letter` and `ratchett_dossier`.
2. Open Evidence Board → both clue cards visible. (Req 5.1)
3. Drag `mcqueen_letter` onto `ratchett_dossier` → deduction `macqueen_had_access` unlocked. (Req 5.3)
4. Attempt same drag again → "already deduced" feedback, no second signal. (Req 5.5, DI-05)
5. Drag two unrelated clues → "no connection found" feedback for 2 seconds. (Req 5.4)

---

## Task 8.5 — Accusation Flow Verification

Verify the full accusation path:

1. With fewer than 3 deductions: open AccusationUI → confirm button disabled, warning message shown. (Req 6.2, IG-04)
2. Unlock 3+ deductions → confirm button enabled.
3. Select wrong suspect → confirm → Failure scene shown with hint. (Req 6.5)
4. Return to menu → reset → try again.
5. Select `hector_macqueen` → confirm → Victory scene shown with culprit name + narrative. (Req 6.4)
6. After win: `GameState.accusation_made = true` → navigate away and back → AccusationUI disabled. (IG-03, Req 6.6)

---

## Task 8.6 — Guardrail Audit

Walk through every rule in `10_guardrails.md` and verify each is enforced:

### Input guardrails
- [ ] IG-01: Hotspot input ignored during scene transition — test by queuing rapid clicks during fade
- [ ] IG-02: Exhausted hotspot suppresses action — test by collecting clue, clicking hotspot again
- [ ] IG-03: Accusation UI disabled after outcome — verify `accusation_made` flag persists and disables UI
- [ ] IG-04: Accusation confirm disabled below deduction threshold — verify count message is accurate

### Data integrity
- [ ] DI-01: Duplicate clue not added — call `add_clue` twice with same ID, verify inventory length
- [ ] DI-02: Invalid clue ID rejected — call `add_clue("nonexistent")`, verify inventory unchanged
- [ ] DI-03: Unknown dialogue ID rejected — call `DialogueManager.start("fake_id")`, verify no UI opens
- [ ] DI-04: Clue-gated branch with invalid clue ID — verify branch does not appear in choices
- [ ] DI-05: Deduction re-unlock blocked — attempt same combination twice, verify signal count = 1
- [ ] DI-06: Corrupt save handled — manually corrupt `user://save.json`, verify clean reset on load

### Error handling
- [ ] EH-01: Failed scene load stays on current scene — point `go_to()` at a nonexistent path
- [ ] EH-04: Save write failure logged — simulate by making save path unwritable (test environment)
- [ ] EH-06: Load with no save file does nothing — delete save file, call `GameState.load()`

### Code policy (review, not runtime)
- [ ] CP-01: No hard-coded literals in `res://src/` — grep for bare numbers/strings not referencing Constants
- [ ] CP-02: No inline Theme overrides — inspect all `.tscn` files for inline color/font_size overrides
- [ ] CP-03: No direct cross-singleton method calls (except DialogueManager → InventoryManager.has_clue)
- [ ] CP-05: No script exceeds 200 non-blank non-comment lines
- [ ] CP-06: No filesystem access outside `game_state.gd`

---

## Task 8.7 — Constants Additions

Add the following to `constants.gd` if not already present (identified during Phases 4–7):

```gdscript
const GAME_START_SCENE: String = "res://src/scenes/orient_express/orient_express.tscn"
const VICTORY_SCENE: String = "res://src/scenes/victory/victory.tscn"
const FAILURE_SCENE: String = "res://src/scenes/failure/failure.tscn"

# Culprit hint clues (for failure scene logic)
const CULPRIT_HINT_CLUES: Array[String] = ["mcqueen_letter", "ratchett_dossier"]
const CULPRIT_HINT_DEDUCTION: String = "macqueen_had_access"
```

---

## Task 8.8 — Placeholder Art Pass

Replace `.gitkeep` files in `assets/` with actual placeholder assets:

- **Backgrounds:** A single solid-color or simple gradient image for each scene background (can be a `1×1` pixel scaled up).
- **Character portraits:** A labeled placeholder `256×256` image per suspect.
- **Clue icons:** A labeled placeholder `64×64` image per clue.

This is the minimum needed to run the game visually without missing texture errors.

---

## Phase 8 Checklist

- [ ] Scene transition fade animation working and within 500ms total
- [ ] Save/load round-trip verified including corrupt file recovery
- [ ] Full dialogue flow verified with clue-gated branch
- [ ] Evidence board drag-and-drop deduction verified
- [ ] Accusation flow verified for both win and loss paths
- [ ] All 19 guardrail items audited and passing
- [ ] Constants file complete with all scene paths and hint references
- [ ] Placeholder art in place — no missing texture errors on launch
- [ ] Game launches, plays through to a victory or failure, and returns to main menu
