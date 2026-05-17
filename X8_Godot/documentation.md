# Mega Man X8 16-bit — Complete Project Documentation

## Overview

**Mega Man X8 16-bit** is a fan-made demake of the PlayStation 2 game *Mega Man X8*, rebuilt from scratch in **Godot Engine 3.5** with SNES-styled 16-bit pixel art. The game faithfully recreates X8's stages, bosses, weapons, and progression systems in the style of the classic SNES Mega Man X trilogy (X1–X3). It is fully playable from start to finish as the character X.

- **Engine:** Godot 3.5 (GDScript, `config_version=4`)
- **Resolution:** 398×224 native (pixel-perfect), test window 1194×672
- **Stretch mode:** `2d` with `keep` aspect ratio, GPU pixel snap enabled
- **Export target:** Windows Desktop (64-bit, embedded PCK), product name "Megaman X8FC"
- **Localization:** 4 languages — Brazilian Portuguese (`br`), English (`en`), Spanish (`es`), Portuguese (`pr`)
- **Version:** 1.0.0.9

## Credits

- **Alysson da Paz** — Developer, Pixel Art, Sound Mixing
- **LuizMiguel** — Consulting and Quality Assurance
- **Roberto Carlos Martinez Escudero** — Spanish Localization
- **Samuel "Streg" Oliveira** — Megaman 1 Boss Battle Remix
- Playtesters: LuizMiguel, Medivelion, FadinTV, Megamanx_Zero, Shinobi_Speedruns, Koalacwb64, Vhevert, JandersonSilvaJS, SilverZ

> This is a free fangame, not affiliated with CAPCOM.

## Project Scale

| Asset Type | Count |
|---|---|
| GDScript files (`.gd`) | 975 |
| Scene files (`.tscn`) | 461 |
| Resource files (`.tres`) | 397 |
| Sound files (`.wav`/`.ogg`) | 303 |
| Aseprite source files (`.ase`) | ~130 |

## Documentation Index

This documentation is split across multiple files for readability:

| File | Contents |
|---|---|
| [architecture.md](architecture.md) | Class hierarchy, design patterns, core systems (Actor, AbilityUser, BaseAbility, Command pattern, Event bus overview) |
| [player-system.md](player-system.md) | Player character, state machine, all movement states, physics values, armor system, Ride Armor |
| [boss-system.md](boss-system.md) | Boss AI, damage/weakness system, death sequences, every individual boss and their attacks |
| [enemy-system.md](enemy-system.md) | Enemy base classes, AI controllers, spawner/respawner system, damage calculation, all enemy types |
| [weapons.md](weapons.md) | Buster, charge system, weapon changer, all 10 boss weapons with mechanics, XDrive, GigaCrash |
| [levels-and-stages.md](levels-and-stages.md) | All 13 stages, unique stage mechanics, camera system, doors, checkpoints, music player |
| [game-systems.md](game-systems.md) | GameManager, save system, input system, HUD, dialog, stage select, boss intro, achievements, password, options, title/credits, IGT timer, CRT shader, particle cache |
| [event-bus.md](event-bus.md) | Complete catalog of all ~150 signals in the global Event singleton |

## Autoloaded Singletons

These are globally accessible from any script via their name:

| Singleton | Script | Purpose |
|---|---|---|
| `GameManager` | `src/Scripts/GameManager.gd` | Central game state, player reference, checkpoint, lives, collectibles, stage flow, pause system, drop rates |
| `Event` | `Event.gd` | Global event bus with ~150 signals for decoupled communication |
| `GlobalVariables` | `src/System/GlobalVariables.gd` | Reactive key-value store for persistent game flags |
| `Configurations` | `src/System/GlobalVariables.gd` | Same class, separate instance for config settings |
| `Savefile` | `src/System/Savefile.gd` | Binary save/load to `user://savegame.save` |
| `InputManager` | `src/System/InputManager.gd` | Input combo detection, key rebinding, dash command |
| `Achievements` | `src/AchievementSystem/AchievementManager.gd` | Achievement tracking, unlock, popup display |
| `BossRNG` | `BossRNG.gd` | Deterministic seeded RNG for boss attack patterns |
| `IGT` | `IGT.gd` | In-Game Timer tracking per section (13 sections) |
| `GatewayManager` | `src/Levels/Gateway/GatewayManager.gd` | Tracks gateway boss defeats, gates final stage access |
| `CRT` | `src/Screens/CRTManager.gd` | CRT shader overlay (off / light / strong) |
| `ParticleCache` | `src/System/ParticleCache.gd` | Pre-compiles particle shaders on boot to prevent frame drops |
| `ShaderCacheManager` | `addons/gd-shader-cache/src/ShaderCacheManager.gd` | Shader cache addon |
| `Log` | (logging script) | Debug logging |

