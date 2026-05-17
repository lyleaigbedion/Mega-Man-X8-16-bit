# Enemy System

## Base Enemy Class (`src/Actors/Modules/Enemy/Enemy.gd`)

Extends `AbilityUser`. All enemies inherit from this.

**Properties:**
- `spawn_at_start: bool` — Whether to spawn immediately or wait for trigger
- `spawn_direction: int` — Initial facing direction
- `shield` — Reference to enemy's shield node (if any)
- `things_to_hide_on_death: Array` — Nodes hidden during death animation

**Signals:** `shield_hit`, `guard_break`, `external_event`, `got_hit`, `combo_hit`, `crushed`, `damage_target`, `spawned_child`

**Collision:** Layer bit 3 set for all enemies. Wall collision via raycasts.

---

## Enemy AI System (`src/Actors/Enemies/AI.gd`)

Event-driven AI controller. Maps game events to ability activation lists:

| Trigger | When |
|---|---|
| `on_enter_screen` | Enemy becomes visible |
| `on_exit_screen` | Enemy leaves screen |
| `on_idle` | No other moves executing |
| `on_see_player` | Player enters vision Area2D |
| `on_touch_player` | Physical contact with player |
| `on_damage_on_touch_player` | Damage-on-touch contact |
| `on_get_hit` | Takes damage |
| `on_shield_hit` | Shield absorbs a hit |
| `on_guard_break` | Shield broken |
| `on_death` | Health reaches zero |
| `on_hit_wall` | Collides with wall |
| `on_external_event` | External signal received |

**Vision system:** Area2D ("vision") detects player entry/exit.

**Door awareness:** AI deactivates during door transitions, reactivates after.

---

## Simple AI (`src/IA/BaseEnemyIA.gd`)

Signal-based AI for simpler enemies:
- Uses `player_detector` Area2D
- Emits: `go_left`, `go_right`, `go_up`, `go_down`, `attack`
- When player nearby: turns to face them and attacks
- When no player: turns randomly every 2 seconds

---

## Enemy Damage (`src/Actors/Modules/Enemy/EnemyDamage.gd`)

### Damage Calculation
```
final_damage = damage_value * damage_reduction
final_damage = clamp(final_damage, minimum_damage=0.1, 1024)
```

### Damage Flow
1. Area2D `body_entered` → detects "Player Projectile" group
2. Calls `hit()` on the projectile
3. `damage()` → `reduce_health()`
4. `apply_invulnerability_or_death()`

### Features
- Invulnerability time after hit (configurable, default 0.0)
- Minimum damage threshold: 0.1
- Dynamic damage reduction multiplier (default 1.0)
- Flash shader on hit (`Flash`, `Should_Blink` shader params)
- Shield awareness: if shield faces projectile, damage ignored unless `bypass_shield`
- DPS tracking for debug
- Deactivates on character death and player death

---

## Enemy Shield (`src/Actors/Modules/Enemy/EnemyShield.gd`)

- Extends `HitDetector`
- `breakable: bool` — Whether shield can be broken
- Deflects projectiles entering shield area
- Emits `guard_broken` if hit by guard-breaking projectile
- Ride armor hits always cause guard breaks
- `on_direct_hit()` handles melee hits against shield

---

## Enemy Death (`src/Actors/Modules/Enemy/EnemyDeath.gd`)

- Plays explosion particles for `explosion_duration` (default 2.0s)
- Spawns items via `GameManager.get_next_spawn_item()`
- Emits remain particles
- Interrupts all moves on death

**`LongEnemyDeath`** variant spawn chances:
- 85% health, 5% life, 5% ammo
- 30% big, 50% small, 0.1% rare

**`TurnReploidDeath`** (Gateway bosses):
- Emits `gateway_boss_defeated` signal
- Spawns guaranteed health items

---

## Enemy Stun (`src/Actors/Modules/Enemy/EnemyStun.gd`)

- Breaks shield, plays break VFX/sound
- Duration: 1.25s default
- Optional shield reactivation after stun ends
- Optional gravity processing during stun

---

## Spawner System (`src/Actors/Scripts/Spawner.gd`)

Controls when enemies appear and disappear.

### Spawn Conditions (ALL must be true)
- Not currently on screen
- Player is nearby (within `maximum_distance`)
- Wait time has elapsed since last despawn

### Despawn Conditions (ANY triggers despawn)
- Player not nearby AND not on screen
- Off-screen time exceeds `active_time_offscreen` (default 8.0s)

### Configuration
| Property | Default | Purpose |
|---|---|---|
| `wait_time_before_respawn` | 6.0s | Cooldown between spawns |
| `active_time_offscreen` | 8.0s | How long enemy stays alive off-screen |
| `custom_vars` | {} | Dictionary injected into spawned enemy |
| `precise_area_spawn` | false | Tighter spawn area logic |

Connects death/zero_health signals for respawn tracking.

---

## Respawner System (`src/System/Respawn/Respawner.gd`)

