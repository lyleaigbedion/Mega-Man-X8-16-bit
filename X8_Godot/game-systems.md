# Game Systems

## GameManager (`src/Scripts/GameManager.gd`) — Global Singleton

The central orchestrator for the entire game.

### State Management
- `state: String = "Normal"` — Transitions: `"Normal"`, `"Cutscene"`, `"StageClear"`
- `player: Character` — Set via `set_player()`, deactivated on set, reactivated on intro signal
- `camera: Camera2D` — Active camera reference

### Life System
- Uses `GlobalVariables` key `"player_lives"`
- Enforces minimum of 2 lives on stage start
- On death: reduces lives → restart from checkpoint OR game over

### Collectibles
- `collectibles: Array` — String identifiers for armor parts, hearts, subtanks
- Equip exceptions filter which items are applied on load

### Checkpoint System
- `checkpoint: CheckpointSettings` — Stores respawn position, direction, last door path
- Only updates if new checkpoint ID > current ID

### Drop System (`get_next_spawn_item()`)
- 25% chance to drop anything
- If dropping: weighted distribution of small/big health, small/big ammo, extra life (0.1%)

### Pause System
- `pause_sources: Array` — Additive model
- Multiple systems can pause simultaneously (PauseMenu, Door, Cutscene, PlayerDeath, etc.)
- Tree stays paused until ALL sources are removed
- Functions: `pause(source)`, `unpause(source)`

### Stage Flow
- `start_level()` → Clears checkpoint, sets minimum lives, changes scene
- On death: `on_death()` → Reduces lives, restarts or game-overs
- On victory: Transitions to weapon get, stage select, or ending

### Screen Bounds
- `maximum_distance: Vector2(480, 320)` — Player proximity checks for spawning
- `maximum_bike_distance: Vector2(199, 100)` — Bike proximity checks

### Debug
- `debug_enabled: bool`, `used_cheats: bool`
- Cheating flag prevents achievement unlocks in release builds (editor exempt)

---

## Save System (`src/System/Savefile.gd`)

- **Path:** `user://savegame.save` (binary via `store_var`/`get_var`)
- **Version:** `0.4` — Version mismatch wipes and recreates save

### Saved Data
| Key | Contents |
|---|---|
| `collectibles` | Array of string collectible IDs |
| `variables` | GlobalVariables dictionary (game flags) |
| `configs` | Configurations dictionary (settings) |
| `keys` | Modified keybindings |
| `achievements` | Dictionary of `{achievement_id: unlock_timestamp}` |

### Functions
- `save()` / `load_save()` / `clear_save()`
- `clear_game_data()` — Also resets GatewayManager and IGT
- `clear_keybinds()` / `clear_options()`

---

## GlobalVariables (`src/System/GlobalVariables.gd`)

Reactive key-value store:
- `variables: Dictionary` — Arbitrary key-value pairs
- `signal value_changed(key)` — Emitted on ANY `set()` or `add()`
- `listen(event_name, listener, method)` — Connect to value_changed with filtering
- `load_variables()` — Bulk load from save, emits value_changed for every key

Common keys: `"player_lives"`, `"gateway_bosses_beaten"`, `"copy_sigma_defeated"`, `"seraph_lumine_defeated"`, `"ShowDebug"`

---

## Input System (`src/System/InputManager.gd`)

### Combo Detection
- Tracks observed inputs with timestamps
- `InputPressCombo` resources define input sequences with timing leeway (default 0.25s)
- **Dash command:** When `DashCommand` config enabled, registers double-tap-right for dash (auto-mirrors for facing direction)

### Key Rebinding
- `set_new_action_event()` — Swaps InputMap events
- Handles UI direction actions (`ui_right`, `ui_left`, etc.)
- Persists to save via `modified_keys` dictionary

---

## HUD (`src/Levels/HUD.gd`)

CanvasLayer containing all gameplay UI:

| Element | Details |
|---|---|
| **Player health bar** (`X Bar`) | TextureProgress, value from `player.current_health` |
| **Boss health bar** (`Boss Bar`) | Shows during boss fights, fills with sound, blinks on damage, fades when player overlaps |
| **Weapon bar** (`WeaponBar`) | Current weapon icon + ammo (28-unit bar). Hidden for Buster. |
| **Special bar** (`SpecialBar`) | Hermes/Icarus special meter (43-unit bar), blinks when full |
| **Ride Armor bar** (`RidearmorBar`) | Appears when riding, shifts player bar with tween |
| **Life-up animation** | Bar resizes on Heart Tank pickup, blinks white |
| **Healable overlay** | Shows potential heal from life steal |
| **Fade system** | `black_screen_alpha` lerped for transitions, supports black and white fades |
| **Chronometer** | Elapsed time (debug mode only) |
| **Debug overlay** | FPS, player state, input visualization, boss RNG seed |

---

## Dialog System (`src/DialogSystem/`)

### Resources
- **DialogueProfile:** Character name, portrait SpriteFrames, text palette shader, audio pitch
- **DialogueText:** Array of mixed profiles and localization string keys