## Physics Layers (2D)

| Layer | Name | Usage |
|---|---|---|
| 1 | Scenery | Terrain, walls, floors |
| 2 | Players | Player collision body |
| 3 | Player Projectiles | X's shots |
| 4 | Enemies | Enemy collision bodies |
| 5 | Enemy Projectiles | Boss/enemy shots |
| 6 | Items | Pickups, collectibles |
| 9 | Unclimbable Walls | Walls you cannot wall-slide on |
| 10–11 | Climbable variants | Wall-slide-eligible surfaces |
| 12 | Camera Boundaries | Camera limit areas |
| 13 | CollisionBoxes | Hitboxes/hurtboxes |
| 14 | TruePlayerCollider | Precise player collision |
| 15 | Enemy FriendlyFire | Enemies that can hurt each other |
| 16 | Camera | Camera-specific collision |
| 17 | Movable Objects | Pushable objects |
| 18 | Giant Claw | King Crab's claw |
| 19 | Mechaniloid Punch | Giant Mechaniloid attacks |
| 20 | Trilobyte Armor | Earthrock Trilobyte's armor pieces |
| 21 | Generator Lamp | Power generator hitbox |
| 22 | IceWall | Freezable surfaces |
| 23 | Background Platform | Non-solid visual platforms |
| 24 | Solid Ride-Only | Platforms only Ride Armor can stand on |
| 25 | Solid Player-Only | Platforms only the player can stand on |

## Input Actions

| Action | Purpose |
|---|---|
| `move_left` / `move_right` / `move_up` / `move_down` | Directional movement |
| `jump` | Jump, wall jump, air jump |
| `fire` | Shoot current weapon |
| `alt_fire` | Alternative fire |
| `dash` | Ground dash, air dash |
| `weapon_select_left` / `weapon_select_right` | Cycle weapons |
| `reset_weapon` | Quick-reset to buster |
| `select_special` | Select special weapon |
| `pause` | Pause menu / dialog advance |
| `fullscreen` | Toggle fullscreen |
| `debug` / `debug2` / `debug3` | Debug functions |
| `analog_left/right/up/down` | Analog stick variants |

## Game Flow

```
DisclaimerScreen -> IntroCapcom (logo) -> MainMenu
  -> New Game -> Noah's Park Intro Cutscene -> Stage
  -> Continue -> Password Load -> Stage Select
  -> Stage Select -> Boss Intro -> Stage -> Boss Fight -> Weapon Get -> Stage Select
  -> All 8 Mavericks Beaten -> Jakob Elevator (Vile) -> Gateway (8 rematches + Copy Sigma)
  -> Sigma Palace (Satan Sigma -> Lumine Phase 1 -> Lumine Seraph Phase 2)
  -> Final Cutscene -> Credits -> IGT Screen -> Title
```

## Addons Used

| Addon | Purpose |
|---|---|
| **AsepriteWizard** | Imports Aseprite `.ase` files directly into Godot as SpriteFrames/AnimationPlayer |
| **gd-shader-cache** | Pre-compiles shaders to prevent first-use stuttering |
| **godot_tiled_importer** / **vnen.tiled_importer** | Imports Tiled map editor files as Godot TileMaps |
| **PaletteSwap** | Shader-based palette swapping for weapon colors |
| **RigidBodyParticles2D** | Physics-based particle system using RigidBody2D nodes |
