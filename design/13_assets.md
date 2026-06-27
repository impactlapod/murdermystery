# Assets

This document defines the full asset folder structure, the naming convention for every asset type, and the **placeholder fallback system** — the rule that when any expected asset file is missing, the game renders a solid coloured square of the correct size rather than crashing or showing a broken image.

---

## 1. Asset Folder Structure

```
assets/
├── fonts/
│   ├── ui/                  # Fonts used in UI panels, buttons, labels
│   │   └── (e.g. cinzel_regular.ttf)
│   └── dialogue/            # Font used in dialogue boxes
│       └── (e.g. eb_garamond_regular.ttf)
│
├── images/
│   ├── backgrounds/         # Full-scene background images (1280×720 px)
│   │   ├── victims_compartment.png
│   │   ├── corridor.png
│   │   ├── macqueen_compartment.png
│   │   └── (one per scene manifest id)
│   │
│   ├── characters/          # NPC portrait images (256×256 px)
│   │   ├── hector_macqueen.png
│   │   ├── conductor_pierre.png
│   │   └── (one per suspect id)
│   │
│   ├── clues/               # Clue item icons (64×64 px)
│   │   ├── broken_watch.png
│   │   ├── mcqueen_letter.png
│   │   └── (one per clue id)
│   │
│   └── ui/
│       ├── cursors/         # Custom cursor images (32×32 px)
│       │   ├── cursor_default.png
│       │   ├── cursor_examine.png
│       │   ├── cursor_talk.png
│       │   ├── cursor_navigate.png
│       │   └── cursor_wait.png
│       ├── icons/           # Miscellaneous UI icons (32×32 px)
│       └── panels/          # Panel decorations, borders (variable size)
│
└── audio/
    ├── music/               # Background music tracks (.ogg recommended)
    └── sfx/                 # Sound effects (.ogg recommended)
```

---

## 2. Asset Naming Convention

All asset files use `snake_case` and match the `id` of the data entity they represent:

| Asset type | Naming pattern | Example |
|------------|---------------|---------|
| Background | `<scene_id>.png` | `victims_compartment.png` |
| Character portrait | `<suspect_id>.png` | `hector_macqueen.png` |
| Clue icon | `<clue_id>.png` | `broken_watch.png` |
| Cursor | `cursor_<state>.png` | `cursor_examine.png` |
| Music | `<descriptive_name>.ogg` | `investigation_theme.ogg` |
| SFX | `<descriptive_name>.ogg` | `clue_collect.ogg` |

This 1:1 mapping between data IDs and filenames means code never needs to construct a filename manually — the pattern is always `res://assets/<type>/<id>.png`.

---

## 3. Placeholder Fallback System

### Principle
Every place in the codebase that loads an image asset MUST use the `AssetLoader` utility (see §4) instead of calling `load()` directly. `AssetLoader` checks whether the file exists and returns either the real texture or a generated placeholder `ImageTexture` of the correct size.

This means:
- The game always runs, even with zero art assets.
- Placeholders are visually distinct (labelled coloured squares) so missing art is immediately obvious.
- No `null` texture errors, no missing image icons, no crashes.

### Placeholder appearance

| Asset type | Size | Placeholder colour | Label |
|------------|------|--------------------|-------|
| Background | 1280×720 | Dark grey `#2a2a2a` | scene ID in white text |
| Character portrait | 256×256 | Navy `#1a1a2e` | suspect ID in gold text |
| Clue icon | 64×64 | Dark red `#3a0a0a` | clue ID in white text (tiny) |
| Cursor | 32×32 | White `#ffffff` | no label (too small) |
| UI icon | 32×32 | Muted gold `#c9a84c` | no label |

Placeholder colours use the existing Theme palette so they feel intentional rather than broken.

---

## 4. AssetLoader Utility

**File:** `res://src/core/asset_loader.gd`  
**Not an Autoload** — a static utility class called directly wherever assets are loaded.

