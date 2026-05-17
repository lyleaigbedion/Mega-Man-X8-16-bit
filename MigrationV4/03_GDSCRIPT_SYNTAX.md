# 03 — GDScript 2.0 Syntax Changes

> **Ref**: [GDScript basics](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html)
> **Ref**: [GDScript exports](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_exports.html)
> **Ref**: [Upgrading to Godot 4 — Backwards-incompatible changes](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

---

## 3.1 Annotation System (`@` prefix)

GDScript 2.0 replaces keywords with annotations. The converter handles most of these automatically but verify the output.

### 3.1.1 `export` → `@export`

**~977 instances in this project.**

```gdscript
# Godot 3 (current)
export var active := true
export var max_shots_alive := 3
export var MainColor1 : Color

# Godot 4 (target)
@export var active := true
@export var max_shots_alive := 3
@export var MainColor1 : Color
```

#### Advanced export patterns

```gdscript
# Godot 3
export(int, 0, 100) var health = 100
export(String, "Warrior", "Mage") var class_type
export(NodePath) var target_path

# Godot 4
@export_range(0, 100) var health: int = 100
@export_enum("Warrior", "Mage") var class_type: int
@export var target_path: NodePath
```

> **Ref**: [GDScript exports — @export annotations](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_exports.html)

### 3.1.2 `onready` → `@onready`

**~1,975 instances in this project.**

```gdscript
# Godot 3 (current — from Actor.gd)
onready var current_health := max_health
onready var animatedSprite := get_node("animatedSprite")

# Godot 4 (target)
@onready var current_health := max_health
@onready var animatedSprite := get_node("animatedSprite")
```

### 3.1.3 `tool` → `@tool`

```gdscript
# Godot 3
tool
extends EditorPlugin

# Godot 4
@tool
extends EditorPlugin
```

> **Warning**: The converter does **not** automatically convert the `tool` keyword. Search manually:
> ```bash
> grep -rn "^tool$" --include="*.gd" .
> ```

---

## 3.2 `yield()` → `await`

**~35 instances in this project.**

> *"The `await` keyword replaces the older `yield` functionality for handling asynchronous operations."*
> — [GDScript basics](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html)

### Pattern mapping

```gdscript
# Godot 3 (current — from Pause.gd)
yield(fader, "finished")

# Godot 4 (target)
await fader.finished
```

```gdscript
# Godot 3 (current — from ShaderCache.gd)
yield(get_tree(), "idle_frame")

# Godot 4 — "idle_frame" renamed to "process_frame"
await get_tree().process_frame
```

```gdscript
# Godot 3 (current — from ResetConfigs.gd)
yield(get_tree().create_timer(0.1), "timeout")

# Godot 4
await get_tree().create_timer(0.1).timeout
```

```gdscript
# Godot 3 (current — from SubtankManager.gd)
yield(subtank, "finished_healing")
yield(get_tree().create_timer(0.1), "timeout")

# Godot 4
await subtank.finished_healing
await get_tree().create_timer(0.1).timeout
```

### Project-specific yield locations to fix

| File | Line | Godot 3 | Godot 4 |
|---|---|---|---|
| `src/Options/Pause.gd` | 99, 110 | `yield(fader,"finished")` | `await fader.finished` |
| `src/Options/Exit.gd` | 10 | `yield(menu.fader,"finished")` | `await menu.fader.finished` |
| `src/Options/PauseSubtank.gd` | 15 | `yield(subtank,"finished_healing")` | `await subtank.finished_healing` |
| `src/Options/ResetConfigs.gd` | 25 | `yield(get_tree().create_timer(0.1),"timeout")` | `await get_tree().create_timer(0.1).timeout` |
| `src/Options/GameStartButton.gd` | 11 | `yield(menu.fader,"finished")` | `await menu.fader.finished` |
| `src/Options/KeyBinder/KeyConfig.gd` | 45, 61 | `yield(fader,"finished")` | `await fader.finished` |
| `src/Options/StageSelecter.gd` | 10 | `yield(menu.fader,"finished")` | `await menu.fader.finished` |
| `src/Actors/Player/SubtankManager.gd` | 35, 36 | `yield(subtank,...)` / `yield(timer,...)` | `await subtank...` / `await timer...` |
| `addons/gd-shader-cache/src/ShaderCache.gd` | 59, 60 | `yield(get_tree(), "idle_frame")` | `await get_tree().process_frame` |

---

## 3.3 `super()` for Parent Lifecycle Calls

> *"Lifecycle functions such as `_ready()` and `_process()` no longer implicitly call parent classes' functions. Use `super()` explicitly."*
> — [Backwards-incompatible behavior changes](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

This is **critical** for this project's inheritance chains:

```
Actor (extends CharacterBody2D)
  └── AbilityUser (extends Actor)
       └── Player scripts
```

```gdscript
# Godot 3 — parent _ready() called automatically
func _ready():
    do_child_stuff()

# Godot 4 — must explicitly call parent
func _ready():
    super._ready()  # or super() if same method name
    do_child_stuff()
```

### Files to audit

Any script that extends `Actor`, `AbilityUser`, or any custom class AND overrides `_ready()`, `_process()`, `_physics_process()`, `_enter_tree()`, or `_exit_tree()` must add `super()` calls.

```bash
# Find all _ready overrides in files extending custom classes
grep -rn "func _ready\|func _process\|func _physics_process" --include="*.gd" .
```

---

## 3.4 Typed Arrays and Dictionaries

GDScript 2.0 supports explicit container typing:

```gdscript
# Godot 4 — new typed syntax
var enemies: Array[Enemy] = []
var scores: Dictionary[String, int] = {}
```

This is optional — existing untyped arrays continue to work. Consider adding types during migration for better error checking.

---

## 3.5 Lambda Functions

GDScript 2.0 adds anonymous functions, useful for replacing some `connect()` + method patterns:

```gdscript
# Godot 4 — inline signal handler
button.pressed.connect(func(): print("pressed"))

# Godot 4 — multi-line lambda
var callback = func(value):
    print(value)
    do_something(value)
```

---

## 3.6 String vs StringName

> *"String and StringName are now distinct types. `'example' == &'example'` returns true, but `is_same()` requires matching types."*

In practice this rarely causes issues, but be aware if you use `is_same()` anywhere.

---

## 3.7 `randomize()` No Longer Needed

> *"`randomize()` is automatically called on startup. Explicit seeding is required for deterministic results."*

**Action**: Check `BossRNG.gd` — if it calls `randomize()`, remove it. If it sets explicit seeds for deterministic boss order, keep the `seed()` calls.

---

## 3.8 Color Constants

Color constant names changed to uppercase with underscores:

```gdscript
# Godot 3
Color.palegreen
Color.whitesmoke

# Godot 4
Color.PALE_GREEN
Color.WHITE_SMOKE
```

The converter handles this automatically, but verify in shader materials and effect scripts.
