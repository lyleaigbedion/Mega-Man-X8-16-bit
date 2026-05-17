# 10 — Shader Migration

> **Ref**: [Upgrading to Godot 4 — Shader updates](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

---

## 10.1 Shader File Inventory

| File | Extension | Action |
|---|---|---|
| `addons/crt-shader/crt.gdshader` | `.gdshader` | Syntax check only |
| `addons/crt-shader/crt2.gdshader` | `.gdshader` | Syntax check only |
| `addons/crt-shader/crt3.gdshader` | `.gdshader` | Syntax check only |
| `addons/PaletteSwap/PaletteSwap.gdshader` | `.gdshader` | Syntax check only |
| `src/Screens/crt_shader.shader` | `.shader` | **Rename to `.gdshader`** |

---

## 10.2 File Extension Change

> *"Rename `.shader` files to `.gdshader`"*

```bash
mv src/Screens/crt_shader.shader src/Screens/crt_shader.gdshader
```

Update any references to this file in `.tscn` or `.tres` files:
```bash
grep -rn "crt_shader.shader" --include="*.tscn" --include="*.tres" --include="*.gd" .
```

---

## 10.3 Texture Hint Changes

> *"`hint_albedo`, `hint_color` replaced by `source_color`"*

```gdshader
// Godot 3
uniform sampler2D texture : hint_albedo;
uniform vec4 color : hint_color;

// Godot 4
uniform sampler2D texture : source_color;
uniform vec4 color : source_color;
```

Check all 5 shader files for these hints.

---

## 10.4 Texture Filter and Repeat

In Godot 4, texture filter/repeat modes are set per-uniform instead of globally:

```gdshader
// Godot 3 — global render mode
render_mode unshaded;

// Godot 4 — per-uniform filter specification
uniform sampler2D screen_texture : hint_screen_texture, filter_nearest, repeat_disable;
uniform sampler2D noise_texture : filter_linear, repeat_enable;
```

For this project's pixel art style, most textures should use `filter_nearest`:

```gdshader
uniform sampler2D sprite_texture : source_color, filter_nearest;
```

---

## 10.5 Screen Texture Access

If the CRT shaders access the screen texture (very likely for post-processing):

```gdshader
// Godot 3
uniform sampler2D SCREEN_TEXTURE : hint_screen_texture;
// or accessed via built-in SCREEN_TEXTURE

// Godot 4
uniform sampler2D screen_texture : hint_screen_texture, filter_nearest;
// Access in fragment():
vec4 screen_color = texture(screen_texture, SCREEN_UV);
```

> **Note**: In Godot 4, `SCREEN_TEXTURE` is no longer a built-in. You must declare it as a uniform with `hint_screen_texture`.

---

## 10.6 Built-in Variable Renames

| Godot 3 | Godot 4 |
|---|---|
| `WORLD_MATRIX` | `MODEL_MATRIX` |
| `INV_CAMERA_MATRIX` | `INV_VIEW_MATRIX` |
| `CAMERA_MATRIX` | `VIEW_MATRIX` |

These are unlikely to appear in 2D canvas shaders but check if any CRT shaders use camera matrices.

---

## 10.7 Shader Material Resources

The project has **120+ material `.tres` files** in `src/Effects/Materials/`. These reference shaders and set uniform values.

The converter should handle most resource format changes, but verify:
- Shader paths are updated (especially the renamed `.shader` → `.gdshader`)
- Uniform values still match (especially if types changed)
- Texture assignments are preserved

---

## 10.8 CRT Shader Specifics

CRT shaders typically use:
- Screen texture sampling (changed — see 10.5)
- UV manipulation (unchanged)
- Color manipulation (unchanged)
- Scanline effects (unchanged)
- Barrel distortion (unchanged)

The core math should be identical — mainly update texture access patterns and uniform hints.
