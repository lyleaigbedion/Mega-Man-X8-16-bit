# Weapons System

## Weapon Base Class (`Weapon.gd`)

Manages ammo, shot limits, projectile spawning, and weapon colors.

**Properties:**
| Property | Default | Purpose |
|---|---|---|
| `shots` | Array | PackedScene references for each charge level |
| `max_shots_alive` | 3 | Maximum simultaneous projectiles on screen |
| `max_charged_shots_alive` | 3 | Maximum charged projectiles |
| `max_ammo` | 100.0 | Maximum weapon energy |
| `ammo_per_shot` | 1.0 | Energy cost per shot |
| `MainColor1–6` | Colors | 6-color palette for weapon HUD/sprite coloring |
| `chargeable_without_ammo` | false | Can charge with no energy remaining |

**Core fire function:**
```
fire(charge_level) → clamp level → check ammo → add_projectile_to_scene() → reduce_ammo → emit Event.shot
```

**Projectile lifecycle tracking:** Connects to `projectile_started` and `projectile_end` signals to maintain shot count. New shots are blocked if `shots_currently_alive >= max_shots_alive`.

---

## WeaponShot Base (`WeaponShot.gd`)

All projectiles extend this (which extends Actor — so projectiles have health, velocity, and can be damaged).

**Properties:**
| Property | Default | Purpose |
|---|---|---|
| `damage` | 1.0 | Damage to regular enemies |
| `damage_to_bosses` | 1.0 | Damage to bosses (1 = 1 pip) |
| `damage_to_weakness` | 1.0 | Damage when hitting boss weakness |
| `horizontal_velocity` | 360.0 | Travel speed |
| `vertical_position_range` | 1 | Random vertical offset on spawn |
| `time_outside_screen` | 0.4 | Delay before destruction off-screen |
| `break_guards` | false | Can break enemy shields |
| `continuous_damage` | false | Deals damage every frame while touching |

**Lifecycle:**
1. `projectile_setup(direction, spawn_point, velocity)` — Initialize position, direction, speed, fire sound
2. `_physics_process()` — Track time, check health, manage destruction countdown
3. `hit(body)` — Play hit sound, damage target, emit hit particle, disable visuals
4. `destroy()` — Emit `projectile_end`, queue_free

---

## Lemon (`Lemon.gd`) — Basic Buster Shot

The standard uncharged shot. Extends `WeaponShot`.

- Randomizes starting animation frame (0–8) for visual variety
- Ignores launcher velocity (always fires at `horizontal_velocity`)
- On hit: starts destruction countdown, hides sprite, disables damage, removes from "Player Projectile" group
- On deflect: emits `deflect_particle`

---

## Shot Ability (`Shot.gd`)

The player's shooting ability. Manages the arm-cannon animation layer.

**Key behavior:**
- Maintains list of all weapons from child nodes
- `fire(weapon)` → enables arm-pointing sprite layer, fires weapon at charge level 0
- **Rapid fire:** If fire is pressed again while Shot is executing (not initial frame), fires again
- `arm_point_dur: 0.3s` — How long the arm stays pointed after shooting
- Two sprite frame sets: `normal_sprites` (idle) and `arm_pointing_sprites` (cannon out)
- `infinite_regular_ammo` / `infinite_charged_ammo` — Set by armor pieces

---

## Charge Ability (`Charge.gd`)

Manages charge levels, VFX, and sound.

**Charge levels:**
| Level | Time Required | Effect |
|---|---|---|
| 0 | < 0.5s | No charge (releases nothing or basic shot) |
| 1 | 0.5s (`minimum_charge_time`) | Level 1 charge shot |
| 2 | 1.75s (`level_3_charge`) | Level 2 charge shot + charged particle |
| 3 | 2.75s (`level_4_charge`) | Level 3 charge shot + super particle + super sound |

- `charge_time_reduction: float` — Hermes head reduces all thresholds by 0.45
- `maximum_charge_time: 5s` — Charge caps here

**Visual feedback:**
- At minimum charge: `start_vfx()` — charging particle, charge shader enabled, charge sound plays
- At level 2: `charged_particle` activates
- At level 3: `super_particle` activates, super charge sound

**Shader:** Enables "Charge" shader parameter on character sprite, sets "Color" to weapon's charge color.

**On release:** Fires weapon at calculated charge level, emits `Event.charged_shot_release(charged_time)`.

**`should_execute_on_hold()` = true** — Charge is a hold-type ability.
**`should_always_listen_to_inputs()` = true** — Charge listens even during cutscenes.

---

## Weapon Changer (`WeaponChanger.gd`)

Handles weapon cycling input:
- `weapon_select_left` → emits `Event.weapon_select_left`
- `weapon_select_right` → emits `Event.weapon_select_right`
- Both L+R simultaneously OR `reset_weapon` → emits `Event.weapon_select_buster` (quick reset)

---

## WeaponResource (`src/Actors/Player/BossWeapons/WeaponResource.gd`)

