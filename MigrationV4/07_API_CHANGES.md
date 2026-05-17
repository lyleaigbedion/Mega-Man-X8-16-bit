# 07 — Method, Property, and Enum API Changes

> **Ref**: [Upgrading to Godot 4 — Method renames, property renames, enum changes](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

---

## 7.1 Method Renames (Converter Handles Most)

### Commonly used in this project

| Godot 3 | Godot 4 | Usage context |
|---|---|---|
| `instance()` | `instantiate()` | Scene spawning (enemies, projectiles, effects) |
| `update()` | `queue_redraw()` | Canvas item redraws |
| `change_scene(path)` | `change_scene_to_file(path)` | Scene transitions |
| `set_safe_margin()` | `safe_margin` property | `Actor.gd` |
| `get_slide_count()` | `get_slide_collision_count()` | Collision queries |
| `get_slide_collision()` | `get_slide_collision()` | No change |
| `is_on_floor()` | `is_on_floor()` | No change |
| `is_on_wall()` | `is_on_wall()` | No change |
| `is_on_ceiling()` | `is_on_ceiling()` | No change |

### OS methods moved to DisplayServer

```gdscript
# Godot 3
OS.get_screen_size()
OS.set_window_size(size)
OS.set_window_fullscreen(true)
OS.window_minimized

# Godot 4
DisplayServer.screen_get_size()
DisplayServer.window_set_size(size)
DisplayServer.window_set_mode(DisplayServer.WINDOW_MODE_FULLSCREEN)
DisplayServer.window_get_mode() == DisplayServer.WINDOW_MODE_MINIMIZED
```

**Affected files**: Fullscreen toggle logic, `src/Options/` display settings, `InputManager.gd`.

### OS methods moved to Time singleton

```gdscript
# Godot 3
OS.get_ticks_msec()      # Still available in Godot 4
OS.get_datetime()         # Moved
OS.get_unix_time()        # Moved

# Godot 4
Time.get_ticks_msec()
Time.get_datetime_dict_from_system()
Time.get_unix_time_from_system()
```

**Affected files**: `IGT.gd`, `IGTimer.gd`.

---

## 7.2 Property Renames

### Control properties

| Godot 3 | Godot 4 | Impact |
|---|---|---|
| `margin_left/right/top/bottom` | `offset_left/right/top/bottom` | All UI controls |
| `rect_position` | `position` | UI positioning |
| `rect_size` | `size` | UI sizing |
| `rect_min_size` | `custom_minimum_size` | UI minimum sizes |
| `rect_rotation` | `rotation` | UI rotation |
| `rect_scale` | `scale` | UI scaling |
| `rect_global_position` | `global_position` | UI global positioning |
| `hint_tooltip` | `tooltip_text` | Tooltips |

**Affected files**: All UI scripts in `src/Options/`, `src/HUD/`, `src/Screens/`, `src/StageSelect/`, `src/Title/`.

### Node properties

| Godot 3 | Godot 4 | Impact |
|---|---|---|
| `filename` | `scene_file_path` | Scene file references |
| `pause_mode` | `process_mode` | Pause handling |
| `PAUSE_MODE_STOP` | `PROCESS_MODE_PAUSABLE` | Pause enum |
| `PAUSE_MODE_PROCESS` | `PROCESS_MODE_ALWAYS` | Pause enum |
| `PAUSE_MODE_INHERIT` | `PROCESS_MODE_INHERIT` | Pause enum |

### Physics properties

| Godot 3 | Godot 4 |
|---|---|
| `RectangleShape2D.extents` | `RectangleShape2D.size` (values doubled) |
| `CapsuleShape2D.height` | Behavior changed (now includes both caps) |

> **Warning**: `RectangleShape2D.extents` → `.size` means the value is **doubled**. If you had `extents = Vector2(16, 16)`, it becomes `size = Vector2(32, 32)`. The converter handles this in `.tres` files but check any code that sets extents dynamically.

### BaseButton properties

| Godot 3 | Godot 4 |
|---|---|
| `pressed` (signal) | `pressed` (signal) — no change |
| `group` | `button_group` |

---

## 7.3 Enum and Constant Changes

### Color constants → UPPER_SNAKE_CASE

```gdscript
# Godot 3
Color.white
Color.black
Color.red
Color.transparent

# Godot 4
Color.WHITE
Color.BLACK
Color.RED
Color.TRANSPARENT
```

### Input constants

```gdscript
# Godot 3
InputEventKey.scancode
KEY_A, KEY_ESCAPE, etc.

# Godot 4
InputEventKey.keycode  # or physical_keycode
KEY_A, KEY_ESCAPE  # mostly unchanged
```

### Notification constants

```gdscript
# Some MainLoop notifications moved/duplicated to Node
NOTIFICATION_WM_FOCUS_IN
NOTIFICATION_WM_FOCUS_OUT
NOTIFICATION_WM_CLOSE_REQUEST  # was NOTIFICATION_WM_QUIT_REQUEST
```

---

## 7.4 `Array.slice()` Boundary Change

> *"`slice()` end parameter is now exclusive instead of inclusive."*

```gdscript
# Godot 3 — inclusive end
var sub = array.slice(0, 2)  # elements 0, 1, 2

# Godot 4 — exclusive end
var sub = array.slice(0, 3)  # elements 0, 1, 2
```

Search for `.slice(` usage and adjust the end parameter by +1.

---

## 7.5 `call_group()` Timing Change

> *"`call_group()` is now immediate by default. Use `GROUP_CALL_DEFERRED` flag for old behavior."*

```gdscript
# Godot 3 — call_group was deferred by default
get_tree().call_group("enemies", "take_damage", 10)

# Godot 4 — now immediate; to get old behavior:
get_tree().call_group_flags(SceneTree.GROUP_CALL_DEFERRED, "enemies", "take_damage", 10)
```

---

## 7.6 `AnimatedSprite2D` Speed Changes

> *"AnimatedSprite now allows negative `speed_scale` values. Previous clamping behavior removed."*

If any code relies on `speed_scale` being clamped to >= 0, add explicit clamping.

---

## 7.7 `rotation_degrees` Deprecated

> *"`rotation_degrees` is deprecated. The `rotation` property is now displayed as degrees in the Inspector but still stores radians in code."*

Code using `rotation_degrees` should switch to `rotation` (radians). The Inspector will show degrees automatically.

---

## 7.8 `queue_free()` and `free()` — No Change

These methods remain the same in Godot 4. The `destroy()` function in `Actor.gd` needs no changes.
