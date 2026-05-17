# 09 — Plugin and Addon Migration

> **Ref**: [Upgrading to Godot 4 — Removed/replaced features](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

---

## 9.1 Plugin Inventory

| Plugin | Status | Godot 4 Compatibility |
|---|---|---|
| AsepriteWizard | Active | Godot 4 version available |
| gd-shader-cache | Active | Likely needs rewrite or replacement |
| PaletteSwap | Active | Custom — needs manual migration |
| RigidBodyParticles2D | Active | Custom — needs manual migration |
| vnen.tiled_importer | Active | Godot 4 version available |
| godot_tiled_importer | Inactive (legacy?) | Remove |
| crt-shader | Active (shaders only) | Shader syntax update needed |

---

## 9.2 AsepriteWizard

**Status**: A Godot 4 compatible version exists.

**Action**: 
1. Remove the Godot 3 version from `addons/AsepriteWizard/`
2. Install the Godot 4 version from the AssetLib or GitHub
3. Reconfigure the Aseprite executable path in Editor Settings

The Godot 3 version uses heavy `yield()` patterns (10+ usages) and old `connect()` syntax that would require extensive rewriting. Using the official Godot 4 port is far simpler.

**Repository**: Search "Aseprite Wizard Godot 4" on the Godot Asset Library.

---

## 9.3 gd-shader-cache

**Status**: Custom/niche plugin. May not have a Godot 4 port.

**What it does**: Pre-compiles shaders to avoid runtime stuttering by forcing the GPU to compile them at load time.

**Godot 4 alternatives**:
- Godot 4.0+ has improved shader compilation pipeline
- Godot 4.4+ has shader warming/pre-compilation built into the engine
- The plugin may no longer be necessary

**Action**:
1. Test without it first — Godot 4's rendering backend may solve the original problem
2. If shader stutter persists, implement a simple shader warming script:

```gdscript
# Godot 4 replacement concept
@tool
extends Node

func _ready():
    # Force shader compilation by briefly rendering all materials
    for material in preloaded_materials:
        # Create temporary instance, render one frame, free
        pass
```

3. Remove the `ShaderCacheManager` autoload if no longer needed

---

## 9.4 PaletteSwap

**Status**: Custom addon with 2 scripts and 1 shader.

**Files**:
- `addons/PaletteSwap/Palette.gd`
- `addons/PaletteSwap/PaletteGenerator.gd`
- `addons/PaletteSwap/PaletteSwap.gdshader`

**Migration**:
1. The `.gdshader` file already has the correct extension
2. Migrate the GDScript files manually (export → @export, onready → @onready, etc.)
3. Verify shader uniform syntax (may need `source_color` hint changes)

```gdshader
# Godot 3 shader hint
uniform sampler2D palette : hint_albedo;

# Godot 4 shader hint
uniform sampler2D palette : source_color;
```

---

## 9.5 RigidBodyParticles2D

**Status**: Custom addon providing physics-based particles using actual RigidBody2D nodes.

**Files**:
- `addons/RigidBodyParticles2D/RigidBodyParticles2D.gd`
- `addons/RigidBodyParticles2D/ParticleTracker.gd`
- Scene files for particle templates

**Migration**:
1. Migrate GDScript syntax (`onready`, `export`, `connect()` calls)
2. The `connect()` calls in these files:
   ```gdscript
   # Current
   $ShotTimer.connect("timeout", self, "_on_shot_timer_timeout")
   $Remover.connect("timeout", self, "_on_remover_timeout")
   
   # Godot 4
   $ShotTimer.timeout.connect(_on_shot_timer_timeout)
   $Remover.timeout.connect(_on_remover_timeout)
   ```
3. RigidBody2D API is mostly compatible but check for property renames

---

## 9.6 vnen.tiled_importer (Tiled Map Importer)

**Status**: A Godot 4 compatible version exists.

**Action**:
1. Remove the Godot 3 version
2. Install a Godot 4 Tiled importer (search "Tiled" in Godot 4 AssetLib)
3. Re-import any `.tmx`/`.tsx` files

**Note**: The TileMap system was overhauled in Godot 4.3:
> *"TileMap layers were moved to individual nodes."*
> — [Upgrading to 4.3](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.3.html)

If using Godot 4.3+, TileMap scenes will need restructuring with individual TileMapLayer nodes.

---

## 9.7 crt-shader

**Status**: Shader-only addon (no GDScript plugin logic).

**Files**:
- `addons/crt-shader/crt.gdshader`
- `addons/crt-shader/crt2.gdshader`
- `addons/crt-shader/crt3.gdshader`

**Migration**: See [10_SHADERS.md](10_SHADERS.md) for shader syntax changes. Key items:
- Already uses `.gdshader` extension
- Check for `hint_albedo` → `source_color` changes
- Check for texture filter/repeat mode syntax

---

## 9.8 Plugin Removal Checklist

After deciding which plugins to keep/replace:

1. Remove old plugin folders from `addons/`
2. Remove plugin entries from `project.godot` `[editor_plugins]` section
3. Remove related autoloads if the plugin provided them
4. Install Godot 4 versions of kept plugins
5. Re-enable in Project Settings → Plugins
