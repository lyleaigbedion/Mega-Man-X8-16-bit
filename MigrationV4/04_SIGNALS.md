# 04 — Signal Migration

> **Ref**: [Signals — Godot 4](https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html)
> **Ref**: [Upgrading to Godot 4 — Signal changes](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

---

## 4.1 Overview

Signals are **first-class types** in Godot 4. This changes three things:
1. How you **connect** signals
2. How you **emit** signals
3. How you **disconnect** signals

This project has **~780 `emit_signal()` calls**, **~303 `connect()` calls**, and **~546 signal declarations** — making this the single largest manual migration task.

---

## 4.2 Signal Declarations (No Change Required)

Signal declarations remain the same syntax:

```gdscript
# Works in both Godot 3 and 4
signal health_depleted
signal damage(value, inflicter)
signal new_direction(dir)
```

The ~546 signal declarations in this project (including the massive `Event.gd` hub with 170+ signals) need **no changes**.

---

## 4.3 Emitting Signals

### Old way (Godot 3) → New way (Godot 4)

```gdscript
# Godot 3 (current — from Actor.gd:81)
emit_signal("damage", value, inflicter)

# Godot 4 (target)
damage.emit(value, inflicter)
```

```gdscript
# Godot 3 (current — from Actor.gd:119)
emit_signal("zero_health")

# Godot 4 (target)
zero_health.emit()
```

```gdscript
# Godot 3 (current — from Actor.gd:186)
emit_signal("new_direction", dir)

# Godot 4 (target)
new_direction.emit(dir)
```

### Event singleton pattern

The `Event.gd` autoload is used as a global signal bus. Emission calls throughout the codebase look like:

```gdscript
# Godot 3 (current — scattered across hundreds of files)
Event.emit_signal("shot", self)
Event.emit_signal("dash")
Event.emit_signal("boss_start", boss)
Event.emit_signal("screenshake", amount)

# Godot 4 (target)
Event.shot.emit(self)
Event.dash.emit()
Event.boss_start.emit(boss)
Event.screenshake.emit(amount)
```

> **Note**: The old `emit_signal("name")` string-based syntax still *works* in Godot 4 but is deprecated and slower. Migrate to the direct signal property syntax for correctness and performance.

### Bulk find-and-replace strategy

```bash
# Find all emit_signal calls in project scripts (not addons)
grep -rn 'emit_signal(' --include="*.gd" src/

# Find Event.emit_signal calls specifically
grep -rn 'Event.emit_signal(' --include="*.gd" .
```

---

## 4.4 Connecting Signals

### Old way (Godot 3) → New way (Godot 4)

```gdscript
# Godot 3 (current — from Weapon.gd:74-75)
_shot.connect("projectile_started", self, "on_shot_created")
_shot.connect("projectile_end", self, "on_shot_end")

# Godot 4 — Option A: Callable syntax
_shot.projectile_started.connect(on_shot_created)
_shot.projectile_end.connect(on_shot_end)

# Godot 4 — Option B: Callable with explicit reference (for connecting to other objects)
_shot.projectile_started.connect(Callable(self, "on_shot_created"))
```

```gdscript
# Godot 3 (current — from Attack.gd:13)
get_parent().get_node("animatedSprite").connect("animation_finished", self, "animation_change")

# Godot 4
get_parent().get_node("animatedSprite").animation_finished.connect(animation_change)
```

```gdscript
# Godot 3 (current — from Event singleton usage in IGTimer.gd:8)
Event.connect("beat_seraph_lumine", self, "stop")

# Godot 4
Event.beat_seraph_lumine.connect(stop)
```

### Connections with binds (extra arguments)

```gdscript
# Godot 3 (current — from Tools.gd:88)
timer.connect("timeout", timer, "queue_free", [], 1)

# Godot 4 — use .bind() for extra args, connect flags as enum
timer.timeout.connect(timer.queue_free, CONNECT_DEFERRED)
```

```gdscript
# Godot 3 — with bound parameters
timer.connect("timeout", parent, method, [param])

# Godot 4
timer.timeout.connect(Callable(parent, method).bind(param))
```

### The `listen()` helper pattern

Both `Actor.gd` and `Event.gd` have a `listen()` helper:

```gdscript
# Godot 3 (current — from Actor.gd:210-214)
func listen(event_name: String, listener, method_to_call: String):
    var error_code = connect(event_name, listener, method_to_call)
    if error_code != 0:
        print_debug(name + ".listen: Connection error. Code: " + str(error_code))

# Godot 4 (target) — rewrite to use Callable
func listen(event_name: String, listener: Object, method_to_call: String):
    var callable = Callable(listener, method_to_call)
    var error_code = connect(event_name, callable)
    if error_code != 0:
        print_debug(name + ".listen: Connection error. Code: " + str(error_code))
```

> **Better approach for Godot 4**: Consider refactoring `listen()` callers to use direct signal connections instead of the string-based helper, since Godot 4's signal system provides compile-time checking.

---

## 4.5 Disconnecting Signals

```gdscript
# Godot 3
disconnect("signal_name", target, "method_name")

# Godot 4
signal_name.disconnect(Callable(target, "method_name"))
# or if disconnecting self:
signal_name.disconnect(method_name)
```

---

## 4.6 Signal Connection Flags

```gdscript
# Godot 3 — flags as integer
connect("signal", target, "method", [], CONNECT_DEFERRED)

# Godot 4 — flags as parameter to connect()
signal_name.connect(callable, CONNECT_DEFERRED)
```

---

## 4.7 Editor-Connected Signals

Signals connected via the Godot 3 editor (in `.tscn` files) use a different format. The converter handles most of these, but verify that scene files have updated connection blocks:

```
# Godot 3 .tscn format
[connection signal="pressed" from="Button" to="." method="_on_Button_pressed"]

# Godot 4 .tscn format  
[connection signal="pressed" from="Button" to="." method="_on_button_pressed"]
```

> **Note**: Godot 4 convention uses snake_case for auto-generated method names (`_on_button_pressed` not `_on_Button_pressed`). Existing PascalCase method names still work but won't match editor auto-naming.

---

## 4.8 Migration Priority Order

Given the scale (~1,083 total signal operations), tackle in this order:

1. **Event.gd `listen()` helper** — fix once, fixes the pattern everywhere it's used
2. **Actor.gd `listen()` helper** — same pattern
3. **Event.emit_signal() calls** — highest volume, most repetitive, easy regex
4. **Local emit_signal() calls** — within individual scripts
5. **connect() calls in core scripts** — `Weapon.gd`, `Attack.gd`, `Walk.gd`, `Idle.gd`, `AbilityUser.gd`, `Tools.gd`
6. **connect() calls in remaining scripts** — enemies, bosses, UI
7. **Addon connect/emit calls** — if keeping addons (see doc 09)