Resource class defining a complete weapon:
- `short_name`, `collectible` (unlock key), `icon`, `faded_icon`
- `palette` — Shader texture for palette swap
- `regular_shot` / `charged_shot` — PackedScene references
- `regular_ammo_cost: 1.0` / `charged_ammo_cost: 4.0`
- `cooldown: 0.1s`
- `sound` / `charged_sound`
- 6 MainColor properties + hermes/icarus variant palettes

---

## Boss Weapons — Complete Reference

### 1. Blast Launcher

**Source boss:** Bamboo Pandamonium
**Behavior:** Standard fire/charged behavior (no special override)

---

### 2. Crystal Bouncer (`CrystalBouncer.gd`)

**Source boss:** Earthrock Trilobyte
**Behavior:**
- Bounces off walls/floor/ceiling using collision normal reflection
- Random rotation variance (-PI/8 to PI/8) per bounce
- Trail line and afterimage (rastro) visual effects
- Self-destructs after 2 seconds or if stuck

---

### 3. Dark Arrow (`DarkArrow.gd`)

**Source boss:** Dark Mantis
**Properties:** `bypass_shield = true`, speed 420
**Behavior:**
- **Homing:** Searches for nearest target within tracker area every 0.05s for 0.4s
- `lerp_angle` smoothly turns toward target at 10x delta rate
- Applies gravity after 0.3s (arcs downward if no target)
- On wall hit: deactivates (fades to blue over 2 seconds)

---

### 4. Drift Diamond (`DriftDiamond.gd`)

**Source boss:** Avalanche Yeti
**Behavior:**
- Extends `MultiShotWeapon`
- Fires 5 projectiles in a fan pattern
- Speeds: `(initial_speed - |step * shot_number|)` horizontally, `step * shot_number` vertically
- Sprites rotated to match launch angle
- **Special:** Charged shot freezes lava in Inferno stage (via `FreezableLava` system)

---

### 5. Fire Dash (`FireDash.gd`)

**Source boss:** Burn Rooster
**Behavior:**
- **Regular:** 0.285s dash in facing direction, makes character invisible + provides damage
- **Charged:** Longer dash with ricochet — bounces off walls/floor/ceiling
  - Speed buildup: 1.1–1.2x per bounce, up to 5 ricochets
  - Speed capped at 800 horizontal, 500 vertical
  - Provides invulnerability
- Supports 8 directional inputs
- PitchBlack light support: illuminates dark areas during dash

---

### 6. Thunder Dancer (`ThunderDancerWeapon.gd`)

**Source boss:** Gigabolt Manowar
**Behavior:**
- **Regular:** Single shot + light effect
- **Charged:** Grants 3 dash charges, each consumed on use (expire after 1 second)
  - Each dash: 0.12s duration, 800 speed, invisible + invulnerable
  - Can chain by pressing fire during a dash to queue next
  - Post-dash invulnerability: 0.25s

---

### 7. Optic Shield (`OpticShieldWeapon.gd`)

**Source boss:** Optic Sunflower
**Behavior:**
- **Regular:** Spawns a rotating shield around character (replaces any previous shield — only one active)
- **Charged:** Spawns charged variant (separate scene, larger/stronger)
- Custom fire override: charge level 3+ fires charged, otherwise regular

---

### 8. Squeeze Bomb (`SqueezeBomb.gd`)

**Source boss:** Gravity Antonion
**Properties:** `continuous_damage = true`, `bypass_shield = true`
**Behavior:**
- Remains for `duration` (3.0s), dealing damage every 0.064s to all targets in area
- Slowly moves forward (`move_speed = 100`), decelerating to 0 over duration
- Flash white on spawn, "expire" animation on end
- Deflectable: on deflect, stops and plays expire

---

### 9. GigaCrash (`GigaCrashWeapon.gd`) — Full Icarus Special

**Requirement:** Full Icarus armor set active
**Charge mechanic:** Gains 1 ammo per enemy hit (minimum 0.2s between charges)
**On fire:**
- Uses WeaponStasis (locks character movement)
- Makes character invisible + invulnerable
- Color cycling effect when fully charged (palette tween loop)
- Screen-clearing damage

---

### 10. XDrive (`XDrive.gd`) — Full Hermes Special

**Requirement:** Full Hermes armor set active
**Charge mechanic:** Same as GigaCrash — gains ammo per hit
**On fire:**
- Buff-based: grants invulnerability, speed boost
- Drains 5 ammo/second while active
- Deactivates at 0 ammo
- Color cycling palette effect when charged
- Emits `xdrive` event (for BossAchievementHandler X-Drive Dodge achievement)

---

## Damage Values Reference

| Weapon | Regular | Charged | To Bosses | Weakness |
|---|---|---|---|---|
| Buster (Lemon) | 1.0 | varies by level | 1.0 | — |
| Boss Weapons | varies | varies | 1.0 (default) | varies per boss |
| GigaCrash | — | high | universal weakness | always weakness |
| Ride Armor Punch | high | — | varies | can guard break |
