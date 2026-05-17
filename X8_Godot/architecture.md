# Architecture & Design Patterns

## Class Hierarchy

The game uses a deep inheritance chain for entities and a parallel hierarchy for abilities:

### Entity Hierarchy
```
KinematicBody2D
  └── Actor (Actor.gd)                    -- Physics, health, invulnerability, movement
        └── AbilityUser (AbilityUser.gd)   -- Ability polling loop, moveset management
              ├── Character (src/Actors/Character.gd)  -- Wall detection, input gating, land/headbump
              │     └── Player (src/Actors/Player.gd)  -- Armor, flash, ride armor, spike/lava death
              └── Enemy (src/Actors/Modules/Enemy/Enemy.gd)  -- Shield, spawn, enemy-specific signals
```

### Ability Hierarchy
```
Node2D
  └── BaseAbility (BaseAbility.gd)         -- Lifecycle, conflicts, command list, execute/end/reset
        └── Ability (Ability.gd)            -- Input handling, actions array, animation, sound
              └── Movement (Movement.gd)    -- Gravity, horizontal movement, wall checks, ground speed
                    ├── Idle, Walk, Fall, Jump, Dash, AirDash, WallSlide, WallJump...
                    ├── DashJump (extends Jump, extends Fall, extends Movement)
                    ├── DashWallJump (extends WallJump, extends Jump)
                    ├── Attack (Movement)   -- Signal-triggered animation sequences
                    ├── Damage (Movement)   -- Knockback, damage reduction, last-chance
                    └── Death (Movement)    -- Death cinematic sequence
```

### Projectile Hierarchy
```
KinematicBody2D
  └── Actor
        └── WeaponShot (WeaponShot.gd)     -- Damage, velocity, hit/deflect, visibility
              └── Lemon (Lemon.gd)          -- Basic buster shot
              └── (All boss weapon projectiles)
```

## Core Design Patterns

### 1. Concurrent Ability System (NOT a traditional FSM)

This is the most important architectural concept. Unlike a finite state machine where only ONE state is active, the `AbilityUser` runs **multiple abilities simultaneously**. Each physics frame:

1. **Poll phase:** Iterates `moveset[]`, checking `_StartCondition()` + `Should_Execute()` for each
2. **Execute phase:** Calls `ExecuteEachFrame(delta)` on every ability in `executing_moves[]`

Multiple abilities CAN run at the same time (e.g., Shot + Walk, Charge + Jump). Conflicts between incompatible abilities are resolved by the **conflict system**.

### 2. Conflict Resolution System

Each ability declares a `conflicting_moves: Array` of ability names it cannot coexist with.

**Special values:**
- `"Nothing"` — Passive ability, conflicts with nothing (e.g., charge particles)
- `"Anything"` — Exclusive ability, conflicts with everything (e.g., Death)

**Resolution rules:**
- When ability A starts, it calls `StopAnyConflictingMoves()` to interrupt conflicting running abilities
- Conflict is **mutual**: A must list B AND B must list A for them to be mutual conflicts
- `is_high_priority()` abilities (Damage, Death) cannot be interrupted by non-high-priority abilities

### 3. Command Pattern (Reversible State Changes)

```
Command (Command.gd)              -- Abstract: Execute() / Undo()
  ├── AddToVector2CMD (AddCMD.gd) -- Adds float to Actor.bonus_velocity.x
  └── AddVectorCMD (AddVectorCMD.gd) -- Adds Vector2 to a node's position
```

Each `BaseAbility` owns a `CommandList`. During `_Setup()`, abilities push commands. On `ExecuteOnce()`, all commands execute. On `Finalize()` (ability end), all commands undo. This ensures temporary state changes (shot position offsets, speed boosts) are automatically cleaned up.

### 4. Event Bus Pattern (Global Observer)

