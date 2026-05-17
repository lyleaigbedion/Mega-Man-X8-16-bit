# Boss System

## Boss AI (`src/Actors/Bosses/BossAI.gd`)

The core boss behavior controller. Generates a randomized attack order and executes attacks when the boss is idle.

### Attack Order Generation

- `order_size: int = 32` — Total attacks in the pre-generated order
- **Guaranteed variety:** All attacks appear at least once before any repeats
- **No triple repeats:** Rerolls if the same attack would appear 3 times consecutively
- **Exception list:** These abilities are never added to the attack pool: `["EnemyStun", "BossStun", "Intro", "Idle", "FlyIdle", "BossDeath"]`

### Attack Timing

Dynamic timer between attacks:
```
wait_time = rand_range(time_between_attacks.x, max_time)
```
Where `max_time` scales with remaining health — bosses attack **faster as they lose HP**.

### Desperation Attack

- `desperation_threshold: float = 50%` — Health percentage trigger
- When health drops below threshold:
  - Plays angry boss music (`Event.play_angry_boss_music`)
  - Triggers the desperation-flagged attack
- After desperation ends: removes desperation attack from future rotation

### Idle Detection

The AI only triggers attacks when the boss is currently executing the `"Idle"` ability. This prevents attack interruption.

### RNG Integration

Reports attack order to `BossRNG.decided_attack_order()` for deterministic tracking. The seed changes per-boss defeat (+100 to +800), per-death (+1), and per-stage-select visit (+20).

---

## Boss Damage (`src/Actors/Bosses/BossDamage.gd`)

Extends `EnemyDamage` with boss-specific damage calculation.

### Normal Hits

```
damage = inflicter.damage_to_bosses * damage_reduction
```
Default: 1 unit = 1 health bar pip. Invulnerability: 0.06s.

### Weakness Hits

Each boss has a `weakenesses: Array` of strings checked against projectile names:

```
damage = inflicter.damage_to_weakness * weakness_multiplier * damage_reduction
```

- **Normal weakness:** Invulnerability 1.75s
- **Charged weakness** (projectile name contains "Charged" or "Punch"): Invulnerability 2.15s, emits `charged_weakness_hit` signal (triggers BossStun)
- `"GigaCrash"` is **always** added as a universal weakness

### Dynamic Damage Reduction

Bosses emit a `damage_reduction` signal to halve incoming damage during desperation attacks:
- During desperation: `damage_reduction = 0.5`
- After desperation ends: `damage_reduction = 1.0`

### Activation Timing

Damage is deactivated until the boss intro concludes. If damage is somehow received early, it forces activation.

---

## Boss Stun (`src/Actors/Bosses/BossStun.gd`)

Triggered by `charged_weakness_hit` signal from BossDamage:
- Interrupts all current moves
- Applies knockback in hit direction with horizontal velocity + upward launch
- Ends when boss lands on floor

---

## Boss Death (`src/Actors/Bosses/BossDeath.gd`)

Multi-tempo cinematic death sequence:

1. **Freeze frame:** Pauses game for `freeze_time` (default 1.0s)
2. **Explosion phase:** Particles and sound for ~10 seconds
3. **Background transitions:** Alpha/color changes through 6 visual tempos
4. **Sprite effects:** Darkening and fading
5. **Screen flash** at end
6. **Reploid transformation** (if weapon already collected — no double-weapon-get)

Post-death:
- Saves defeated boss flag to `GlobalVariables`
- Adds weapon collectible to save data via `GameManager`
- Calls `BossRNG.boss_defeated(boss_name)`
- Calls `GameManager.end_boss_death_cutscene()`

---

## Boss Intro (`src/Actors/Bosses/BossIntro.gd`)

Responds to event chain: `boss_door_open` → `boss_cutscene_start` → `warning_done`

Starts cutscene, plays boss music, shows health bar filling with sound effect.

`GenericIntro.gd` adds dialogue support with skip-if-already-seen logic via `GameManager.was_dialogue_seen()`.

Emits `intro_concluded` to activate BossAI.

---

## Individual Bosses

### 1. Bamboo Pandamonium (`src/Actors/Bosses/BambooPandamonium/`)

**Stage:** Booster Forest

