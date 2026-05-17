# 12 — Project Settings Migration

> **Ref**: [Upgrading to Godot 4 — Project settings, environment changes](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

---

## 12.1 project.godot Format Change

The `project.godot` file format changes from `config_version=4` (Godot 3) to `config_version=5` (Godot 4). The converter handles this.

### Removed sections

The `_global_script_classes` array (243 entries in this project) is **removed entirely**. Classes are now registered via `class_name` in scripts.

---

## 12.2 Window Settings

```ini
# Godot 3 (current)
[display]
window/size/width=398
window/size/height=224

# Godot 4 (target)
[display]
window/size/viewport_width=398
window/size/viewport_height=224
```

Additional Godot 4 window settings to configure:
```ini
window/stretch/mode="canvas_items"  # or "viewport" for pixel-perfect
window/stretch/aspect="keep"
```

For pixel art at 398x224, the recommended setup is:
```ini
window/size/viewport_width=398
window/size/viewport_height=224
window/stretch/mode="viewport"
window/stretch/aspect="keep"
```

---

## 12.3 Rendering Settings

### GPU Pixel Snap

```ini
# Godot 3
rendering/quality/2d/use_pixel_snap=true

# Godot 4
rendering/2d/snap/snap_2d_transforms_to_pixel=true
rendering/2d/snap/snap_2d_vertices_to_pixel=true
```

### Texture Defaults

```ini
# Godot 3
rendering/quality/2d/use_transform_notification=false

# Godot 4
# This setting may not have a direct equivalent — test rendering quality
```

---

## 12.4 Physics Settings

```ini
# Godot 3 (current)
physics/2d/default_gravity=800
physics/2d/cell_size=32

# Godot 4
physics/2d/default_gravity=800  # Same
# cell_size may be under different path — verify
```

### Physics Layer Names

The 31 named physics layers should transfer. Verify in Project Settings → Layer Names → 2D Physics after conversion:

1. Scenery
2. Players
3. Projectiles
4. Enemies
5. Enemy Projectiles
6. Items
7. Unclimbable walls
8. Climbable walls
9. Camera boundaries
10. Collision boxes
11-31. (Specialized layers: Giant Claw, Mechaniloid Punch, Trilobyte Armor, etc.)

---

## 12.5 Input Map Migration

The project defines **25+ input actions**. The converter transfers these, but verify:

```ini
# Key actions to verify
move_left, move_right, move_up, move_down
jump, dash, fire, alt_fire
weapon_select_left, weapon_select_right
pause, select
fullscreen
```

### Input event format changes

```ini
# Godot 3 format
[input]
move_left={
"deadzone": 0.5,
"events": [ Object(InputEventKey,"resource_local_to_scene":false,...,"scancode":16777231,...) ]
}

# Godot 4 format
[input]
move_left={
"deadzone": 0.5,
"events": [Object(InputEventKey,"resource_local_to_scene":false,...,"keycode":4194319,...)]
}
```

> **Note**: `scancode` → `keycode`. Key codes may have different numeric values. Test ALL input bindings after conversion.

---

## 12.6 Autoload Section

```ini
# Godot 3 format
[autoload]
Event="*res://Event.gd"

# Godot 4 format (same syntax, should transfer)
[autoload]
Event="*res://Event.gd"
```

Autoload syntax is identical. The `*` prefix indicating "instance as scene" vs script-only is preserved.

---

## 12.7 Locale/Translation Settings

```ini
# Godot 3 (current)
locale/translations=PoolStringArray("res://src/Localization/test1.en.translation", ...)

# Godot 4
locale/translations=PackedStringArray("res://src/Localization/test1.en.translation", ...)
```

`PoolStringArray` → `PackedStringArray` (handled by converter).

The 4 translation files (en, br, es, pr) should transfer. Verify localization loads correctly.

---

## 12.8 Export Presets

The `export_presets.cfg` format changes between Godot 3 and 4.

**Action**: Delete the existing `export_presets.cfg` and recreate export presets in Godot 4:

### Windows Desktop
1. Project → Export → Add → Windows Desktop
2. Configure 64-bit, embed PCK
3. Set output path

### Android
1. Project → Export → Add → Android
2. Configure keystore
3. Set architecture support (ARM64 recommended for modern devices)
4. Set permissions

> **Note (Godot 4.4+)**: *"Sensor events disabled by default. Enable manually in Project Settings."*
> — [Upgrading to 4.4](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.4.html)

---

## 12.9 Editor Plugins Section

```ini
# Godot 3
[editor_plugins]
enabled=PoolStringArray("res://addons/AsepriteWizard/plugin.cfg", ...)

# Godot 4
[editor_plugins]
enabled=PackedStringArray("res://addons/AsepriteWizard/plugin.cfg", ...)
```

After installing Godot 4-compatible plugins, re-enable them in Project Settings → Plugins.

---

## 12.10 Rendering Quality → Project Settings

> *"Graphics quality settings were moved from Environment properties to project settings."*

If any scripts modify environment quality at runtime (e.g., for graphics options menus), they now need to call `RenderingServer` methods instead of modifying Environment resources:

```gdscript
# Godot 3
environment.ss_reflections_enabled = quality_high

# Godot 4
RenderingServer.environment_set_ssr(...)
# or set via project settings
```

For this 2D project, this primarily affects:
- Any post-processing quality settings
- The CRT effect toggle in options
