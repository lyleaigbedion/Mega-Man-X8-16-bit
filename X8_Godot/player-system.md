# Player System

## Character.gd (`src/Actors/Character.gd`)

Extends `AbilityUser`. Adds wall detection, input gating, and collision event detection.

### Wall Detection — 12 Raycasts

The character has 6 wall-check raycasts and 6 walljump-check raycasts:

- `wallcheck_left`, `wallcheck_left2`, `wallcheck_left3` — Left wall detection (top/mid/bottom)
- `wallcheck_right`, `wallcheck_right2`, `wallcheck_right3` — Right wall detection
- `walljumpcast_left`, `walljumpcast_left2`, `walljumpcast_left3` — Left walljump reach
- `walljumpcast_right`, `walljumpcast_right2`, `walljumpcast_right3` — Right walljump reach

`low_jumpcasts` (the bottom pair: `walljumpcast_left3/right3`) can be toggled on/off with a 0.05s activation delay to prevent immediately re-grabbing a wall after jumping off.

**`is_colliding_with_wall()`** — Returns `-1` (left wall), `1` (right wall), or `0` (no wall). Uses collision normal angle checking with 0.25 tolerance.

**`is_in_reach_for_walljump()`** — Uses the wider walljump raycasts for more generous wall detection.

### Input Gating

`listening_to_inputs: bool = true` — Master gate. All `get_action_pressed/just_pressed/strength/just_released` return false/0 when disabled. Used during cutscenes, death, and forced movement.

### Per-Frame Checks

Every physics frame, Character runs:
1. `check_if_should_set_alpha_to_1()` — Restores sprite opacity after invulnerability ends
2. `check_for_headbump()` — Emits `headbump` signal on ceiling collision
3. `check_for_land(delta)` — Emits `land` signal on floor contact, updates `time_since_on_floor`
4. `check_for_low_health()` — Applies alert shader when HP < 25% of max
5. `check_for_dash()` — Emits global `input_dash` event on dash press (for DashJump buffering)

---

## Player.gd (`src/Actors/Player.gd`)

Extends `Character`. The actual player entity.

### Key Variables

| Variable | Type | Default | Purpose |
|---|---|---|---|
| `current_armor` | Array | `["no_head","no_body","no_arms","no_legs"]` | Equipped armor slots |
| `dashfall` | bool | false | Currently in dash-fall momentum state |
| `dashjumps_since_jump` | int | 0 | Consecutive dash jumps (resets on land) |
| `colliding` | bool | true | Can disable all collision |
| `using_upgrades` | bool | false | Whether using armor upgrades |
| `grabbed` | bool | false | Grabbed by enemy (Dark Mantis) |
| `ride` | Node2D | null | Reference to mounted Ride Armor |
| `block_charging` | bool | false | Prevents charge shot |
| `flash_timer` | float | 0.0 | Damage flash countdown |

### Armor System

Two complete armor sets from Dr. Light capsules:

#### Hermes Armor (Speed-focused)

| Piece | Effect |
|---|---|
| Head | `charge_time_reduction = 0.45` (45% faster charge), disables JumpDamage ability |
| Body | `damage_reduction = 33%`, no knockback prevention, enables LifeSteal |
| Arms | Triple shot (Hermes Buster), upgraded arm cannon sprite, infinite regular ammo |
| Legs | Ghost dash (invulnerability during dash for 0.475s), 0 air jumps, max 1 airdash |

#### Icarus Armor (Defense-focused)

| Piece | Effect |
|---|---|
| Head | No charge reduction, enables JumpDamage ability |
| Body | `damage_reduction = 50%`, prevents knockbacks entirely, disables LifeSteal |
| Arms | Laser shot (Icarus Buster), upgraded arm cannon sprite, infinite charged ammo |
| Legs | Double jump (2 air jumps), max 2 airdashes, no dash invulnerability |

