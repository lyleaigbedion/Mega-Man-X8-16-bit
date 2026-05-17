# 14 — Per-File Migration Checklist

> This document lists the most critical files in priority order with specific changes needed for each.

---

## Priority 1: Core Framework (Fix these first — everything depends on them)

### `Actor.gd` — Base class for ALL characters

- [ ] `extends KinematicBody2D` → `extends CharacterBody2D`
- [ ] `export var` → `@export var` (3 instances)
- [ ] `onready var` → `@onready var` (2 instances)
- [ ] Remove `const up_direction` — use built-in property
- [ ] Remove `snap_vector` logic — use `floor_snap_length` property
- [ ] Rewrite `process_final_velocity()` — no more `move_and_slide_with_snap()`
- [ ] Add `super._ready()` in `_ready()`
- [ ] Set CharacterBody2D properties in `_ready()`: `up_direction`, `floor_stop_on_slope`, `floor_max_angle`, `max_slides`, `floor_snap_length`, `safe_margin`
- [ ] `emit_signal("damage", value, inflicter)` → `damage.emit(value, inflicter)` — BUT **rename signal or function** first (name collision)
- [ ] `emit_signal("zero_health")` → `zero_health.emit()`
- [ ] `emit_signal("new_direction", dir)` → `new_direction.emit(dir)`
- [ ] Rewrite `listen()` helper to use `Callable`
- [ ] `set_safe_margin(0.01)` → `safe_margin = 0.01`
- [ ] Verify `is_on_floor()`, `is_on_wall()` still work (they do)
- [ ] `velocity` is now a built-in property — ensure no conflict with local `var velocity`

