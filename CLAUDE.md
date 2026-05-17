# CLAUDE.md — Mega Man X8 16-bit

## Project Identity

This is a **Godot 3.5** fangame — a 16-bit SNES-styled demake of Mega Man X8 (PS2). Written entirely in **GDScript**. Fully playable from start to finish as X. Version 1.0.0.9.

## Quick Facts

- **Resolution:** 398×224 native, pixel-snapped
- **Main scene:** `res://src/Title/DisclaimerScreen.tscn`
- **Total scripts:** 975 `.gd` files, 461 `.tscn` scenes, 397 `.tres` resources
- **Languages:** br, en, es, pr (CSV-based localization)
- **Export:** Windows 64-bit, embedded PCK

## Architecture — The Most Important Thing to Know

This is NOT a finite state machine. It is a **concurrent ability system**.

### Entity Hierarchy
```
KinematicBody2D → Actor → AbilityUser → Character → Player
                                       → Enemy
```

### Ability Hierarchy
```
Node2D → BaseAbility → Ability → Movement → [All player/enemy states]
```

### How It Works

Every physics frame, `AbilityUser._physics_process()`:
1. Polls ALL abilities in `moveset[]` — if `_StartCondition()` AND `Should_Execute()`, starts them
2. Updates ALL running abilities in `executing_moves[]` via `ExecuteEachFrame(delta)`

**Multiple abilities run simultaneously** (e.g., Shot + Walk, Charge + Jump). Incompatible abilities are resolved via the `conflicting_moves` array on each ability.

### Key Design Patterns

1. **Conflict system** — Each ability declares conflicts by name. `"Nothing"` = passive, `"Anything"` = exclusive. `is_high_priority()` = cannot be interrupted (Damage, Death only).
2. **Command pattern** — `BaseAbility._commandList` stores reversible changes. Auto-undone when ability ends.
3. **Event bus** — `Event.gd` singleton with ~150 signals. All cross-system communication.
4. **Reactive store** — `GlobalVariables` emits `value_changed(key)` on every write.
5. **Deterministic RNG** — `BossRNG` uses seeded random, changes based on progression path.

## Global Singletons (Autoloads)

| Name | Script | Role |
|---|---|---|
| `GameManager` | `src/Scripts/GameManager.gd` | Central state, player ref, checkpoint, lives, drops, pause |
| `Event` | `Event.gd` | ~150 signals for decoupled communication |
| `GlobalVariables` | `src/System/GlobalVariables.gd` | Reactive key-value game flags |
| `Savefile` | `src/System/Savefile.gd` | Binary save at `user://savegame.save` |
| `InputManager` | `src/System/InputManager.gd` | Combos, rebinding, dash command |
| `Achievements` | `src/AchievementSystem/AchievementManager.gd` | 66 achievements |
| `BossRNG` | `BossRNG.gd` | Seeded boss attack patterns |
| `IGT` | `IGT.gd` | In-game timer (13 sections) |
| `GatewayManager` | Gateway stage boss tracking |
| `CRT` | CRT shader overlay |
| `ParticleCache` | Pre-compiles particle shaders on boot |

## Core Physics Constants

```gdscript
gravity = 900.0
maximum_fall_velocity = 375.0
horizontal_velocity = 90.0  # Walk/fall
jump_velocity = 320.0
dash_duration = 0.55
max_health = 32.0
floor_snap = Vector2.DOWN * 8
```

## File Layout

```
/                           → Core classes (Actor, Ability, Movement, Weapon, etc.)
/src/Actors/Player/         → Player scene, modules, boss weapons
/src/Actors/Bosses/         → Each boss in its own folder
/src/Actors/Enemies/        → Each enemy type in its own folder
/src/Actors/Props/          → Ride Armor, interactables
/src/Levels/                → One folder per stage
/src/System/                → GameManager, Save, Input, Camera, Respawn
/src/Scripts/               → Spawner, ConveyorBelt, utilities
/src/HUD/                   → Health bars, weapon display
/src/DialogSystem/          → Typewriter text + portraits
/src/StageSelect/           → Stage selection UI
/src/BossIntro/             → Boss intro cinematics
/src/AchievementSystem/     → 66 achievements
/src/Objects/               → Capsules, doors, pickups, spikes, platforms
/src/Effects/               → VFX, materials, shaders
/src/Localization/          → Translation CSVs
/src/Options/               → Pause menu, key config
/src/Title/                 → Title, disclaimer, credits
/addons/                    → AsepriteWizard, shader cache, Tiled importer, PaletteSwap, RigidBodyParticles2D
/editables/                 → Aseprite source files (~130 .ase)
```