**Full armor detection:** `is_full_armor()` returns `"hermes"`, `"icarus"`, or `"no_armor"` by counting +1 for Hermes pieces and -1 for Icarus pieces.

- Full Hermes unlocks **XDrive** (speed buff special weapon)
- Full Icarus unlocks **GigaCrash** (screen-clearing special weapon)

### Instant Death Triggers

- `spike_touch()` — Spike contact (unless riding Ride Armor)
- `lava_touch()` — Lava contact (unless riding)
- `void_touch()` — Bottomless pit

### Visual Effects

- `flash()` — White flash shader for 0.034 seconds on damage
- Palette swapping via 6 shader color channels (weapon-based)
- `reduce_hitbox()` / `increase_hitbox()` — Toggles collision shape size during dashes

---

## Player States — Complete Reference

### State Transition Map

```
IDLE ──→ Walk (direction pressed)
     ──→ Jump (jump pressed, coyote OK)
     ──→ DashJump (dash+jump, coyote OK)
     ──→ Dash (dash pressed)
     ──→ Fall (floor disappears)
     ──→ Damage (hit) / Death (zero HP)

WALK ──→ Idle (release direction)
     ──→ Jump / DashJump / Dash / Fall / Damage / Death

JUMP ──→ Fall (ascent ends → EndAbility)
     ──→ DashFall (if was dash-jumping)
     ──→ WallSlide (pressing toward wall while falling)
     ──→ Damage / Death

FALL ──→ Idle (touch floor)
     ──→ Walk (touch floor + pressing direction)
     ──→ WallSlide (falling + wall contact + pressing toward wall)
     ──→ WallJump (jump pressed + near wall)
     ──→ DashWallJump (dash pressed + near wall)
     ──→ AirDash (dash pressed + airborne + airdash count > 0)
     ──→ Damage / Death

DASH ──→ Idle (dash ends on floor)
     ──→ DashJump (jump pressed during dash)
     ──→ DashFall (leaves floor → starts dashfall flag)
     ──→ Damage / Death

WALLSLIDE ──→ WallJump (jump pressed)
          ──→ DashWallJump (dash pressed)
          ──→ Fall (release wall direction / lose wall contact)
          ──→ Idle (reach floor)

WALLJUMP ──→ DashWallJump (dash pressed within 0.25s)
         ──→ Fall (ascent ends)
         ──→ WallSlide (contact new wall while falling)
         ──→ Another WallJump (re-press near wall)

DAMAGE ──→ Idle/Fall (duration expires or wall collision + pressing toward wall)
       ──→ Death (zero HP)

DEATH ──→ (Terminal → GameManager.on_death() → respawn or game over)
```

### Idle (`Idle.gd`)

- **Start:** On floor
- **End:** Not on floor
- **Setup:** Zeros horizontal speed, deactivates low jumpcasts
- **Update:** Sets direction from input, updates conveyor belt bonus speed
- **Listens:** `shot_layer_enabled/disabled` — Plays "recover" animation when shot layer toggles

### Walk (`Walk.gd`)

- **Start:** On floor AND pressing direction AND not colliding with wall in that direction
- **End:** Not on floor, OR wall in press direction, OR (after 0.02s minimum) no direction pressed
- **Ramp-up:** For the first 0.08s when starting from Idle, moves at 1/4 speed (`horizontal_velocity/4`)
- **Animation:** Plays `walk_start` when transitioning from Idle, then `walk` when animation finishes
- **`should_execute_on_hold()` = true** (activates while direction held)
- **Shot position offset:** `Vector2(6, -2)`

### Jump (`Jump.gd`, extends Fall)

- **Start:** `has_just_been_on_floor(0.1)` (coyote time) AND last ability was not DashJump
- **Input buffer:** 0.1s leeway (recent presses count)
- **Variable-height jump:** Releasing jump early zeroes vertical speed (after `minimum_upwards_time`)
- **Jump curve — two phases:**
  1. **Full speed** (first 19% of 0.625s max): Applies full `jump_plus_ground_velocity` upward
  2. **Slowdown** (remaining 81%): Progressively reduced velocity via `calculate_slowdown_value()` = `(max_time - fullspeed_time - slowdown_time) / (max_time - fullspeed_time)`, reaching 0 at max time