> **Ref**: [CharacterBody2D docs](https://docs.godotengine.org/en/stable/tutorials/physics/using_character_body_2d.html)

---

### `Event.gd` — Global signal bus (170+ signals)

- [ ] Signal declarations — no changes needed
- [ ] Rewrite `listen()` to use `Callable`:
  ```gdscript
  func listen(event_name: String, listener: Object, method_to_call: String):
      var error_code = connect(event_name, Callable(listener, method_to_call))
  ```
- [ ] All external `Event.emit_signal("X")` calls → `Event.X.emit()` (project-wide)
- [ ] All external `Event.connect("X", self, "method")` calls → `Event.X.connect(method)` (project-wide)

---

### `AbilityUser.gd` — Extends Actor, used by Player

- [ ] `export` → `@export`
- [ ] `onready` → `@onready`
- [ ] `child.connect("ability_end", self, "ability_ended")` → `child.ability_end.connect(ability_ended)`
- [ ] Add `super._ready()` / `super._physics_process(delta)` if overriding parent methods

---

## Priority 2: Player Systems

### `src/Actors/Player/` — All player scripts

For each script that extends `Actor` or `AbilityUser`:
- [ ] Add `super()` calls in lifecycle methods
- [ ] Convert `emit_signal()` calls
- [ ] Convert `connect()` calls
- [ ] Convert `yield()` → `await`

### `Weapon.gd` — Weapon system

- [ ] `_shot.connect("projectile_started", self, "on_shot_created")` → `_shot.projectile_started.connect(on_shot_created)`
- [ ] `_shot.connect("projectile_end", self, "on_shot_end")` → `_shot.projectile_end.connect(on_shot_end)`
- [ ] Same for charged shot connections

### `WeaponShot.gd` — Projectile base

- [ ] `visibilityNotifier.connect("screen_exited", self, "_on_visibilityNotifier2D_screen_exited")`
  → `visibilityNotifier.screen_exited.connect(_on_visibilityNotifier2D_screen_exited)`
- [ ] Note: `VisibilityNotifier2D` → `VisibleOnScreenNotifier2D`, signal `screen_exited` → `screen_exited` (same name)

---

## Priority 3: State Machine

### `src/Actors/NewStateMachine/` — State machine framework

- [ ] `AbilityState.gd`: `extends Reference` → `extends RefCounted`
- [ ] `AnimationController.gd`: `extends Reference` → `extends RefCounted`
- [ ] All state scripts: verify `super()` calls in overridden methods

### Movement states: `Idle.gd`, `Walk.gd`, `Jump.gd`, `Fall.gd`, `Dash.gd`, etc.

Each state likely:
- [ ] Connects to `animatedSprite` signals — update `connect()` syntax
- [ ] References `character` (the Actor) — verify velocity access works with built-in property
- [ ] Uses `emit_signal()` — convert to direct emission

Example — `Walk.gd`:
```gdscript
# Fix line 13
character.get_node("animatedSprite").connect("animation_finished", self, "_on_animatedSprite_animation_finished")
# → 
character.get_node("animatedSprite").animation_finished.connect(_on_animatedSprite_animation_finished)
```

---

## Priority 4: Autoload Singletons

### `src/System/Savefile.gd`

- [ ] `File.new()` → `FileAccess.open()`
- [ ] `file.open(path, File.READ)` → `FileAccess.open(path, FileAccess.READ)`
- [ ] `file.close()` → remove (auto-closed)
- [ ] `file.file_exists()` → `FileAccess.file_exists()`
- [ ] `Directory.new()` → `DirAccess` static methods

### `src/System/InputManager.gd`

- [ ] `scancode` → `keycode` references
- [ ] OS display methods → `DisplayServer`
- [ ] Input action queries — verify API compatibility

### `src/System/GameManager.gd`

- [ ] `get_tree().change_scene()` → `get_tree().change_scene_to_file()`
- [ ] `pause_mode` → `process_mode`

### `BossRNG.gd`

- [ ] Remove `randomize()` call if present
- [ ] Verify RNG seeding still produces expected behavior

### `IGT.gd` / `IGTimer.gd`

- [ ] OS time methods → Time singleton (if used)
- [ ] `Event.connect("beat_seraph_lumine", self, "stop")` → `Event.beat_seraph_lumine.connect(stop)`

---

## Priority 5: Enemies and Bosses

### `src/Actors/Enemies/AI.gd` and `Artificial Intelligence.gd`

- [ ] `connect()` calls for AI start signals
- [ ] `emit_signal()` for AI events

### Boss scripts (20+ bosses)

Each boss in `src/Actors/Bosses/` will need:
- [ ] `export` → `@export`
- [ ] `onready` → `@onready`
- [ ] Signal connections and emissions
- [ ] `yield()` → `await` (if any)
- [ ] `super()` in lifecycle methods

---

## Priority 6: Level and Object Scripts

### `src/Objects/PickUp.gd`

- [ ] `move_and_slide_with_snap()` → property-based `move_and_slide()`

### `src/Actors/GenericProjectile.gd`

- [ ] `move_and_slide_with_snap()` → `move_and_slide()`

### `src/Actors/Props/Bike.gd`

- [ ] `move_and_slide_with_snap()` → property-based `move_and_slide()`

### `src/Levels/MovingPlatform.gd`

- [ ] `velocity = move_and_slide()` — in Godot 4, just call `move_and_slide()` (modifies built-in `velocity`)

### `src/Levels/Primrose/Box.gd`

- [ ] `move_and_slide(final_velocity, up_direction, true, 4, 0.8)` → set properties + `move_and_slide()`

---

## Priority 7: UI and Menus

### `src/Options/` — All pause/options scripts

- [ ] `yield(fader, "finished")` → `await fader.finished` (multiple files)
- [ ] Control property renames (`margin` → `offset`, `rect_position` → `position`)
- [ ] `OS.set_window_fullscreen()` → `DisplayServer.window_set_mode()`

### `src/HUD/` — HUD elements

- [ ] Control property renames
- [ ] Signal connections

### `src/StageSelect/` — Stage selection

- [ ] `yield()` → `await`
- [ ] Scene transition calls

---

## Priority 8: Effects and Audio

### `src/Effects/` — Visual effects

- [ ] Particle node type updates (`Particles2D` → `GPUParticles2D`)
- [ ] ParticlesMaterial → ParticleProcessMaterial
- [ ] Verify visual appearance

### `Tools.gd` — Timer utility

- [ ] Rewrite `connect()` calls:
  ```gdscript
  # Current (line 87-88)
  timer.connect("timeout", method_owner, method)
  timer.connect("timeout", timer, "queue_free", [], 1)
  
  # Godot 4
  timer.timeout.connect(Callable(method_owner, method))
  timer.timeout.connect(timer.queue_free, CONNECT_DEFERRED)
  ```

---

## Priority 9: Addons (if keeping)

### `addons/PaletteSwap/`
- [ ] GDScript syntax migration
- [ ] Shader hint changes

### `addons/RigidBodyParticles2D/`
- [ ] `connect()` calls (2 instances)
- [ ] `export`/`onready` annotations
- [ ] Scene node type updates

---

## Bulk Operations (regex/sed)

These patterns can be partially automated with find-and-replace:

```bash
# emit_signal("name") → name.emit() — CAREFUL: only works for no-argument signals
# Better to do these manually or with a script that parses arguments

# Event.emit_signal("X") → Event.X.emit() — most common pattern
# Use IDE regex: Event\.emit_signal\("(\w+)"\) → Event.$1.emit()

# Event.emit_signal("X", arg) → Event.X.emit(arg)
# Use IDE regex: Event\.emit_signal\("(\w+)",\s*(.+)\) → Event.$1.emit($2)

# connect("signal", self, "method") → signal.connect(method)
# This is harder to automate due to variable object references
```

> **Warning**: Automated regex replacement is risky. Always review changes in a diff tool before committing.