More sophisticated than basic Spawner:

- Manages groups of enemies as "Watched" objects
- Packs enemy scenes for reinstancing on respawn
- Tracks positions for exact respawn locations
- `minimum_death_duration: 3.0s` — Before respawn mark activates
- `on_exit_despawn_after: 10.0s` — Offscreen time before despawning alive enemies
- **Checkpoint-aware:** Deactivates based on checkpoint progression
- Separate handling for `starter_enemies` (spawn_at_start) vs regular enemies

---

## Attack Ability Base (`src/Actors/Enemies/AttackAbility.gd`)

All boss and enemy attacks extend this. Provides:

### Player-Relative Helpers
- `turn_and_face_player()` — Face toward player
- `is_player_nearby_horizontally()` — Distance check
- `is_player_above()` — Vertical position check
- `get_distance_from_player()` — Absolute distance
- `get_player_direction_relative()` — Direction vector to player

### Raycasting
- `raycast_forward()` / `raycast_upward()` / `raycast_downward()`
- Wall/ceiling distance calculation

### Speed Management
- `decay_speed()` — Gradual deceleration
- `tween_speed()` — Smooth acceleration via tween
- `force_movement()` — Direct movement application

### Projectile Spawning
- `fire()` — Generic fire function
- `instantiate_projectile()` — Create projectile instance
- `shoot_towards_player()` — Aimed projectile

### Flags
- `desperation_attack: bool` — Marks as desperation attack
- `screenshake(value)` — Camera shake on impact

---

## Grab Attack (`src/Actors/Enemies/GrabAttack.gd`)

Player-mashing escape mechanic:
- Counts button presses across fire/jump/dash/directions
- Auto-releases after **5 mashes** or **3 seconds**
- Handles ride armor ejection if player is riding
- Repositions player to safe position (wall-aware)

---

## Enemy Types

### Regular Enemies (by directory)

| Enemy | Location | Behavior |
|---|---|---|
| **Metool** | `Enemies/Metool/` | Classic hardhat enemy, hides under helmet |
| **MetoolRider** | `Enemies/MetoolRider/` | Metool on a vehicle |
| **ShieldReploid** | `Enemies/ShieldReploid/` | Reploid with frontal shield |
| **SwordReploid** | `Enemies/SwordReploid/` | Melee reploid |
| **Turret** | `Enemies/Turret/` | Stationary shooting enemy |
| **Drone** | `Enemies/Drone/` | Flying drone |
| **SmallBat** | `Enemies/SmallBat/` | Small flying bat (morcego) |
| **Small Bee** | `Enemies/Small Bee/` | Small flying bee |
| **QueenWasp** | `Enemies/QueenWasp/` | Large wasp enemy |
| **Fish** | `Enemies/Fish/` | Aquatic enemy |
| **SmallCrab** | `Enemies/SmallCrab/` | Small crab enemy |
| **MantaRay** | `Enemies/MantaRay/` | Manta ray enemy |
| **Servbot** | `Enemies/Servbot/` | Light/dark Servbot variants |
| **Servbomb** | `Enemies/Servbomb/` | Explosive Servbot |
| **BigMechaniloid** | `Enemies/BigMechaniloid/` | Large mechaniloid |
| **BikeReploid** | `Enemies/BikeReploid/` | Motorcycle enemy |
| **Placas** | `Enemies/Placas/` | Platform-based enemy |
| **WallEnemy** | `Enemies/WallEnemy/` | Wall-mounted enemy |
| **Wheeler** | `Enemies/Wheeler/` | Wheeled enemy |
| **Ventilador** | `Enemies/Ventilador/` | Fan/wind enemy |
| **Throwers** | `Enemies/Throwers/` | Projectile-throwing enemy |
| **ShieldFlier** | `Enemies/ShieldFlier/` | Flying enemy with shield |
| **LaserLine** | `Enemies/LaserLine/` | Laser obstacle enemy |
| **LineObstacle** | `Enemies/LineObstacle/` | Line-based obstacle |
| **Conjuntivite** | `Enemies/Conjuntivite/` | Eye enemy |
| **CospeBola** | `Enemies/CospeBola/` | Ball enemy |
| **GroundPizza** | `Enemies/GroundPizza/` | Ground-based enemy |
| **RidearmorReploid** | `Enemies/RidearmorReploid/` | Enemy in ride armor |
| **SigmaEnemy** | `Enemies/SigmaEnemy/` | Sigma Palace enemy |
| **Big Tractor** | `Enemies/Big Tractor/` | Large vehicle enemy |
| **Missile Tractor** | `Enemies/Missile Tractor/` | Missile-launching tractor |

### GameManager Drop System

When an enemy dies, `GameManager.get_next_spawn_item()` determines drops:
- 25% chance to drop anything at all
- If dropping:
  - Small health / Big health / Small ammo / Big ammo / Extra life (0.1%)
  - Weighted distribution varies by enemy type (LongEnemyDeath: 85% health focus)