- **End:** On floor AND animation has changed (character went up and came down)
- **Headbump:** On ceiling hit, zeroes vertical speed

### Fall (`Fall.gd`)

- **Start:** Not on floor
- **End:** On floor
- **Setup:** Nudges character down 1px (`global_position.y += 1`)
- **Update:** Applies gravity, switches to fall animation when descending, zeroes bonus horizontal speed
- **DashFall:** If `character.dashfall == true`, moves at 210 speed instead of 90
- **Jumpcast delay:** Enables low walljump raycasts after 0.05s delay (prevents instant wall re-grab)

### Dash (`Dash.gd`)

- **Start:** Not facing wall AND on floor
- **Duration:** 0.55s
- **Input buffer:** 0.1s leeway
- **Setup:** Emits `dash` signal, reduces hitbox, starts particles
- **Two-phase execution:**
  1. **Dashing** (on floor, timer < duration): Forces movement at `horizontal_velocity`, zeroes vertical speed (prevents falling off edges briefly)
  2. **Post-dash airborne**: Sets `can_dash = false`, applies gravity, transitions to fall
- **End:** Facing wall, OR landed after airborne, OR input released, OR duration expired, OR pressing opposite direction
- **Ghost Dash (upgraded):** When Hermes legs equipped: adds named invulnerability, shows ghost sprite duplicate with reduced alpha, ghost particle trail. Invulnerability lasts 0.475s even if dash continues.
- **Shot position offset:** `Vector2(18, 4)`

### DashJump (`DashJump.gd`, extends Jump)

- **Start:** Dash pressed AND dash input was recent (within dash duration 0.55s) AND Jump's start condition (coyote OK, not after another DashJump)
- **Setup:** Calls Jump setup, emits `dashjump` signal, increments `dashjumps_since_jump`
- **Fall transition:** Ends ability and sets `character.dashfall = true` (maintains momentum)

### AirDash (`AirDash.gd`, extends Dash)

- **Start:** Not on floor AND dash pressed AND not in WallJump (within 0.2s) AND `airdash_count > 0`
- **Resources:** `max_airdashes` (1 default, 2 with Icarus legs)
- **Setup:** Calls Dash setup, zeroes vertical speed (hover effect), decrements `airdash_count`
- **Reset resets:** `airdash_count` resets on: land, wallslide, walljump
- **Consumes:** DashJumping also decrements airdash count
- **Chaining:** If player releases input and re-presses dash while falling with available resources, can chain another airdash
- **End:** Pressing toward wall OR touching floor

### WallSlide (`Wallslide.gd`)

- **Start:** Not on floor AND not blocked AND wall contact AND falling (vertical speed > 0) AND pressing toward wall
- **Start delay:** 0.16s before wall sliding visually begins (particles activate)
- **Block timer:** After losing wall contact, re-entry blocked for 0.15s
- **Setup:** Emits `wallslide` signal, faces AWAY from wall
- **Update:** Presses into wall at `horizontal_speed = 90`, sets vertical speed to `jump_velocity` (controlled descent)
- **End:** On floor, OR no wall, OR not pressing toward wall
- **`should_execute_on_hold()` = true**

### WallJump (`Walljump.gd`, extends Jump)

- **Start:** Not on floor AND within walljump reach AND dash NOT pressed
- **Three-phase execution:**
  1. **Delay** (0–0.128s): No movement, no gravity. "Sticks" to wall.
  2. **Move-away** (0.128–0.208s): Moves away from wall at speed 75. Jump ascent + gravity begin.
  3. **Free** (after 0.208s): Full horizontal control with jump physics.
