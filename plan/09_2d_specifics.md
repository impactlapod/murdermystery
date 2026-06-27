# 2D Point-and-Click Specifics

This document covers conventions, node type rules, cursor behaviour, and coordinate system decisions specific to a 2D point-and-click game in Godot 4. All implementors must read this before working on scenes or atoms.

---

## 1. Node Type Rules

### World vs UI layer
Point-and-click games mix a 2D world (backgrounds, hotspots) with UI panels (inventory, dialogue box). These must be kept in separate layers or they will interfere with z-ordering and input.

| What | Node type | Why |
|------|-----------|-----|
| Background image | `TextureRect` inside `Node2D` root | Scales with viewport, part of world |
| Hotspot (interactive area) | `Area2D` with `CollisionShape2D` | Receives `input_event`, part of world |
| NPC sprite | `Sprite2D` inside `Area2D` | Part of world, collidable |
| HUD (toolbar, labels, panels) | `CanvasLayer` (layer = 1) | Always renders on top of all Node2D content |
| Dialogue box | `PanelContainer` inside `CanvasLayer` | UI, must be above world |
| Inventory panel | `PanelContainer` inside `CanvasLayer` | UI, must be above world |
| Evidence board | `PanelContainer` inside `CanvasLayer` | UI, must be above world |
| Scene transition overlay | `ColorRect` added to `get_tree().root` | Must be topmost, above all CanvasLayers |
| Cursor | `CanvasLayer` (layer = 10) with `Sprite2D` | Must render above everything |

**Rule:** Never place UI nodes (`Control`, `PanelContainer`, etc.) as direct children of `Node2D` without a `CanvasLayer` between them. They will not render correctly.

---

## 2. Viewport and Coordinate System

- **Target resolution:** 1280 × 720 (16:9). Set in `project.godot`.
- **Stretch mode:** `canvas_items` with `expand` aspect. This scales the game to any window size while preserving aspect ratio.
- **Origin (0, 0):** top-left corner of the viewport.
- **Positive Y:** downward (standard Godot 2D).
- **Hotspot positions** in scene manifests use pixel coordinates relative to the 1280×720 canvas.

```
project.godot settings:
display/window/size/viewport_width = 1280
display/window/size/viewport_height = 720
display/window/stretch/mode = "canvas_items"
display/window/stretch/aspect = "expand"
```

---

## 3. Cursor System

Point-and-click games require a custom cursor that changes shape based on context. This is a first-class feature, not an afterthought.

### Task: CursorManager (add to Phase 2 as Task 2.5)

**File:** `res://src/core/cursor_manager.gd`  
**Registered as Autoload:** `CursorManager`

**Single responsibility:** Manage cursor texture based on context (default, hover, examine, navigate, talk).

### Cursor states

| State | When active | Visual |
|-------|-------------|--------|
| `default` | No hotspot under cursor | Arrow or magnifying glass |
| `examine` | Hovering a clue/examine hotspot | Magnifying glass with highlight |
| `talk` | Hovering an NPC hotspot | Speech bubble or hand |
| `navigate` | Hovering a navigation hotspot | Arrow pointing in exit direction |
| `wait` | During scene transition | Hourglass or spinner |

### Implementation

```gdscript
# res://src/core/cursor_manager.gd
# Single responsibility: set cursor texture based on current hover state.

enum CursorState { DEFAULT, EXAMINE, TALK, NAVIGATE, WAIT }

func set_state(state: CursorState) -> void:
    # Load texture from Constants.CURSOR_<STATE>_PATH and call Input.set_custom_mouse_cursor()
    pass
```

- Hide the OS cursor: `Input.set_mouse_mode(Input.MOUSE_MODE_HIDDEN)` on startup.
- Render cursor as a `Sprite2D` inside a top-level `CanvasLayer` (layer 10), positioned to follow `get_viewport().get_mouse_position()` every `_process()` frame.
- **OR** use `Input.set_custom_mouse_cursor(texture)` — simpler, no need for a canvas layer sprite.

### Cursor constants to add to `constants.gd`