`Event.gd` is an autoloaded singleton containing ~150 signals. Any script can:
- **Emit:** `Event.emit_signal("player_death")`
- **Listen:** `Event.listen("player_death", self, "on_player_death")`

This decouples systems completely. The HUD doesn't know about the Player directly — it listens for health change events. The camera doesn't know about doors — it listens for door transition events.

### 5. Reactive Key-Value Store

`GlobalVariables` is a dictionary wrapper that emits `value_changed(key)` on every write. Systems listen for specific keys to react to game state changes (e.g., "gateway_bosses_beaten" triggers endgame access).

### 6. Deterministic Boss RNG

`BossRNG` uses a seeded `RandomNumberGenerator`. The seed changes deterministically based on game progression:
- Boss defeated: +100 to +800 (per boss)
- Vile defeated: +17
- Player died: +1
- Stage select visited: +20
- All gateway bosses beaten: +1000

This means boss attack patterns are **reproducible** for a given playthrough path but **vary** between different player paths and retries.

## Actor.gd — The Physics Foundation

Every physical entity in the game (player, enemies, projectiles) inherits from Actor.

**Constants:**
```gdscript
gravity = 900.0
maximum_fall_velocity = 375.0
up_direction = Vector2.UP
snap_direction = Vector2.DOWN
snap_length = 8.0
```

**Core variables:**
- `velocity: Vector2` — Primary movement vector
- `bonus_velocity: Vector2` — Additive (conveyor belts, ground speed from moving platforms)
- `final_velocity: Vector2` — `velocity + bonus_velocity`, the actual movement applied
- `direction: Vector2` — Current facing direction
- `snap_vector` — Floor snap for slope adhesion (Vector2.DOWN * 8 when grounded, ZERO when airborne)
- `max_health: float = 32.0` / `current_health`
- `invulnerability: float` — Timed i-frames (decrements per frame)
- `toggleable_invulnerabilities: Array` — Named invulnerability sources (from abilities)
- `time_since_on_floor: float` — Coyote time tracking

**Movement processing (every physics frame):**
```gdscript
final_velocity = velocity + bonus_velocity
final_velocity = move_and_slide_with_snap(final_velocity, snap_vector, up_direction, true, 4, 0.8)
```

**Two-tier invulnerability:**
1. **Timed:** `invulnerability > 0` (countdown per frame)
2. **Named:** `toggleable_invulnerabilities` array (ability-granted, manually added/removed)

Entity is invulnerable if EITHER system is active.

## AbilityUser.gd — The Ability Loop

**Every physics frame:**
```gdscript
func _physics_process(delta):
    if active and should_process:
        start_executing_moves()       # Check for new abilities to start
        process_executing_moves(delta) # Update running abilities
```

**Moveset population** (on `_ready()`):
- Scans all child nodes for `BaseAbility` instances
- Excludes abilities with `"Event"` in their actions (those are signal-triggered)
- Connects each ability's `ability_end` signal

**Key methods:**
- `is_executing(ability_name)` — Check if a named ability is running
- `force_execute(ability_name)` — Bypass conditions, start immediately
- `interrupt_all_moves()` — End everything (used on death, cutscene start)

## BaseAbility.gd — Ability Lifecycle

Every ability follows this lifecycle:

```
[Polled] → _StartCondition() → Should_Execute() → ExecuteOnce()
                                                       ↓
                                                  StopConflicting → Initialize() → _Setup() → CommandList.ExecuteAll()
                                                       ↓
[Per Frame] → BeforeEveryFrame(delta) → _ResetCondition()? → _EndCondition()? → _Update(delta)
                                              ↓                      ↓
                                         ResetAbility()          EndAbility()
                                              ↓                      ↓
                                    Finalize() + ExecuteOnce()   Finalize() → remove from list
```

**Finalize() always:**
1. Sets `executing = false`
2. Resets `timer = 0`
3. Calls `_Interrupt()` (cleanup hook)
4. Calls `_commandList.UndoAll()` (reverses all commands)