**Attacks:**
| Attack | Description |
|---|---|
| **PandaDash** | Dash attack — only executes if bamboo barriers are present. Prepares, dashes at horizontal velocity, decelerates, turns. |
| **PandaGrenades** | 4-shot grenade volley with varying speeds/heights. First grenade distance-matches player (clamped 260–400). Claw appear/retreat animations. |
| **BambooSlash** (Desperation) | Multi-slash attack. 0.5x damage reduction. Creates slash warnings at player position with rotating angles (4+ pairs). Activated on "slashed" signal. |
| **BambooMissiles** | 2 guided missiles at different speeds. First missile distance-matches player (clamped 400–1000). Missiles arc downward. |

**AI Override:** Forces a dash attack after every bamboo attack. Prevents consecutive dashes.

**Damage Override:** Ignores projectiles hitting from below (y > +17 from position), except RideArmor, Optic, and Fire weapons.

**Unique Mechanic:** Bamboo barriers (separate entities with 32 HP each) must be destroyed. Dash only activates with barriers present.

---

### 2. Optic Sunflower (`src/Actors/Bosses/OpticSunflower/`)

**Stage:** Troia Base

**Attacks:**
| Attack | Description |
|---|---|
| **ShiningRay** | Rotating laser beam sweeping the arena (-90° to 270° over 5 seconds). Raycast-based collision. |
| **OpticGun** | Bouncing gun projectile that ricochets between walls at calculated positions. |
| **Optic360** | 360-degree laser attack. |
| **OpticTeleport** | Teleports through 7 pre-calculated ceiling positions. Fixed order: `[5,2,6,3,1,4,0]`. Deactivates hitbox during teleport. |
| **OpticCrush** (Desperation) | Rage animation with 0.5x damage reduction. Emits crush beam after preparation. 3-second duration. |

**AI Override:** After every attack, inserts teleport (attack index 3) into the order.

---

### 3. Dark Mantis (`src/Actors/Bosses/DarkMantis/`)

**Stage:** Pitch Black

**Attacks:**
| Attack | Description |
|---|---|
| **DarkDash** | Forward dash into double slash combo. First slash launches upward, second fires a projectile aimed at player. |
| **DarkDive** | Wall-jump diving attack. Jumps to wall, wall-slides, wall-jumps 1–2 times, dives on player when above them. Halved gravity during walljumps. |
| **DarkArrows** | Triple arrow volley fired twice. Speed increases per projectile based on player distance (min 200). |
| **DarkHug** (Grab) | Dashes toward player, grabs them. Drains 1 HP every 0.5s while self-healing 5 HP. Player mashes out (5 presses or 3s). Kills player if HP reaches 0 during grab. |
| **DarkSlash** (Desperation) | Flies to screen center, 5 cross-slash attacks with alternating directions. 0.5x damage reduction. Increasing speed (0.45s → 0.15s between cuts). |
| **DarkWave** | Wave projectile attack. |

---

### 4. Avalanche Yeti (`src/Actors/Bosses/AvalancheYeti/`)

**Stage:** Central White

**Attacks:**
| Attack | Description |
|---|---|
| **IceDash** | Accelerating dash, stops at player or wall, uppercut launch, gravity fall with landing shake. |
| **IceStomp** | Double ground stomp creating snow waves. Decelerates before each stomp. Fires `snow_wave` projectile. |
| **IceSpikes** | Ice projectile attacks. |
| **IceJump** | Jump-based attack. |
| **IceStorm** (Desperation) | 0.5x damage reduction. Activates ice shooter for 2.5 seconds with particles. |

---

### 5. Gigabolt Manowar (`src/Actors/Bosses/GigaboltManowar/`)

**Stage:** Dynasty

**Attacks:**
| Attack | Description |
|---|---|
| **GigaThunder** | Moves to calculated position, fires 3 lightning flashes at specific angles, teleports to center above arena, descends. |
| **GigaStorm** | Storm attack. |
| **GigaLightning** | Lightning attack. |
| **StrongLightning** | Enhanced lightning variant. |
| **SlowPursuit** | Slow pursuit movement. |
| **Stomp** | Stomp attack. |

**Sub-entities:** Spawns Jellyfish enemies.

---

### 6. Gravity Antonion (`src/Actors/Bosses/GravityAntonion/`)

**Stage:** Primrose

