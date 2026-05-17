# 05 — Physics and Movement Migration

> **Ref**: [Using CharacterBody2D](https://docs.godotengine.org/en/stable/tutorials/physics/using_character_body_2d.html)
> **Ref**: [Upgrading to Godot 4 — Node renames, method renames](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

---

## 5.1 KinematicBody2D → CharacterBody2D

The class rename is handled by the converter, but the **API is fundamentally different**.

### Class hierarchy in this project

```
KinematicBody2D  →  CharacterBody2D
  └── Actor.gd (base class for all characters)
       └── AbilityUser.gd
            └── Player scripts, Boss scripts, Enemy scripts
```

**~43 files** reference `KinematicBody2D` directly.

---

## 5.2 `move_and_slide()` Changes

### Godot 3 signature

```gdscript
# Returns the remaining velocity
velocity = move_and_slide(linear_velocity, up_direction, stop_on_slope, max_slides, floor_max_angle, infinite_inertia)
```

### Godot 4 signature

```gdscript
# Returns bool (was there a collision). Velocity is now a built-in property.
move_and_slide()  # uses self.velocity automatically
```

> *"Character bodies detect collisions with other bodies when moving, but are not affected by engine physics properties."*
> — [Using CharacterBody2D](https://docs.godotengine.org/en/stable/tutorials/physics/using_character_body_2d.html)

### Key differences

| Godot 3 | Godot 4 |
|---|---|
| `velocity = move_and_slide(velocity, Vector2.UP)` | `velocity = velocity; move_and_slide()` |
| Returns remaining velocity | Returns `bool` (collision occurred) |
| Velocity is a local variable | `velocity` is a built-in property on CharacterBody2D |
| `up_direction` passed as parameter | `up_direction` is a property set once |
| `stop_on_slope` as parameter | `floor_stop_on_slope` property |
| `floor_max_angle` as parameter | `floor_max_angle` property |

---

## 5.3 `move_and_slide_with_snap()` — REMOVED

This is the **most critical** physics change for this project. `move_and_slide_with_snap()` no longer exists. Its snap behavior is built into `move_and_slide()` via properties.

### Current usage in Actor.gd (line 77)

```gdscript
# Godot 3 (current)
func process_final_velocity() -> Vector2:
    return move_and_slide_with_snap(final_velocity, snap_vector, up_direction, true, 4, 0.8)
```

### Godot 4 migration

```gdscript
# Godot 4 (target)
func process_final_velocity():
    velocity = final_velocity
    move_and_slide()
```

The snap behavior is now controlled by these **CharacterBody2D properties** (set in `_ready()` or the Inspector):

```gdscript
func _ready():
    super._ready()
    up_direction = Vector2.UP
    floor_stop_on_slope = true
    floor_max_angle = 0.8  # ~45.8 degrees (was parameter 0.8 radians)
    floor_snap_length = 8.0  # replaces snap_vector magnitude
    max_slides = 4
```

### All `move_and_slide_with_snap()` locations

| File | Line | Godot 3 | Godot 4 |
|---|---|---|---|
| `Actor.gd` | 77 | `move_and_slide_with_snap(final_velocity, snap_vector, up_direction, true, 4, 0.8)` | Set properties + `velocity = final_velocity; move_and_slide()` |
| `src/Objects/PickUp.gd` | 105 | `move_and_slide_with_snap(final_velocity, Vector2.DOWN*8, Vector2.UP, true)` | Set `floor_snap_length=8` + `velocity = final_velocity; move_and_slide()` |
| `src/Actors/GenericProjectile.gd` | 52 | `move_and_slide_with_snap(velocity, Vector2.ZERO, Vector2.UP, true)` | `velocity = velocity; move_and_slide()` (snap_length=0) |
| `src/Actors/Props/Bike.gd` | 80 | `move_and_slide_with_snap(final_velocity, snap_vector, up_direction, true, 4, 0.8)` | Same as Actor.gd |
| `src/Levels/Primrose/Box.gd` | 9 | `move_and_slide(final_velocity, up_direction, true, 4, 0.8)` | Set properties + `velocity = final_velocity; move_and_slide()` |

---

## 5.4 Actor.gd Full Migration

The `Actor.gd` base class needs the most extensive rewrite:

```gdscript
# ============================================
# Godot 4 Actor.gd migration
# ============================================
extends CharacterBody2D
class_name Actor

@export var debug_logs := false
@export var active := true
@export var max_health := 32.0
@onready var current_health := max_health
@onready var animatedSprite := get_node("animatedSprite")

var conveyor_belt_speed = 0.0

const gravity = 900.0
const maximum_fall_velocity := 375.0
# up_direction is now a built-in CharacterBody2D property
# const up_direction := Vector2.UP  ← REMOVE, set in _ready()
const snap_direction := Vector2.DOWN
const snap_length := 8.0
# snap_vector logic replaced by floor_snap_length property
var bonus_velocity = Vector2.ZERO
var final_velocity = Vector2.ZERO
var direction := Vector2.ZERO
var time_since_on_floor := 0.0
var moved_since_last_frame := Vector2.ZERO
var facing_right := true
var invulnerability: float
var toggleable_invulnerabilities = []
var emitted_zero_health := false

var last_message

signal damage(value, inflicter)
signal zero_health
signal death
signal new_direction(dir)

func _ready() -> void:
    super._ready()  # REQUIRED in Godot 4
    up_direction = Vector2.UP
    floor_stop_on_slope = true
    floor_max_angle = 0.8
    max_slides = 4
    floor_snap_length = snap_length
    safe_margin = 0.01  # replaces set_safe_margin()

func _physics_process(delta: float) -> void:
    process_invulnerability(delta)
    process_movement()
    process_zero_health()

func process_movement():
    if animatedSprite.visible:
        final_velocity = velocity + bonus_velocity
        move_and_collide(Vector2.ZERO)  # Bandaid for being pushed bug
        velocity = process_final_velocity()

func process_final_velocity() -> Vector2:
    # floor_snap_length replaces snap_vector
    velocity = final_velocity
    move_and_slide()
    return velocity  # move_and_slide modifies self.velocity

func enable_floor_snap():
    floor_snap_length = snap_length

func reduce_floor_snap(snap := 1.0):
    floor_snap_length = snap

func disable_floor_snap():
    floor_snap_length = 0.0

func is_snapped_to_floor() -> bool:
    return floor_snap_length > 0.0

# ... emit_signal changes throughout ...
func damage_func(value, inflicter = null) -> float:  # renamed to avoid conflict with signal
    if not is_invulnerable():
        damage.emit(value, inflicter)
    return current_health

func emit_zero_health_signal():
    if not emitted_zero_health:
        zero_health.emit()
        emitted_zero_health = true

func set_direction(dir: int, update := false):
    direction.x = dir
    new_direction.emit(dir)
    if update:
        update_facing_direction()
```

> **IMPORTANT**: In Godot 3's `Actor.gd`, there is a **name collision** — both a signal `damage` and a function `damage()` exist at lines 32 and 79. In Godot 4 where signals are first-class properties, this will conflict. **Rename either the signal or the function.**

---

## 5.5 Snap Vector Logic Mapping

The project uses dynamic snap toggling for jumping/landing:

| Godot 3 pattern | Godot 4 equivalent |
|---|---|
| `snap_vector = snap_direction * snap_length` | `floor_snap_length = snap_length` |
| `snap_vector = Vector2.ZERO` | `floor_snap_length = 0.0` |
| `snap_vector != Vector2.ZERO` | `floor_snap_length > 0.0` |
| `snap_vector = snap_direction * snap` | `floor_snap_length = snap` |

---

## 5.6 `move_and_collide()` Changes

```gdscript
# Godot 3
var collision = move_and_collide(velocity * delta)

# Godot 4 — same API, but returns KinematicCollision2D (was KinematicCollision2D in 3 too)
var collision = move_and_collide(velocity * delta)
```

`move_and_collide()` is mostly unchanged. The `Actor.gd` bandaid call at line 68 (`move_and_collide(Vector2.ZERO)`) should continue to work.

---

## 5.7 Physics Layer Changes

The project defines 31 physics layers in `project.godot`. The layer system itself is unchanged in Godot 4, but verify:

- Layer names transfer correctly
- Collision matrix is preserved
- `collision_layer` and `collision_mask` properties remain on all physics bodies

---

## 5.8 `set_safe_margin()` → `safe_margin` Property

```gdscript
# Godot 3 (Actor.gd:48)
set_safe_margin(0.01)

# Godot 4
safe_margin = 0.01
```

---

## 5.9 `Camera2D` Zoom Inversion

> *"Camera2D zoom is inverted. Higher values = more zoomed in."*

If any camera scripts manipulate zoom values, the math must be inverted. Check:
- `src/System/Camera/` scripts
- Any `Camera2D.zoom` assignments