## Collision Layers

| Layer | Purpose |
|---|---|
| 1 | Scenery |
| 2 | Players |
| 3 | Player Projectiles |
| 4 | Enemies |
| 5 | Enemy Projectiles |
| 6 | Items |
| 9 | Unclimbable Walls |
| 12 | Camera Boundaries |

## Player States

All extend `Movement` (which extends `Ability` → `BaseAbility`):

**Grounded:** Idle, Walk, Dash
**Airborne:** Jump, DashJump, Fall, AirDash, WallSlide, WallJump, DashWallJump
**Reactive:** Damage (high priority), Death (high priority, terminal)

Key values: Coyote time 0.1s, dash buffer 0.1s, walljump delay 0.128s, ghost dash invuln 0.475s.

## Armor System

Two sets from Dr. Light capsules:
- **Hermes** (speed): 33% damage reduction, ghost dash, triple shot, faster charge, XDrive special
- **Icarus** (defense): 50% damage reduction, no knockback, double jump, 2 airdashes, laser shot, GigaCrash special

## Boss System

- `BossAI.gd` generates randomized 32-attack orders with no triple repeats
- Bosses attack faster as HP decreases
- Desperation triggers at 50% HP (angry music, special attack)
- Weakness system: projectile name checked against `weakenesses[]` array
- `"GigaCrash"` is universal weakness
- Charged weakness hits trigger BossStun (knockback)

## 13 Stages

Noah's Park, Booster Forest, Troia Base, Pitch Black, Central White, Dynasty, Primrose, Metal Valley, Inferno, Jakob Elevator, Gateway, Sigma Palace (3 boss fights)

## Build & Run

This is a Godot 3.5 project. Open `project.godot` in Godot 3.5 editor and run. Export preset targets Windows Desktop 64-bit.

## Conventions

- Class names registered in `project.godot` global class list (122 classes)
- Abilities as child Node2D nodes under the entity they belong to
- Signals for cross-system communication (never direct references between unrelated systems)
- `Tools.gd` for utility functions (timers, tweens, raycasts, math)
- Portuguese variable/class names in some older code (e.g., "morcego" = bat, "caranguejin" = crab, "cachoeira" = waterfall, "pisca" = blink, "escudina" = shield, "abeia" = bee)

## Common Gotchas

- `AbilityUser` polls abilities by iterating children — **node order matters** for priority
- `Event.listen()` wraps `connect()` with error logging — always use it instead of raw connect
- `snap_vector` must be zeroed before jumping or character sticks to floor
- `process_movement()` uses `move_and_slide_with_snap` — floor snap length is 8px
- Boss damage uses `damage_to_bosses` not `damage` — they are separate properties on WeaponShot
- `listening_to_inputs = false` blocks ALL input queries on Character — used during cutscenes/death
- Abilities with `"Event"` in their actions array are NOT polled — they're signal-triggered only

## Documentation

Full documentation in `X8_Godot/` folder:
- `documentation.md` — Overview and index
- `architecture.md` — Class hierarchy, design patterns, core systems
- `player-system.md` — States, physics, armor, Ride Armor
- `boss-system.md` — AI, damage, death, all 18 bosses detailed
- `enemy-system.md` — AI, spawning, damage, enemy types
- `weapons.md` — Buster, charge, all 10 boss weapons
- `levels-and-stages.md` — All stages, camera, doors, checkpoints, music
- `game-systems.md` — Save, input, HUD, dialog, achievements, options, title
- `event-bus.md` — All ~150 Event signals cataloged