**Attacks:**
| Attack | Description |
|---|---|
| **GravityThrow** | Bouncing projectile with preparation animation. |
| **GravityBurrow** | Burrows underground (invulnerable), repositions to player X, erupts upward. Contact damage off during burrow, on during jump. |
| **GravityHurl** | Throw-based attack. |
| **GravitySummon** | Summons gravity boxes. |
| **GravityProjectilePursuit** | Guided projectile attack. |
| **GravityCrash** (Desperation) | Rage + roar, emits "start_desperation" signal, 0.5x damage reduction, 4-second duration. Deactivates GravityHurl on first use. |

**Sub-entities:** GravityBox (destructible, spawned by GravityBoxSpawner).

---

### 7. Earthrock Trilobyte (`src/Actors/Bosses/EarthrockTrilobyte/`)

**Stage:** Metal Valley

**Attacks:**
| Attack | Description |
|---|---|
| **EarthPursuit** | Chases player or armor. Tween-based acceleration. Stops on wall hit, target overshoot, or 1.0s timeout. Special armor-pursuit logic. |
| **EarthCrystals** | 3 crystal attacks at player position with 80-unit offsets. Warning indicators before each eruption. |
| **EarthThrow** | Throw attack. |
| **EarthWave** | Wave attack. |

**Unique Mechanic:** Armor system (`TriloArmor.gd`, `TriloShield.gd`) and guard break mechanic. Boss has armored phases that must be stripped via ArmorBounce, ArmorDashDetector, ArmorJump.

---

### 8. Burn Rooster (`src/Actors/Bosses/BurnRooster/`)

**Stage:** Inferno

**Attacks:**
| Attack | Description |
|---|---|
| **FireCombo** | Low kick → high kick → optional roundhouse. Speed scales with player distance. Low kick fires fast projectile (800 speed). Roundhouse fires phoenix + backward launch. |
| **FireKnee** | 0.55s charge, then forward dash with fire particles and vertical launch. |
| **FireRicochet** | Ricochet projectile attack. |
| **FireWalls** (Desperation) | 0.5x damage reduction. Jumps to center, spits fire walls on both screen edges. Emits `ready_for_stun` signal. |

**Sub-entities:** Lava, RisingLava, FirePillar, PhoenixProjectile, LandProjectile.

---

### 9. Copy Sigma (`src/Actors/Bosses/CopySigma/`)

**Stage:** Gateway (final gateway boss)

**Attacks:**
| Attack | Description |
|---|---|
| **CopyDash** | Double-dash-slash combo at 460 speed. High slash then low slash. Aborts if player escapes between slashes. |
| **CopyHighSlash** | Low dash (550 speed) into upward slash. Creates wave projectile on rising slash. 500 jump speed launch. |
| **CopyWallJump** | Wall jump attack. |
| **CopyEyeFlare** | Eye flare attack (Line2D, spike projectiles). |

**Sub-entities:** LandSpikeProjectile, WallSpikeProjectile, FireLand.

---

### 10. Satan Sigma (`src/Actors/Bosses/SatanSigma/`)

**Stage:** Sigma Palace

**Attacks:**
| Attack | Description |
|---|---|
| **GroundCombo** | 3-slash ground combo. Slash 1 (screenshake, 220 speed). Slash 2 (100 speed). Optional Slash 3 aimed at player if above, fires directed projectile. |
| **LanceThrow** | Jump + laser targeting → throws lance at player position (raycast collision). Can throw 2 lances. Dynamic gravity scaling. |
| **AirCombo** | Aerial combo. |
| **JumpCombo** | Jump-based combo. |
| **SigmaLaser** | Laser attack. |
| **SigmaWall** | Wall-based attack. |
| **OverdriveAttack** (Desperation) | Charges cannon → fires sigma laser (pushes self backward). 2.4s duration. Multiple screen flashes. Emits `ready_for_stun` signal. |

---

### 11. Vile (`src/Actors/Bosses/Vile/`)

**Stage:** Noah's Park (intro), Jakob Elevator (rematch), Gateway (optional)

**Attacks:**
| Attack | Description |
|---|---|
| **VileDash** | Forward dash, ends if hitting wall, player jumps above, or 0.55s passes. |
| **VileCannon** | Generic shot system. Configurable: projectile, shot count, speed, aim-at-player option. |
| **VileMissiles** | Missile variant. |
| **VileAirCannon** | Air cannon shots. |
| **VileAirCannonAngled** | Angled air shots. |
| **VileAirDash** | Air dash. |
| **VileJump** | Jump attack. |
| **VileLightning** | Lightning attack. |
| **VileLightningBeam** | Beam variant. |
| **FirePillar** | Fire pillar attack. |

