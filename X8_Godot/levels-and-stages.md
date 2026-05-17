# Levels & Stages

## Stage Progression

The game follows X8's stage structure with 13 timed sections:

### 8 Maverick Stages (any order)

| Stage | Boss | Directory | Unique Mechanic |
|---|---|---|---|
| **Noah's Park** | Giant Mechaniloid (mini-boss) + Vile | `Levels/NoahsPark/` | Intro cutscene with Sigma reploids, Lumine, Vile. Fully skippable (hold 2s). |
| **Booster Forest** | Bamboo Pandamonium | `Levels/BoosterForest/` | Ride Armor section, bamboo barriers |
| **Troia Base** | Optic Sunflower | `Levels/TroiaBase/` | **Combo scoring system** with rankings E–S |
| **Pitch Black** | Dark Mantis | `Levels/PitchBlack/` | **Darkness system** — areas go dark, certain weapons/objects illuminate |
| **Central White** | Avalanche Yeti | `Levels/CentralWhite/` | **Sinking ice platforms** (TileMap-based, sink when activated, can spawn bikes) |
| **Dynasty** | Gigabolt Manowar | `Levels/Dynasty/` | Jellyfish enemies |
| **Primrose** | Gravity Antonion | `Levels/Primrose/` | **Room rotation** — entire sections rotate with tween (1.5s), counter-rotates objects to keep them upright, pauses game during rotation |
| **Metal Valley** | Earthrock Trilobyte | `Levels/MetalValley/` | Armor break mechanic on boss |
| **Inferno** | Burn Rooster | `Levels/Inferno/` | **Freezable lava** — Drift Diamond charged shot freezes lava, regular shot creates small ice |

### 3 Endgame Stages (sequential, unlock after all 8 mavericks beaten)

| Stage | Boss | Directory | Unlock Condition |
|---|---|---|---|
| **Jakob Elevator** | Vile (rematch) | `Levels/JakobElevator/` | All 8 mavericks defeated |
| **Gateway** | 8 rematches + Copy Sigma | `Levels/Gateway/` | Vile defeated at Jakob |
| **Sigma Palace** | Satan Sigma → Lumine Phase 1 → Seraph Lumine | `Levels/SigmaPalace/` | All gateway bosses + Copy Sigma defeated |

### Stage Flow
```
Stage Select → (StageInfo.should_play_stage_intro() ? Boss Intro : skip) → Stage Scene
  → Boss Door → Boss Intro Cutscene → Boss Fight → Boss Death → Weapon Get Screen
  → Stage Select (loop until all 8 beaten)
  → Jakob Elevator → Gateway → Sigma Palace → Final Cutscene → Credits → IGT Screen
```

---

## Camera System

### StateCamera (`src/System/StateCamera.gd`)

The primary gameplay camera.

**Resolution:** 398×224 pixels (classic 16-bit aspect ratio)

**Dual-axis mode system:** X and Y axes have independent modes:
| Mode | Behavior |
|---|---|
| `FollowPlayer` | Boundary-clamped follow |
| `Translate` | 0.5s lerp to player position |
| `ZoneTranslate` | 0.85s lerp (slower, for zone transitions) |
| `DoorTranslate` | Special mode during door transitions |
| `InstantTransmission` | Teleport to boundary position in 1 frame |

**Area-based limits:** Maintains array of `CameraLimits` (Area2D with collision shapes). When areas overlap, limits are combined (union). Areas can be enabled/disabled dynamically — doors manage this.

**Screen shake:** Trauma-based system:
```
trauma decays at rate 1.0
shake_amount = trauma ^ 3
max_offset = 4px each axis
```
Triggered via `Event.screenshake(amount)`.

**Camera offset:** Handled by separate Offset node, animated with tweens.

### CameraLimits (`src/System/CameraLimits.gd`)

Area2D defining camera boundaries:
- Reports left/right/top/bottom from collision shape extents
- Can trigger camera translate on enable
- Enable/disable controls whether limits are active

---

## Door System (`src/Objects/Door/Door.gd`)

Stage section transitions with full camera management.

**State machine:**
```
"able to open" → "opening" → "open" → (player walks through) → "closing" → "closed"
```

**Camera integration:**
1. Manages two sets of CameraLimits (last room and next room)
2. Disables old limits, enables new limits
3. Optionally locks camera during transition

**Boss door variant:**
- Emits special signals: `boss_door_open`, `boss_door_closed`, `boss_door_exploded`
- Can lock camera