- **DashWallJump conversion:** During first 0.25s, pressing dash converts to DashWallJump
- **Position nudge:** 2px away from wall, 2px upward on start
- **Reset:** Can chain wall jumps by re-pressing near wall after releasing

### DashWallJump (`DashWallJump.gd`, extends WallJump)

- **Start:** Not on floor AND dash pressed AND within walljump reach
- **Override system:** Can be triggered mid-WallJump via `override_dash()` which fast-forwards timer
- **Move-away:** Moves at `horizontal_velocity * -facing_direction` (faster than WallJump's 75)
- **Fall transition:** Ends ability and sets dashfall (maintains momentum)
- **Reset:** If within walljump reach AND timer > 0.032s AND jump pressed, resets

### Damage (`Damage.gd`)

- **Trigger:** Listens to character `damage` signal (NOT polled)
- **Duration:** 0.6s knockback
- **Damage reduction:** Configurable % (Hermes 33%, Icarus 50%)
- **Last-chance mechanic:** If health > 3 AND `death_protection > 0` AND hit would kill, sets health to 1 instead. Consumes one death_protection charge.
- **Knockback:** Direction opposite to damage source, upward velocity = -jump_velocity
- **Icarus no-knockback:** If `prevent_knockbacks = true`, brief game pause (0.15s) + spark effect instead, ability ends immediately
- **End:** Timer exceeds 0.6s, OR knockbacks prevented, OR wall collision while pressing toward wall
- **`is_high_priority()` = true** — Overrides all non-passive abilities

### Death (`PlayerDeath.gd`)

- **Trigger:** Listens to character `zero_health` signal (NOT polled)
- **Sequence:**
  1. Emits `player_death`, pauses game, sets health to 0, deactivates player, disables all collision
  2. At 0.5s: Unpauses, hides sprite, plays death sound, shows explosion particles
  3. At 1.5s: Begins white-out (alpha increases)
  4. At 5.0s: Calls `GameManager.on_death()` (respawn or game over)
- **`is_high_priority()` = true** — Overrides everything

---

## Physics Values Summary

| Parameter | Value |
|---|---|
| Gravity | 900.0 |
| Max fall velocity | 375.0 |
| Default horizontal speed | 90.0 |
| DashFall horizontal speed | 210.0 |
| Jump velocity | 320.0 |
| Walk ramp-up period | 0.08s at 1/4 speed |
| Walk minimum time | 0.02s |
| Jump max time | 0.625s |
| Jump full-speed proportion | 19% of max time |
| Jump coyote time | 0.1s |
| Jump input buffer | 0.1s |
| Dash duration | 0.55s |
| Dash input buffer | 0.1s |
| Ghost dash invuln | 0.475s |
| WallSlide start delay | 0.16s |
| WallSlide block timer | 0.15s |
| WallJump start delay | 0.128s |
| WallJump move-away duration | 0.08s |
| WallJump move-away speed | 75 |
| Damage knockback duration | 0.6s |
| Damage flash duration | 0.034s |
| Max health | 32.0 |
| Low health threshold | < 25% of max |
| Floor snap length | 8.0 pixels |
| Death pause before explosion | 0.5s |
| Death white-out start | 1.5s |
| Death total sequence | 5.0s |

---

## Ride Armor (`src/Actors/Props/RideArmor/`)

A mountable mech suit found in certain stages.

- **Damage reduction:** 70% (`damage_reduction = 0.7`), minimum 1 damage
- **State machine:** Managed by child ability nodes: Ride, Idle, Fall, Walk, Dash, Punch, Shot, HoverJump, Damage, Eject, Death, Start, Shutdown, Deactivated
- **Music:** Has its own song that plays when mounted. Fades back to stage music after dismount (8s cycle).
- **Invulnerability:** Same dual system as Actor (timed + named sources)
- **Flash/blink:** Shader-based white flash and alpha blink effects
- **Stage end:** Force-ejects player after 12 seconds
- **Destruction:** Waits for song to finish, or 5-second delay on immediate destruction