**Devil Bear / Vile Ride Armor** (`src/Actors/Bosses/DevilBear/`):
- Vile's mech suit phase with DashPunch, JumpStomp, PursuitPunch attacks
- Has its own death sequence (`RideArmorDeath.gd`)

---

### 12. Lumine (`src/Actors/Bosses/Lumine/`)

**Stage:** Sigma Palace (final boss, two phases)

#### Phase 1 — Lumine

**AI (`LumineAI.gd`):**
- Fixed attack order: `[0,1,2,3,4,5,6,7]` (or loaded from `GameManager.lumine_boss_order`)
- Timer between attacks increases by 0.8s each attack (clamped 0–7), starting at 5s
- 8 distinct attacks (one per MMX8 boss weapon theme)

#### Phase 2 — Seraph Lumine

**AI (`SeraphBossAI.gd`):**
- Fixed handcrafted attack order (44+ entries) cycling through: rays(0), dive(1), blast(2), tackle(3)
- Pattern: rays always starts a cycle, followed by alternating combinations

**Phase 2 Attacks:**
| Attack | Description |
|---|---|
| **ParadiseBlast** | Pursues player position, charges cannon, fires beam with knockback. |
| **ParadiseDive** | Dive attack. |
| **ParadiseRays** | Ray attack. |
| **ParadiseTackle** | Tackle attack. |
| **RotatingLaser** | Rotating laser. |
| **RotatingCrystals** | Crystal attack. |

**Unique mechanics:** Phase transition (`Transform.gd`, `DeathTransform.gd`), `TrilobyteGarments.gd` (mimics other bosses), `Darkness.gd`, `DeathWall.gd`.

---

### 13. Cutman (`src/Actors/Bosses/Cutman/`)

**Secret boss.** Classic Mega Man 1 boss with custom smooth turning (scale tween).

Attacks: Jump, Pursuit, Throw (scissors boomerang), Tesora.

---

### 14. Giant Mechaniloid (`src/Actors/Bosses/GiantMechaniloid/`)

**Mini-boss** in Noah's Park intro stage. Checkpoint-aware: destroys self past checkpoint 3.

Attacks: Laser, LaserEye, Smash, Swipe. Separate head/body damage components with parallax-like sprite offset.

---

### 15. King Crab (`src/Actors/Bosses/KingCrab/`)

Attacks: ClawAttack, KingCrabWalk. Has shield claw, custom stun, feet-based mechanics.

---

### 16. Copy Reploid (`src/Actors/Bosses/CopyReploid/`)

Transform mechanic via `TransformReploid.gd` (mimics player).

---

### 17. Secret Boss 1 (`src/Actors/Bosses/SecretBoss1/`) — Wind-themed

**Attacks:**
| Attack | Description |
|---|---|
| **DoubleDash** | Two forward dashes (550 speed) with slash combos. First ends in downslash or rising slash based on player position. |
| **WhirlwindPunch** | Punch creating wind + ball projectile. Ball targets floor via raycast. Aims up if player is above. |
| **WhirlwindJump** | Jump attack. |
| **VergilAttack** | Named after DMC's Vergil — sword attack. |
| **Windball** | Wind projectile. |

**Lifesteal:** Heals boss for 10 HP whenever player takes damage. Activates after intro.

---

### 18. Secret Boss 2 (`src/Actors/Bosses/SecretBoss2/`) — Holy-themed

**Attacks:**
| Attack | Description |
|---|---|
| **HolyBeam** | Horizontal or diagonal laser based on player height (threshold: 64 units). 1.0s charge, 1.6s fire with screenshake. |
| **HolyDance** | Spins toward arena center, spawns 10 projectile balls in random spread. |
| **HolyCurse** | Swipe creating explosive smoke. |
| **HolySpikes** | Spike attack. |
| **CounterBall** | Counter projectile. |
| **DamageReflector** | Reflects damage back. |

**AI:** Fixed 5.0 second timer between all attacks.

**Unique mechanics:** VeilManager (stealth/veil system), ShiningExplosion, VerticalFlash.
