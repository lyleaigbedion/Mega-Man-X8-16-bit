# 08 — Autoload / Singleton Migration

> **Ref**: [Upgrading to Godot 4 — Project settings](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

---

## 8.1 Autoload Overview

This project has **11 autoload singletons** defined in `project.godot`. The autoload system itself is mostly unchanged in Godot 4, but the scripts they load will need migration.

| Autoload name | Script | Migration priority |
|---|---|---|
| `Achievements` | `AchievementManager.gd` | Medium |
| `Log` | `Log.gd` | Low |
| `GameManager` | `GameManager.gd` | High |
| `InputManager` | `InputManager.gd` | High |
| `Savefile` | `Savefile.gd` | High (File → FileAccess) |
| `ShaderCacheManager` | `gd-shader-cache` plugin | High (plugin compat) |
| `Configurations` / `GlobalVariables` | `GlobalVariables.gd` | Medium |
| `CRT` | `CRTManager.gd` | Medium |
| `ParticleCache` | `ParticleCache.gd` | Medium |
| `Event` | `Event.gd` | **Critical** (signal hub) |
| `GatewayManager` | `GatewayManager.gd` | Medium |
| `BossRNG` | `BossRNG.gd` | Medium |
| `IGT` | `IGT.gd` | Medium |

---

## 8.2 Event.gd — Critical Migration

`Event.gd` is the global signal bus with **170+ signal declarations** and a `listen()` helper. Every script in the project connects to or emits through this singleton.

### Changes needed

1. **`listen()` helper** — rewrite to use Callable:

```gdscript
# Godot 3 (current)
func listen(event_name: String, listener, method_to_call: String):
    var error_code = connect(event_name, listener, method_to_call)

# Godot 4 (target)
func listen(event_name: String, listener: Object, method_to_call: String):
    var error_code = connect(event_name, Callable(listener, method_to_call))
```

2. **All callers** that do `Event.emit_signal("X")` → `Event.X.emit()`
3. **All callers** that do `Event.connect("X", self, "method")` → `Event.X.connect(method)` or continue using `Event.listen()`

### Signal declarations — no changes needed

The 170+ `signal` declarations in `Event.gd` remain syntactically valid in Godot 4.

---

## 8.3 Savefile.gd — File I/O Rewrite

> **Ref**: [Upgrading to Godot 4 — File and Directory replaced](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

The save system will need `File` → `FileAccess` and `Directory` → `DirAccess` migration:

```gdscript
# Godot 3
var file = File.new()
if file.file_exists(path):
    file.open(path, File.READ)
    var data = file.get_var()
    file.close()

# Godot 4
if FileAccess.file_exists(path):
    var file = FileAccess.open(path, FileAccess.READ)
    var data = file.get_var()
    # no close() needed
```

```gdscript
# Godot 3
var dir = Directory.new()
dir.open(path)
dir.make_dir_recursive(path)

# Godot 4
DirAccess.make_dir_recursive_absolute(path)
var dir = DirAccess.open(path)
```

---

## 8.4 InputManager.gd — Input API Changes

Check for these input-related changes:

```gdscript
# Godot 3
Input.is_action_just_pressed("action")  # No change
Input.is_action_pressed("action")        # No change

# Changed:
InputEventKey.scancode → InputEventKey.keycode
# or InputEventKey.physical_keycode for layout-independent
```

The 25+ input actions defined in `project.godot` should transfer via the converter, but verify each action mapping.

---

## 8.5 GameManager.gd

Likely uses `change_scene()` for scene transitions:

```gdscript
# Godot 3
get_tree().change_scene("res://path/to/scene.tscn")

# Godot 4
get_tree().change_scene_to_file("res://path/to/scene.tscn")
```

Also check for `pause_mode` → `process_mode` if it manages game pausing.

---

## 8.6 BossRNG.gd — Randomization Change

> *"`randomize()` is automatically called on startup."*

```gdscript
# Godot 3
func _ready():
    randomize()  # Needed for random behavior
    # ... boss selection logic

# Godot 4
func _ready():
    # randomize() no longer needed — remove it
    # If deterministic behavior is needed, use seed() explicitly
    # ... boss selection logic
```

---

## 8.7 ShaderCacheManager — Plugin Dependency

This autoload comes from the `gd-shader-cache` addon. Check if a Godot 4 compatible version exists (see [09_PLUGINS_AND_ADDONS.md](09_PLUGINS_AND_ADDONS.md)). If not, the shader cache may need to be reimplemented or removed.

The shader cache script uses `yield(get_tree(), "idle_frame")` which becomes:
```gdscript
await get_tree().process_frame
```

---

## 8.8 Autoload Order

The autoload initialization order matters. In Godot 4, autoloads are initialized in the order listed in Project Settings. Verify that dependencies are ordered correctly:

1. `Log` (no dependencies)
2. `Event` (no dependencies — signal hub)
3. `GlobalVariables` / `Configurations` (no dependencies)
4. `GameManager` (may depend on Event, GlobalVariables)
5. `InputManager` (may depend on Event)
6. `Savefile` (may depend on GlobalVariables)
7. `Achievements` (may depend on Savefile, Event)
8. `ShaderCacheManager` (no dependencies)
9. `CRT` (may depend on Configurations)
10. `ParticleCache` (no dependencies)
11. `GatewayManager` (may depend on Event)
12. `BossRNG` (may depend on Event)
13. `IGT` (may depend on Event)