**Bike explosion:** If a bike hits the door at speed > 325, the door explodes instead of opening (destroys the bike). Explosion state with repeating sound effects and visual blinking.

---

## Checkpoint System (`src/Levels/Checkpoint.gd`)

Creates `CheckpointSettings` from:
- Node name (as numeric ID)
- Global position
- Linked door NodePath

On player body enter:
1. Reports to `GameManager.reached_checkpoint()`
2. Updates door limits
3. Only saves if new checkpoint ID > current checkpoint ID (prevents backwards checkpoints)

`CheckpointSettings` stores: respawn position, character direction, last door path.

---

## Music Player (`src/Levels/music_player.gd`)

Per-stage music controller handling intro+loop pairs.

**Song types:**
| Type | Trigger |
|---|---|
| Stage song | `Event.play_stage_song` |
| Boss song | `Event.play_boss_music` |
| Angry boss song | `Event.play_angry_boss_music` (desperation) |
| Miniboss song | `Event.play_miniboss_music` |
| Capsule song | Capsule area entered |
| Stage clear song | `Event.play_stage_clear_music` |

**Fade system:**
- `fade_out` — Fast fade (immediate transitions)
- `slow_fade_out` — Slow fade (death sequence)
- Volume lerped per frame

**Event responses:** Cutscene start, boss door, capsule, player death, stage clear.

---

## Stage-Specific Systems

### Troia Base — Combo System (`src/Levels/TroiaBase/ComboSection.gd`)

Full combo scoring system:

**Rankings:** E, D, C, B, A, S

**Tracking:**
- Hit count
- Kill count
- Timer
- Combo decay (combos drop if no hits within window)

**Weapon combo values:** Different weapons give different combo multipliers.

**S Rank requirement:** All enemies killed under time limit.

**Achievement:** `SUNFLOWERGOTSSSRANK` for achieving S rank.

### Primrose — Room Rotation (`src/Levels/Primrose/Rotation.gd`)

- Rotates entire room sections via tween animation (1.5s duration)
- Counter-rotates specified objects (enemies, platforms) to keep them upright
- **Pauses game during rotation** to prevent physics issues
- Triggered by `Event.rotate_stage_in_degrees(degrees, room)`
- Achievement: `ANTONIONNOROTATION` for beating Antonion without triggering rotations

### Inferno — Freezable Lava (`src/Levels/Inferno/FreezableLava.gd`)

- Lava responds to Drift Diamond weapon:
  - **Charged shot:** Fully freezes the lava
  - **Regular shot:** Creates small ice patch

### Pitch Black — Darkness (`src/Levels/PitchBlack/Darkness.gd`)

- Emits darkness/light signals when player enters/exits dark zones
- Certain weapons (Fire Dash) illuminate dark areas
- Achievement: `MANTISUNDETECTED` for traversing undetected

### Central White — Sinking Ice (`src/Levels/CentralWhite/SinkingIce.gd`)

- TileMap-based ice platforms
- Sink when activated (player steps on them)
- Can spawn bike instances

### Noah's Park — Intro Cutscene (`src/Levels/NoahsPark/IntroCutscene.gd`)

- Multi-stage cutscene with Sigma reploids, Lumine, and Vile
- Fully skippable with hold-to-skip (2 seconds hold)
- Remembers if seen via `GameManager.was_dialogue_seen()`

### Sigma Palace — Final Cutscene (`src/Levels/SigmaPalace/FinalCutscene.gd`)

- Post-final-boss cutscene with charged shot animation and Lumine destruction
- Dialog sequence
- Transitions to credits

### Gateway Manager (`src/Levels/Gateway/GatewayManager.gd`)

- Tracks which of the 8 gateway bosses have been defeated
- Stored in `GlobalVariables`
- Requires all 8 defeated to progress to Copy Sigma
- `reset_bosses()` clears all defeat flags

---

## Stage Segment Manager (`src/Levels/StageSegmentManager.gd`)

LOD-style loading system:
- Adds VisibilityNotifier to child segments
- Segments hidden until on-screen
- Reduces processing for off-screen stage sections

---

## Conveyor Belt (`src/Scripts/ConveyorBelt.gd`)

Area2D that applies speed to entities:
- Affects groups: Player, Enemies, Item, Props, Movable
- Calls `add_conveyor_belt_speed()` / `reduce_conveyor_belt_speed()` on affected bodies