### AnimatedText (`AnimatedText.gd`)

State machine: `stopped` → `growing` → `entering_text` → `waiting_input` → `shrinking`

**Typewriter effect:** 0.055s per letter. Sound plays per letter (skips spaces/punctuation). Portrait animates talk/idle.

**Word wrap:** Custom logic splits overflow to `portrait_side` label for portrait-aware layouts.

**Skip:** If `SkipDialog` config enabled, holding pause fast-forwards/skips dialog.

### Dialog Resources

**Stage dialogs:** Antonion, CopySigma, Intro (5 parts), Lumine (3 parts), Manowar, Mantis, Panda, Rooster, Secret2, Secret3, Sigma, Sunflower, Trilobyte, Vile (4 variants), Yeti

**Capsule dialogs:** Default + 8 armor pieces (HermesHead/Body/Buster/Foot, IcarusHead/Body/Buster/Foot)

---

## Stage Select (`src/StageSelect/`)

### StageSelectUI
- 8 maverick stages + 3 endgame stages (Jakob, Gateway, Sigma Palace)
- Endgame stages visible only when `stage_info.can_be_played()` returns true
- Two music tiers: standard and advanced (after beating enough bosses)
- Flash animation on pick (rapid white/normal toggling 19 times)
- 2.5s delay after pick before transition

### StageInfo (`src/BossIntro/StageInfo.gd`) — Resource
- `save_flag` — Key marking stage as beaten
- `beaten_condition: Array` — Prerequisite StageInfo resources
- `can_be_played()` — All prerequisites beaten
- `was_beaten()` — Checks save flag
- `should_play_stage_intro()` — Only on first play

### StageButton / Card
- `StageButton`: Extends `X8TextureButton` with stage_info resource
- `Card`: Animated boss portraits showing defeated/idle/selected animations

---

## Boss Intro (`src/BossIntro/BossIntro.gd`)

Choreographed intro timed to music beats at fixed timestamps:
```
beats = [0.01, 1.66, 3.32, 4.97, 5.59, 10.80]
```
Sequence: ring/triangle/sigma objects slide in → flash + screenshake → boss silhouette fades in → boss name appears → fadeout

Skippable via pause button. Loads boss sprite_frames and animation_beats from StageInfo.

---

## Weapon Get Screen (`src/WeaponGet/`)

Timed sequence: initialize (0.2s) → start (6.5s) → flash (8.2s) → pauses game with `"weapon_get"` source.

`WeaponGet_Playable` emits `intro_x` signal to activate the player for weapon showcase.

---

## Achievement System (`src/AchievementSystem/`)

### AchievementManager — Global Singleton
- Loads achievements from ordered resource list
- `unlock(id)` — Marks unlocked with timestamp, shows popup, queues save
- Cheater detection: `GameManager.is_cheating()` blocks unlock but shows popup with cheater text

### Achievement Resource
- Properties: `icon`, `location`, `disabled`, `unlocked`, `date`
- ID derived from resource filename
- Localized via `tr(id + "_TITLE")` / `tr(id + "_DISC")`

### BossAchievementHandler
Attached to each boss. Tracks during fight:
- `taken_damage` — For no-damage achievements
- `damaged_by_special_weapon` — For buster-only (allowed: Lemon, Medium, Charged Buster, Laser Buster, Triple Buster, Aux Buster, JumpDamage)
- `has_upgrades` — For naked (no-upgrades) achievements
- `last_hit` — For Giga Crash kill achievement
- `using_desperation` — For X-Drive Dodge achievement

### All 66 Achievements

**Per-Boss (8 bosses × 3 each + extras):**
- `[BOSS]NODAMAGE` — Beat boss without taking damage
- `[BOSS]BUSTERONLY` — Beat boss using only buster
- `[BOSS]NAKED` — Beat boss with no armor upgrades

**Stage-Specific:**
- `ANTONIONNOROTATION` — Beat Antonion without room rotations
- `MANTISUNDETECTED` — Complete Pitch Black undetected
- `MANTISLIT` — Light up Pitch Black stage
- `MANOWARDOOREXPLODED` — Explode a door in Dynasty
- `YETIDOOREXPLODED` — Explode a door in Central White
- `ROOSTERFROZEN` — Freeze lava in Inferno
- `SUNFLOWERGOTSSSRANK` — Get S rank in Troia Base combo section
- `PANDARIDEREACHED` — Reach Ride Armor in Booster Forest
- `SURFEDONMISSILE` — Surf on a missile

**Progression:**
- `BEATINTRO` — Complete Noah's Park
- `DEFEATEDANY` — Defeat any maverick
- `DEFEATEDALL` — Defeat all 8 mavericks
- `COLLECTALLHEARTS` — Collect all 8 Heart Tanks
- `COLLECTALLSUBTANKS` — Collect all 4 Sub Tanks
- `COLLECTFULLHERMES` — Collect full Hermes armor
- `COLLECTFULLICARUS` — Collect full Icarus armor