## Ability.gd — Input Layer

Adds input handling on top of BaseAbility:

- `actions: Array` — Input action names (e.g., `["jump"]`, `["dash"]`, `["fire"]`)
- `Should_Execute()` checks `check_all_actions_for_input()` which:
  - For tap abilities: checks `just_pressed`
  - For hold abilities (override `should_execute_on_hold()`): checks `is_pressed`
  - Supports **input buffering** via `get_activation_leeway_time()` (if > 0, recent presses within window count)
- All input passes through `character.get_action_pressed()` which respects `listening_to_inputs` flag

## Movement.gd — Physics Helpers

Base class for all movement states. Provides:

- `process_gravity(delta, gravity=900)` — Applies gravity, caps at 375
- `set_movement_and_direction(h_vel, delta)` — Sets direction from input, applies horizontal speed
- `force_movement(h_vel)` — Moves in facing direction ignoring input
- `update_bonus_horizontal_only_conveyor()` — Applies conveyor belt speed
- `facing_a_wall()` / `pressing_towards_wall()` — Wall detection queries
- `change_animation_if_falling(anim)` — Switches to fall animation when descending
- `dash_input_not_too_long_ago(leeway)` — Dash buffer for DashJump

**On Initialize:** Computes `jump_plus_ground_velocity` and `horizontal_plus_ground_velocity` by incorporating floor velocity (for moving platform momentum).

## Tools.gd — Static Utilities

Available from any script:

- `timer(wait, method, parent, owner)` — Creates one-shot Timer node
- `tween(parent, property, value, duration)` — Creates SceneTreeTween
- `raycast(object, target, start, layer)` — Physics raycast query
- `get_player_angle(position)` — Direction vector toward player
- `get_readable_time(time)` — Formats as MM:SS.ms
- `instantiate(scene)` — Instances a PackedScene
- `is_almost_equal(a, b, range)` / `is_between(value, min, max)` — Math helpers

## File Organization

```
/ (root)
├── Actor.gd, Ability.gd, AbilityUser.gd, BaseAbility.gd, Movement.gd  -- Core classes
├── Command.gd, CommandList.gd, AddCMD.gd, AddVectorCMD.gd              -- Command pattern
├── Event.gd, BossRNG.gd, IGT.gd, Tools.gd                             -- Global utilities
├── Weapon.gd, WeaponShot.gd, Lemon.gd, Shot.gd, Charge.gd            -- Weapon system
├── Idle.gd, Walk.gd, Jump.gd, Fall.gd, Dash.gd, ...                   -- Player states
├── project.godot                                                        -- Project manifest
├── src/
│   ├── Actors/         -- Player, Bosses, Enemies, Props, Weapons, Spawners
│   ├── Levels/         -- Per-stage scenes and scripts
│   ├── System/         -- GameManager, Save, Input, Camera, Respawn
│   ├── Scripts/        -- Shared utilities (Spawner, ConveyorBelt)
│   ├── HUD/            -- Health bars, weapon display, debug overlay
│   ├── DialogSystem/   -- Typewriter text, portraits, profiles
│   ├── StageSelect/    -- Stage selection UI and logic
│   ├── BossIntro/      -- Boss introduction cinematics
│   ├── WeaponGet/      -- Weapon acquisition screen
│   ├── AchievementSystem/ -- 66 achievements
│   ├── Options/        -- Pause menu, key config, options
│   ├── Objects/        -- Capsules, pickups, doors, spikes, platforms
│   ├── Effects/        -- Visual effects, materials, shaders
│   ├── Sounds/         -- 303 sound files
│   ├── Fonts/          -- Bitmap fonts
│   ├── Localization/   -- Translation CSV files (br/en/es/pr)
│   └── Title/          -- Title screen, disclaimer, intro
├── addons/             -- Third-party plugins
└── editables/          -- Aseprite source files
```
