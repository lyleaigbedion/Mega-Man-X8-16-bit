# Mega Man X8 16-bit — Godot 4 Migration Guide

> **Source project**: Godot 3.x (config_version=4)
> **Target**: Godot 4.x (latest stable)
> **Official reference**: [Upgrading from Godot 3 to Godot 4](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)

---

## Project Migration Statistics

| Category | Count | Effort |
|---|---|---|
| GDScript files (.gd) | 975 | High |
| Scene files (.tscn) | 461 | Medium (mostly automatic) |
| Resource files (.tres) | 397 | Medium |
| Shader files | 5 | Low |
| Autoload singletons | 11 | Medium |
| Plugins/Addons | 5 active | High (may need replacements) |
| `onready` vars | ~1,975 | Automatic (`@onready`) |
| `export` vars | ~977 | Automatic (`@export`) |
| `emit_signal()` calls | ~780 | Manual |
| `connect()` calls | ~303 | Manual |
| `yield()` statements | ~35 | Manual (`await`) |
| `KinematicBody2D` usages | ~43 | Manual (`CharacterBody2D`) |
| `move_and_slide_with_snap()` | ~7 | Manual |

---

## Document Index

| # | File | Topic |
|---|---|---|
| 01 | [01_PRE_MIGRATION.md](01_PRE_MIGRATION.md) | Pre-migration checklist, backups, and preparation |
| 02 | [02_CONVERSION_TOOL.md](02_CONVERSION_TOOL.md) | Using the Godot 3-to-4 automatic conversion tool |
| 03 | [03_GDSCRIPT_SYNTAX.md](03_GDSCRIPT_SYNTAX.md) | GDScript 2.0 syntax changes (annotations, await, types) |
| 04 | [04_SIGNALS.md](04_SIGNALS.md) | Signal declaration, connection, and emission changes |
| 05 | [05_PHYSICS_AND_MOVEMENT.md](05_PHYSICS_AND_MOVEMENT.md) | KinematicBody2D to CharacterBody2D, move_and_slide changes |
| 06 | [06_NODE_RENAMES.md](06_NODE_RENAMES.md) | All renamed nodes, classes, and resources |
| 07 | [07_API_CHANGES.md](07_API_CHANGES.md) | Method, property, and enum renames |
| 08 | [08_AUTOLOADS_AND_SINGLETONS.md](08_AUTOLOADS_AND_SINGLETONS.md) | Migrating the 11 project autoloads |
| 09 | [09_PLUGINS_AND_ADDONS.md](09_PLUGINS_AND_ADDONS.md) | Plugin compatibility and replacements |
| 10 | [10_SHADERS.md](10_SHADERS.md) | Shader migration (.shader to .gdshader, syntax) |
| 11 | [11_RESOURCES_AND_SCENES.md](11_RESOURCES_AND_SCENES.md) | Scene/resource format changes, TileMap layers |
| 12 | [12_PROJECT_SETTINGS.md](12_PROJECT_SETTINGS.md) | project.godot, input maps, physics layers, export presets |
| 13 | [13_POST_MIGRATION.md](13_POST_MIGRATION.md) | Testing, debugging, and version-to-version breaking changes (4.1-4.5) |
| 14 | [14_FILE_BY_FILE_CHECKLIST.md](14_FILE_BY_FILE_CHECKLIST.md) | Per-file migration checklist for critical scripts |