**Endgame:**
- `VILEDEVILBEARDEFEATED` — Defeat Vile's Devil Bear
- `VILEDEFEATEDTWICE` — Defeat Vile twice
- `VILEJAKOBDEFEATED/BUSTERONLY/NAKED/NODAMAGE` — Jakob Vile achievements
- `VILESIGMADEFEATED` — Defeat Vile at Sigma Palace
- `COPYDEFEATED/BUSTERONLY/NAKED/NODAMAGE` — Copy Sigma achievements
- `SIGMANAKED/NODAMAGE` — Satan Sigma achievements
- `LUMINENAKED/NODAMAGE` — Lumine achievements
- `SERAPHDEFEATED/NAKED/NODAMAGE` — Seraph Lumine achievements
- `GATEWAYFIESTA` — Complete Gateway
- `SECRET1DEFEATED/SECRET2DEFEATED/SECRET3DEFEATED` — Secret bosses
- `GIGACRUSHKILL` — Kill a boss with GigaCrash
- `XDRIVEDODGE` — Dodge desperation with XDrive
- `PERFECTKILL` — Perfect boss kill (no damage + buster only + naked)
- `PELEDOSGAMES` — Easter egg achievement

### Popup (`Popup.gd`)
- CanvasLayer sliding in from off-screen, shows 3 seconds
- Queues multiple achievements sequentially
- Truncates long descriptions

---

## Password System (`node2D.gd`)

Complex encoding/decoding using digit-level arithmetic:

- 16-digit password string
- Encoding keys: `even`, `odd`, `zero_all`
- Maps 2-digit segments to game items via `key_locations` and `keys` dictionaries
- Items encoded: 8 armor pieces (A1–A8), 8 life-ups (L1–L8), 4 subtanks (S1–S4), 7 flags (X1–X7: Intro, Vile, Zero, Red, Jacob, Gateway, Placeholder), 8 boss stages (B1–B8)
- Validation: removes encoding, checks segments against valid keys, validates boss count parity

---

## Title / Intro (`src/Title/`)

### DisclaimerScreen
- Fade in/out disclaimer text, skippable with pause, transitions to IntroAlysson

### IntroCapcom
- Step-based: Capcom logo → shine → fade → main menu
- Skippable (jumps to main menu with theme music)

### X8Intro
- Title card with version info

---

## In-Game Timer (IGT)

### IGT.gd — Singleton
- `times: Dictionary` — Maps section names to elapsed seconds
- 13 total sections
- `add(section, delta)` — Called per physics frame
- `clocked_all_stages()` — True if all 13 sections timed

### IGTimer.gd — Per-section node
- Placed in each level
- Feeds time to IGT singleton each frame
- Stops on `Event.beat_seraph_lumine`

### IGTScreen.gd — Results display
- Shows all section times + total after completing the game
- Formats via `Tools.get_readable_time()` / `Tools.get_full_readable_time()`
- "Misc." time displayed as "Menus"
- After display: resets IGT, transitions to title

---

## Options / Pause (`src/Options/`)

### Pause Menu (`Pause.gd`)
- Checks: player exists, has control, no sub-menus active
- Sub-menus: KeyConfig, OptionsMenu, AchievementsScreen (each locks pause buttons)
- 4 sub-tank slots visible only if collected
- Halves music volume on pause, restores on unpause
- `endgame = true` prevents pausing during Lumine desperation

### Main Menu (`MainMenu.gd`)
- Shows version info
- Maps pause input to accept for navigation

---

## CRT Manager (`src/Screens/CRTManager.gd`)

- Loads CRT shader as CanvasLayer overlay
- Responds to `Configurations` "CRT" setting: 0 = off, 1 = light, 2 = strong
- Two shader layers: Light and Strong

---

## Particle Cache (`src/System/ParticleCache.gd`)

On startup:
1. Iterates all files in `res://src/Effects/Materials`
2. Creates a Particles2D for each material (one-shot, 1 particle, 0.25s lifetime)
3. Forces GPU to compile shaders early, preventing frame drops during gameplay

---

## SpriteEffect (`SpriteEffect.gd`)

Custom sprite-based particle system (alternative to Godot's built-in particles):
- Manually animates sprite frames at configurable speed
- `one_shot: bool` — Destroy after one cycle
- `horizontal_flip_chance` / `vertical_flip_chance` — Random flip probability
- `emit(scale_x)` — Duplicates self, adds to scene tree, applies random flips/rotation
- Signals: `emit`, `finished_animation`, `max_time_reached`, `destroyed`

---

## Localization

4 languages via CSV translation files:
- `br` — Brazilian Portuguese
- `en` — English
- `es` — Spanish
- `pr` — Portuguese

Translation files: `x8localization_final.csv`, `x8localization.csv`, `x8tr_1008.csv`, `X8TR.csv`, `test1.csv`

All text uses `tr(key)` for localized lookup. Event `translation_updated` emitted when language changes.
