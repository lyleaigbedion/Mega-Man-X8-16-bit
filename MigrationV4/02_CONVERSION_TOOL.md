# 02 — Using the Automatic Conversion Tool

> **Ref**: [Upgrading from Godot 3 to Godot 4 — Using the conversion tool](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

---

## 2.1 Conversion via Project Manager (Recommended)

1. Open the **Godot 4 Project Manager**
2. Click **Import** and navigate to the project's `project.godot`
3. Double-click the imported project to open it
4. When prompted, choose **"Convert Full Project"**
5. Wait for conversion to complete — with 975 scripts this may take several minutes

> *"Open Godot 4 Project Manager. Import the Godot 3.x project using Import or Scan buttons. Double-click to open; choose 'Convert Full Project'."*

---

## 2.2 Conversion via Command Line (Alternative)

### Validate first (dry run)

```bash
/path/to/godot4 --path /Users/laigbedion/devUX/Mega-Man-X8-16-bit --validate-conversion-3to4
```

This reports what would change without modifying files.

### Run the conversion

```bash
/path/to/godot4 --path /Users/laigbedion/devUX/Mega-Man-X8-16-bit --convert-3to4
```

### Override size limits (if needed)

The converter skips files larger than 4MB or 100,000 lines by default. Override with:

```bash
--convert-3to4 --convert-3to4-max-file-kb=8192 --convert-3to4-max-line-length=200000
```

---

## 2.3 What the Converter Handles

The converter performs **automatic renames** across `.gd`, `.tscn`, and `.tres` files:

| Pattern | Example | Count in project |
|---|---|---|
| `onready var` → `@onready var` | All node references | ~1,975 |
| `export var` → `@export var` | All exported properties | ~977 |
| `instance()` → `instantiate()` | Scene instantiation | varies |
| Node class renames | `AnimatedSprite` → `AnimatedSprite2D` | varies |
| `KinematicBody2D` → `CharacterBody2D` | Class name in scripts/scenes | ~43 |
| `update()` → `queue_redraw()` | Canvas redraw calls | varies |
| `change_scene()` → `change_scene_to_file()` | Scene switching | varies |
| `_global_script_classes` → `class_name` | project.godot cleanup | 243 classes |
| `Reference` → `RefCounted` | Base class rename | varies |

---

## 2.4 What the Converter Does NOT Handle

These require manual intervention after conversion:

| Issue | Why it can't be automated | Affected files |
|---|---|---|
| `move_and_slide_with_snap()` | API completely redesigned | `Actor.gd`, `PickUp.gd`, `GenericProjectile.gd`, `Bike.gd`, `Box.gd` |
| `emit_signal()` string calls | Semantic change to first-class signals | ~780 call sites across 975 files |
| `connect()` string-based | Callable refactor | ~303 call sites |
| `yield()` to `await` | Coroutine model changed | ~35 call sites |
| `tool` keyword | Not auto-converted to `@tool` | Check all addon scripts |
| Custom `_ready()`/`_process()` chains | `super()` now required for parent calls | All state machine scripts |
| `Array.slice()` end parameter | Exclusive vs inclusive boundary | Audit all slice() calls |
| Tween node removal | API completely redesigned | Any Tween node usage |
| Threading API | Complete overhaul | Check for any Thread usage |
| `group_call()` timing | Now immediate by default | Check `call_group()` usage |

---

## 2.5 Post-Conversion Immediate Steps

After the converter runs:

1. **Commit the automatic changes** as a single commit for easy diffing:
   ```bash
   git add -A
   git commit -m "Godot 3-to-4 automatic conversion"
   ```

2. **Open the project in Godot 4** — expect errors in the output console

3. **Do not panic** at hundreds of errors — this is normal for a 975-script project

4. Work through the remaining migration documents (03-14) to resolve errors systematically
