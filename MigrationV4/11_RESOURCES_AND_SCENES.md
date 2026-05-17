# 11 — Scene and Resource Format Changes

> **Ref**: [Upgrading to Godot 4 — ArrayMesh, TileMap, font changes](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)
> **Ref**: [Upgrading to 4.3 — TileMap layers](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.3.html)

---

## 11.1 Scene Format (.tscn)

The converter updates `.tscn` files automatically:
- Node type names updated (e.g., `[node type="KinematicBody2D"]` → `[node type="CharacterBody2D"]`)
- Property names updated
- Signal connection syntax updated
- Resource references preserved

**This project has 461 scene files.** Post-conversion, open each critical scene to verify it loads without errors.

### Priority scenes to verify first

1. `src/Title/DisclaimerScreen.tscn` (main scene)
2. Player character scenes
3. Boss scenes (20+)
4. Level scenes (12+)
5. HUD and UI scenes

---

## 11.2 Resource Format (.tres)

The project has **397 resource files**. Most convert automatically, with these exceptions:

### Font resources — MUST be recreated

| Resource | Godot 3 type | Godot 4 type |
|---|---|---|
| `bossFont.tres` | BitmapFont/DynamicFont | FontFile + FontVariation |
| `menuFont.tres` | BitmapFont/DynamicFont | FontFile + FontVariation |
| `textFont.tres` | BitmapFont/DynamicFont | FontFile + FontVariation |
| `x8_bitmapfont.tres` | BitmapFont | FontFile |

> *"BitmapFont and DynamicFont were replaced by FontFile."*

For bitmap fonts used in pixel art games:
1. Open the font `.png` spritesheet in the Godot 4 editor
2. Create a new `FontFile` resource
3. Configure character mapping
4. Apply to Label/RichTextLabel nodes

### Material resources (120+)

The 120+ materials in `src/Effects/Materials/` should convert automatically since they reference `.gdshader` files. Verify:
- Particle materials render correctly
- Shader parameter values are preserved
- Color values remain accurate

### Tileset resources (20+)

Tileset `.tres` files will convert but may need adjustments:
- Physics shapes in tiles
- Navigation polygons in tiles
- Occluder shapes

---

## 11.3 TileMap Changes

### Godot 4.0-4.2: TileMap node with built-in layers

The initial Godot 4 TileMap works similarly to Godot 3 but with renamed properties:

```gdscript
# Godot 3
tilemap.cell_quadrant_size

# Godot 4.0-4.2
tilemap.rendering_quadrant_size
```

### Godot 4.3+: TileMapLayer nodes

> *"TileMap layers were moved to individual nodes."*
> — [Upgrading to 4.3](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.3.html)

If targeting Godot 4.3+, each TileMap layer becomes a separate `TileMapLayer` node. The editor provides a conversion tool for this.

**Impact**: Level scenes using TileMap with multiple layers will need restructuring.

---

## 11.4 Particle Resources

The 120+ particle materials in `src/Effects/Materials/` reference:
- `ParticlesMaterial` → `ParticleProcessMaterial` (Godot 4)
- `CPUParticles2D` remains `CPUParticles2D`
- `Particles2D` → `GPUParticles2D`

The converter handles the renames. Verify visual appearance of:
- Dash smoke effects
- Wall jump particles
- Death particles
- Boss-specific effects
- Hit effects

---

## 11.5 Audio Bus Resource

`MasterBus.tres` — audio bus layouts are compatible between Godot 3 and 4 in most cases. Verify:
- Bus names are preserved
- Effect chain is intact
- Volume levels are correct

---

## 11.6 Achievement Resources (40+)

The achievement system uses custom `Resource` subclasses. These should convert cleanly since `Resource` base class is unchanged. Verify:
- `Achievement` resource class loads
- `AchievementOrder.tres` master list loads
- Properties are preserved

---

## 11.7 Stage Info Resources (12)

Custom resources for stage metadata. Same as achievements — verify they load after conversion.

---

## 11.8 Import System Changes

Godot 3 uses an `.import/` folder for imported resources. Godot 4 uses `.godot/imported/`.

**Action**: 
1. The converter handles this migration
2. Delete the old `.import/` folder after successful conversion
3. Update `.gitignore` to ignore `.godot/` instead of `.import/`

All texture imports should preserve these project settings:
- No filter (pixel art)
- No mipmaps
- 2D mode (not 3D)
