# 01 — Pre-Migration Checklist

> **Ref**: [Upgrading from Godot 3 to Godot 4 — Preparing before the upgrade](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

---

## 1.1 Full Backup

The conversion tool **does not make backups**. The official docs state:

> *"Make a full backup of your project before upgrading."*

### Steps

- [ ] Commit all pending changes to Git
- [ ] Create a dedicated migration branch: `git checkout -b godot4-migration`
- [ ] Tag the current state: `git tag v-godot3-final`
- [ ] Make a zip/tarball copy of the entire project directory as a safety net

---

## 1.2 Adopt Godot 3.5+ Compatible Features First

The docs recommend adopting forward-compatible features while still in Godot 3.x to reduce the migration surface:

> *"If you can, update your project to use the new features available in the latest version of 3.x before you upgrade to Godot 4."*

### 1.2.1 Rename `.shader` to `.gdshader`

**This project has one affected file:**

| Current path | Action |
|---|---|
| `src/Screens/crt_shader.shader` | Rename to `crt_shader.gdshader` |

The other 4 shader files (`addons/crt-shader/crt.gdshader`, `crt2.gdshader`, `crt3.gdshader`, `addons/PaletteSwap/PaletteSwap.gdshader`) already use the correct extension.

> **Ref**: *"Rename `.shader` files to `.gdshader`"* — [Pre-upgrade preparation](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

### 1.2.2 Replace Tween Node with SceneTreeTween (if used)

Search the project for any `Tween` node usage. In Godot 4, the `Tween` node is removed and replaced by `Tweener` objects created via `create_tween()`.

```bash
# Run in project root to find Tween usage
grep -rn "Tween" --include="*.gd" --include="*.tscn" .
```

### 1.2.3 Replace OS Time Functions with Time Singleton

The `IGT.gd` and `IGTimer.gd` autoloads handle in-game timing. Check if they use:
- `OS.get_ticks_msec()` — still available in Godot 4
- `OS.get_datetime()` — moved to `Time.get_datetime_dict_from_system()`
- `OS.get_unix_time()` — moved to `Time.get_unix_time_from_system()`

> **Ref**: *"Use Time singleton instead of OS time functions"* — [Pre-upgrade preparation](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

---

## 1.3 Understand What Will Break

### Things the converter handles automatically
- `onready var` → `@onready var` (~1,975 instances)
- `export var` → `@export var` (~977 instances)
- Node class renames (`AnimatedSprite` → `AnimatedSprite2D`, etc.)
- `KinematicBody2D` → `CharacterBody2D` (class name only)
- `instance()` → `instantiate()`
- Basic property renames

### Things that require MANUAL fixes
- `move_and_slide_with_snap()` — removed entirely, logic folded into `move_and_slide()` (7 usages)
- `emit_signal("name", args)` → `signal_name.emit(args)` (~780 usages)
- `connect("signal", object, "method")` → `signal.connect(Callable(object, "method"))` (~303 usages)
- `yield(object, "signal")` → `await object.signal` (~35 usages)
- `tool` keyword → `@tool` annotation
- Physics behavior differences
- Signal-based `connect()` with extra binds/flags

---

## 1.4 Install Godot 4

- Download the latest stable Godot 4.x from [godotengine.org](https://godotengine.org/download)
- Keep Godot 3.x installed — you may need to reference it during migration
- Do **not** open the project in Godot 4 until you have completed steps 1.1-1.3

---

## 1.5 Update .gitignore

> *"Godot 3.x and 4.x have entirely different lists of files and folders that should be ignored."*
> — [Version control considerations](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

Replace your `.gitignore` with the Godot 4 version:

```gitignore
# Godot 4 .gitignore
.godot/
*.translation
```

The `.import/` folder (Godot 3) is replaced by `.godot/imported/` in Godot 4.

---

## 1.6 Caveats to Accept Before Proceeding

> **Ref**: [Caveats/known issues](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

| Caveat | Impact on this project |
|---|---|
| No GLES2 renderer | Low — project uses GLES3 |
| Bullet physics removed | None — 2D project uses GodotPhysics |
| Larger export binary sizes | Medium — affects Windows and Android exports |
| Android export changes | High — 2 Android export presets will need reconfiguration |
| Higher hardware requirements | Low — 2D pixel art game |
| `randomize()` auto-called | Medium — check `BossRNG.gd` for explicit seeding |