```gdscript
const CURSOR_DEFAULT_PATH: String = "res://assets/images/ui/cursor_default.png"
const CURSOR_EXAMINE_PATH: String = "res://assets/images/ui/cursor_examine.png"
const CURSOR_TALK_PATH: String = "res://assets/images/ui/cursor_talk.png"
const CURSOR_NAVIGATE_PATH: String = "res://assets/images/ui/cursor_navigate.png"
const CURSOR_WAIT_PATH: String = "res://assets/images/ui/cursor_wait.png"
```

### Hotspot integration
- Hotspot `mouse_entered` → call `CursorManager.set_state()` based on hotspot type:
  - Has `clue_id` or `examine_text` only → `EXAMINE`
  - Has `dialogue_id` → `TALK`
  - Has `target_scene_id` → `NAVIGATE`
- Hotspot `mouse_exited` → call `CursorManager.set_state(DEFAULT)`.
- SceneManager starts transition → `CursorManager.set_state(WAIT)`.
- SceneManager transition complete → `CursorManager.set_state(DEFAULT)`.

---

## 4. Input Handling Rules

- All click detection happens via `Area2D.input_event` on Hotspot atoms — **not** via `_input()` on scenes.
- `InputEventMouseButton` with `MOUSE_BUTTON_LEFT` and `pressed == true` is the trigger.
- Right-click is reserved for future "examine in hand" feature — do not handle it in MVP.
- Keyboard input is not used in MVP — the game is mouse-only.
- `SceneManager.is_transitioning()` must be checked at the top of every `input_event` handler before processing any click. (IG-01)

---

## 5. Z-Index and Draw Order

| Layer | Content | Method |
|-------|---------|--------|
| 0 | Background `TextureRect` | Default z-index |
| 1 | Hotspot `Area2D` collision shapes (invisible) | Default z-index |
| 2 | NPC `Sprite2D` | `z_index = 2` |
| 3 | Hotspot highlight `ColorRect` (if using overlay) | `z_index = 3` |
| CanvasLayer 1 | HUD, panels, dialogue box | `CanvasLayer.layer = 1` |
| CanvasLayer 10 | Custom cursor sprite | `CanvasLayer.layer = 10` |
| Root child | Scene transition `ColorRect` | Added directly to root, topmost |

---

## 6. Background Scaling

Backgrounds are `TextureRect` nodes set to:
- `expand_mode = FIT_WIDTH_PROPORTIONAL` or `IGNORE_SIZE` with `stretch_mode = SCALE`
- Anchored to fill the full viewport (anchors: `full_rect` preset)

This ensures backgrounds fill the 1280×720 canvas correctly regardless of the source art size.

---

## 7. Folder Additions for Cursor Assets

Add cursor placeholder images to `assets/images/ui/`:
```
assets/images/ui/cursor_default.png     (32×32 placeholder)
assets/images/ui/cursor_examine.png     (32×32 placeholder)
assets/images/ui/cursor_talk.png        (32×32 placeholder)
assets/images/ui/cursor_navigate.png    (32×32 placeholder)
assets/images/ui/cursor_wait.png        (32×32 placeholder)
```

Add these to the Phase 8 placeholder art pass checklist.

---

## 8. Updated Phase Checklist Additions

### Phase 1 additions
- [ ] `project.godot` stretch mode set to `canvas_items` / `expand`
- [ ] OS cursor hidden on startup (`Input.MOUSE_MODE_HIDDEN`)

### Phase 2 additions
- [ ] `cursor_manager.gd` registered as Autoload `CursorManager`
- [ ] `constants.gd` includes all 5 cursor path constants

### Phase 4 additions
- [ ] Hotspot `mouse_entered` calls `CursorManager.set_state()` with correct state per hotspot type
- [ ] Hotspot `mouse_exited` calls `CursorManager.set_state(DEFAULT)`

### Phase 7 additions
- [ ] All game scenes use `Node2D` as root, not `Control`
- [ ] All HUD elements are inside `CanvasLayer` nodes
- [ ] Background `TextureRect` is anchored to fill viewport
- [ ] Scene transition `ColorRect` is added to root, not to the scene tree