```gdscript
# res://src/core/asset_loader.gd
# Single responsibility: load image assets with automatic placeholder fallback.

class_name AssetLoader

## Load a texture from path. Returns a placeholder ImageTexture if file is missing.
## size: the expected pixel dimensions of the asset (used to size the placeholder).
## placeholder_color: fill colour for the placeholder square.
## label: optional text drawn on the placeholder (for debugging).
static func load_texture(
    path: String,
    size: Vector2,
    placeholder_color: Color = Color(0.16, 0.16, 0.16),
    label: String = ""
) -> ImageTexture:
    if ResourceLoader.exists(path):
        return load(path) as ImageTexture
    return _make_placeholder(size, placeholder_color, label)

## Convenience loaders with preset sizes and colours per asset type.
static func load_background(scene_id: String) -> ImageTexture:
    var path := "res://assets/images/backgrounds/%s.png" % scene_id
    return load_texture(path, Vector2(1280, 720), Color(0.16, 0.16, 0.16), scene_id)

static func load_portrait(suspect_id: String) -> ImageTexture:
    var path := "res://assets/images/characters/%s.png" % suspect_id
    return load_texture(path, Vector2(256, 256), Color(0.1, 0.1, 0.18), suspect_id)

static func load_clue_icon(clue_id: String) -> ImageTexture:
    var path := "res://assets/images/clues/%s.png" % clue_id
    return load_texture(path, Vector2(64, 64), Color(0.23, 0.04, 0.04), clue_id)

static func load_cursor(state_name: String) -> ImageTexture:
    var path := "res://assets/images/ui/cursors/cursor_%s.png" % state_name
    return load_texture(path, Vector2(32, 32), Color(1.0, 1.0, 1.0), "")

## Internal: generate a solid coloured square with optional centred label.
static func _make_placeholder(size: Vector2, color: Color, label: String) -> ImageTexture:
    var img := Image.create(int(size.x), int(size.y), false, Image.FORMAT_RGBA8)
    img.fill(color)
    # Draw a 1px border in a slightly lighter shade for visibility
    var border_color := color.lightened(0.3)
    for x in range(int(size.x)):
        img.set_pixel(x, 0, border_color)
        img.set_pixel(x, int(size.y) - 1, border_color)
    for y in range(int(size.y)):
        img.set_pixel(0, y, border_color)
        img.set_pixel(int(size.x) - 1, y, border_color)
    # Note: text label rendering on Image requires a FontFile; omit for MVP simplicity.
    # The border + colour combination is sufficient to identify placeholder type.
    return ImageTexture.create_from_image(img)
```

### Usage pattern throughout the codebase

**Background loading (InvestigationScene):**
```gdscript
$Background.texture = AssetLoader.load_background(manifest.id)
```

**Clue icon (ClueIcon atom):**
```gdscript
$TextureRect.texture = AssetLoader.load_clue_icon(clue_id)
```

**Character portrait (SuspectEntry molecule):**
```gdscript
$Portrait.texture = AssetLoader.load_portrait(suspect_id)
```

**Cursor (CursorManager):**
```gdscript
Input.set_custom_mouse_cursor(AssetLoader.load_cursor("examine"))
```

### Rule
Calling `load()` directly on any asset path outside of `AssetLoader` is a policy violation equivalent to CP-01. All asset loading goes through `AssetLoader`.

---

## 5. MVP Asset Checklist

These are the assets needed for the MVP to run without placeholder squares. All are optional for development — the game works without them.

### Backgrounds (1280×720 png)
- [ ] `assets/images/backgrounds/victims_compartment.png`
- [ ] `assets/images/backgrounds/corridor.png`
- [ ] `assets/images/backgrounds/macqueen_compartment.png`
- [ ] `assets/images/backgrounds/main_menu.png`
- [ ] `assets/images/backgrounds/victory.png`
- [ ] `assets/images/backgrounds/failure.png`

### Character portraits (256×256 png)
- [ ] `assets/images/characters/hector_macqueen.png`
- [ ] `assets/images/characters/conductor_pierre.png`

### Clue icons (64×64 png)
- [ ] `assets/images/clues/broken_watch.png`
- [ ] `assets/images/clues/mcqueen_letter.png`

### Cursors (32×32 png)
- [ ] `assets/images/ui/cursors/cursor_default.png`
- [ ] `assets/images/ui/cursors/cursor_examine.png`
- [ ] `assets/images/ui/cursors/cursor_talk.png`
- [ ] `assets/images/ui/cursors/cursor_navigate.png`
- [ ] `assets/images/ui/cursors/cursor_wait.png`

---

## 6. Adding New Assets

1. Name the file `<id>.png` matching the data entity ID.
2. Place in the correct subfolder per the structure in §1.
3. No code changes required — `AssetLoader` will automatically find the file next run.
4. Delete `.gitkeep` from the folder once real assets are added.
