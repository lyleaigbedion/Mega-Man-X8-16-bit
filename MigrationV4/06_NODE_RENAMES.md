# 06 — Node, Class, and Resource Renames

> **Ref**: [Upgrading to Godot 4 — Automatic renames](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

---

## 6.1 Node Renames (Handled by Converter)

The converter renames these automatically in `.gd`, `.tscn`, and `.tres` files. Listed here for reference and verification.

### Nodes used in this project

| Godot 3 | Godot 4 | Used in |
|---|---|---|
| `KinematicBody2D` | `CharacterBody2D` | `Actor.gd`, 43+ files |
| `AnimatedSprite` | `AnimatedSprite2D` | Extensive (player, enemies, bosses, effects) |
| `Area2D` | `Area2D` | No change |
| `RigidBody2D` | `RigidBody2D` | No change (8 files) |
| `StaticBody2D` | `StaticBody2D` | No change |
| `RayCast2D` | `RayCast2D` | No change |
| `VisibilityNotifier2D` | `VisibleOnScreenNotifier2D` | `WeaponShot.gd`, enemies |
| `VisibilityEnabler2D` | `VisibleOnScreenEnabler2D` | Enemy spawners |
| `Navigation2D` | Removed — use `NavigationRegion2D` | Check if used |
| `YSort` | Node2D with `y_sort_enabled` | Check if used |
| `Position2D` | `Marker2D` | Spawn points, projectile origins |
| `Light2D` | `PointLight2D` or `DirectionalLight2D` | Lighting effects |
| `Sprite` | `Sprite2D` | Various |
| `Particles2D` | `GPUParticles2D` | Effects |
| `CPUParticles2D` | `CPUParticles2D` | No change |

### UI Nodes

| Godot 3 | Godot 4 | Used in |
|---|---|---|
| `ToolButton` | `Button` (set `flat = true`) | Check menus |
| `Control` | `Control` | No change |
| `Label` | `Label` | No change |
| `TextureRect` | `TextureRect` | No change |
| `NinePatchRect` | `NinePatchRect` | No change |
| `HBoxContainer` | `HBoxContainer` | No change |
| `VBoxContainer` | `VBoxContainer` | No change |

---

## 6.2 Base Class Renames

| Godot 3 | Godot 4 | Impact |
|---|---|---|
| `Reference` | `RefCounted` | `AffectedTargets.gd`, `AnimationController.gd`, `AbilityState.gd`, and other classes extending `Reference` |
| `SpatialMaterial` | `StandardMaterial3D` | Not applicable (2D project) |
| `File` | `FileAccess` | `Savefile.gd`, any file I/O |
| `Directory` | `DirAccess` | Any directory operations |

### `Reference` → `RefCounted` in this project

From the `project.godot` class registry, these classes extend `Reference`:

```
AbilityStage (Reference → RefCounted)
AffectedTargets (Reference → RefCounted)
AnimationController (Reference → RefCounted)
```

Search for more:
```bash
grep -rn "extends Reference" --include="*.gd" .
```

---

## 6.3 `File` → `FileAccess` and `Directory` → `DirAccess`

> *"File and Directory classes were replaced by FileAccess and DirAccess. Several methods are now static."*

```gdscript
# Godot 3
var file = File.new()
file.open(path, File.READ)
var content = file.get_as_text()
file.close()

# Godot 4
var content = FileAccess.get_file_as_string(path)
# or
var file = FileAccess.open(path, FileAccess.READ)
var content = file.get_as_text()
# no close() needed — auto-closed when ref freed
```

**Affected files**: `Savefile.gd` (autoload), any scripts doing file I/O for save/load, localization, or config.

---

## 6.4 Removed Nodes and Their Replacements

| Removed (Godot 3) | Replacement (Godot 4) | Notes |
|---|---|---|
| `AnimationTreePlayer` | `AnimationTree` | Deprecated since 3.1 |
| `BitmapFont` | `FontFile` | Font system redesigned |
| `DynamicFont` | `FontFile` | Font system redesigned |
| `Tween` (node) | `create_tween()` method | See section 6.5 |
| `OpenSimplexNoise` | `FastNoiseLite` | Different API, no 4D support |

### Font impact

This project has font resources:
- `bossFont.tres`
- `menuFont.tres`
- `textFont.tres`
- `x8_bitmapfont.tres`

These will need to be recreated or converted to `FontFile` resources. The converter may handle basic cases but verify each font renders correctly.

---

## 6.5 Tween Node → Tweener API

If any scenes use a `Tween` node in the scene tree, they must be converted:

```gdscript
# Godot 3 — Tween node from scene tree
onready var tween = $Tween
tween.interpolate_property(self, "modulate:a", 1.0, 0.0, 0.5)
tween.start()

# Godot 4 — create_tween() method
var tween = create_tween()
tween.tween_property(self, "modulate:a", 0.0, 0.5).from(1.0)
```

```bash
# Search for Tween usage
grep -rn "Tween\|interpolate_property\|tween\.start" --include="*.gd" --include="*.tscn" .
```

---

## 6.6 `class_name` Registration Changes

Godot 3 stored global script classes in `project.godot` under `_global_script_classes` (this project has **243** registered classes). Godot 4 uses `class_name` declarations in the script files themselves — the `_global_script_classes` array in `project.godot` is removed.

The converter handles this automatically. Verify that all 243 classes are still accessible after conversion.
