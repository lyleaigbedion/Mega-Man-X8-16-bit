# 13 — Post-Migration: Testing, Debugging, and Version-to-Version Changes

> **Ref**: [Upgrading to Godot 4.1](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.1.html)
> **Ref**: [Upgrading to Godot 4.2](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.2.html)
> **Ref**: [Upgrading to Godot 4.3](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.3.html)
> **Ref**: [Upgrading to Godot 4.4](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.4.html)
> **Ref**: [Upgrading to Godot 4.5](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.5.html)

---

## 13.1 Choosing a Target Godot 4 Version

Each minor version (4.1, 4.2, 4.3, 4.4, 4.5) introduces additional breaking changes on top of the 3→4 migration. Consider:

| Version | Pros | Cons for this project |
|---|---|---|
| 4.0 | Closest to migration docs | Old, missing bugfixes |
| 4.1 | Stable, well-documented | Navigation changes |
| 4.2 | Mesh improvements, stable | AnimationPlayer changes |
| 4.3 | TileMapLayer nodes, many fixes | TileMap restructuring required |
| 4.4 | Export UID references, Jolt physics | `uid://` path changes |
| 4.5 (latest) | Most features, most fixes | All cumulative breaking changes |

**Recommendation**: Target **4.3** or **4.4** — stable enough with critical fixes, TileMapLayer is the future, and most community plugins target these.

---

## 13.2 Breaking Changes per Version (Post-4.0)

### 4.0 → 4.1
> **Ref**: [Upgrading to Godot 4.1](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.1.html)

| Change | Impact on this project |
|---|---|
| `Area2D.priority` changed from `float` to `int` | Low — check Area2D usage |
| `AnimationNode._process()` requires `test_only` parameter | Low — only if custom AnimationTree nodes exist |
| SubViewportContainer requires `mouse_filter` for input | Medium — check any SubViewport usage |

### 4.1 → 4.2
> **Ref**: [Upgrading to Godot 4.2](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.2.html)

| Change | Impact on this project |
|---|---|
| Mesh format upgrade (irreversible) | Low — 2D project |
| `NOTIFICATION_NODE_RECACHE_REQUESTED` removed | Low |
| AnimationPlayer signals moved to AnimationMixer | Medium — check animation connections |
| `TileMap.cell_quadrant_size` → `rendering_quadrant_size` | Medium — if TileMaps use this property |
| `playback_active` → `active` in AnimationTree | Low |

### 4.2 → 4.3
> **Ref**: [Upgrading to Godot 4.3](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.3.html)

| Change | Impact on this project |
|---|---|
| **TileMap layers → TileMapLayer nodes** | **HIGH** — all level scenes |
| `auto_translate` → `auto_translate_mode` | Medium — localization system |
| Default font outline color: white → black | Low — check font rendering |
| NavigationRegion2D constrain avoidance removed | Low — if navigation used |

### 4.3 → 4.4
> **Ref**: [Upgrading to Godot 4.4](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.4.html)

| Change | Impact on this project |
|---|---|
| Export paths stored as `uid://` references | Medium — scene/resource references |
| `OS.read_string_from_stdin` requires `buffer_size` | Low |
| Sensor events disabled by default on Android | Medium — if using accelerometer |

### 4.4 → 4.5
> **Ref**: [Upgrading to Godot 4.5](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.5.html)

| Change | Impact on this project |
|---|---|
| TileMapLayer physics chunking default | Low — adjust `physics_quadrant_size` if needed |
| `Node.get_rpc_config()` → `get_node_rpc_config()` | Low — if multiplayer used |
| `Resource.duplicate(true)` behavior changed | Low — check resource duplication |

---

## 13.3 Post-Conversion Debugging Strategy

After running the converter and committing, work through errors in this order:

### Phase 1: Make it compile (fix all parse errors)

1. Open project in Godot 4
2. Check Output panel for errors
3. Fix remaining `yield` → `await` (converter may miss some)
4. Fix `move_and_slide_with_snap` removals
5. Fix signal name/function name conflicts (e.g., `Actor.gd` has both `signal damage` and `func damage()`)
6. Fix any remaining `export(Type)` → `@export` syntax

### Phase 2: Make it run (fix runtime errors)

1. Run the main scene (`DisclaimerScreen.tscn`)
2. Fix null reference errors from renamed nodes/properties
3. Fix `connect()` / `emit_signal()` calls that weren't converted
4. Fix `super()` calls in inheritance chains

### Phase 3: Make it correct (fix behavioral bugs)

1. Test player movement — `move_and_slide` changes may affect physics feel
2. Test snap-to-floor behavior (jumping, landing)
3. Test all boss fights — signal-heavy code
4. Test save/load system
5. Test pause menu and options
6. Test stage select and transitions
7. Test achievements
8. Test localization

### Phase 4: Make it polished

1. Verify all visual effects (particles, shaders, CRT)
2. Verify audio playback and bus routing
3. Verify input on keyboard and gamepad
4. Test Android export (if applicable)
5. Performance profiling

---

## 13.4 Common Post-Conversion Errors and Fixes

### "Invalid call. Nonexistent function 'X' in base 'Y'"

Usually means a method was renamed. Check [07_API_CHANGES.md](07_API_CHANGES.md).

### "Cannot connect to signal 'X' — already connected"

Signals connected in editor AND code. Remove one connection point.

### "Identifier 'X' not declared in the current scope"

Variable/constant was renamed or removed. Check if it's now a built-in property (like `velocity` on CharacterBody2D).

### "Method 'move_and_slide' requires 0 arguments but received X"

`move_and_slide()` takes no arguments in Godot 4. Set properties instead. See [05_PHYSICS_AND_MOVEMENT.md](05_PHYSICS_AND_MOVEMENT.md).

### "Signal 'X' has same name as method"

Rename either the signal or the method. `Actor.gd` has this issue with `damage`.

### Scene loads but nothing moves

Likely missing `velocity` assignment before `move_and_slide()`. In Godot 4, you must set `self.velocity` before calling `move_and_slide()`.

### Character falls through floor

`floor_snap_length` not set, or `up_direction` not configured. See Actor.gd migration in [05_PHYSICS_AND_MOVEMENT.md](05_PHYSICS_AND_MOVEMENT.md).

---

## 13.5 Regression Testing Checklist

- [ ] Title screen loads and responds to input
- [ ] Stage select works
- [ ] Player spawns in level
- [ ] Player movement feels correct (walk, jump, dash, wall slide, wall jump)
- [ ] Player can shoot (regular and charged)
- [ ] Enemies spawn and have AI behavior
- [ ] Player can take damage and die
- [ ] Checkpoints work
- [ ] Boss doors trigger correctly
- [ ] At least 1 boss fight works end-to-end
- [ ] Boss defeat triggers stage clear
- [ ] Weapon get screen works
- [ ] Save/load persists progress
- [ ] Pause menu opens and all options work
- [ ] CRT shader toggle works
- [ ] Audio plays (music + SFX)
- [ ] Achievements trigger
- [ ] Game can be completed start-to-finish
