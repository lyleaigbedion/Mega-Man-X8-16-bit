# Event Bus — Complete Signal Catalog

All signals live in `Event.gd`, the autoloaded global singleton. Any script can emit or listen.

**Usage:**
```gdscript
# Listen
Event.listen("player_death", self, "on_player_death")

# Emit
Event.emit_signal("screenshake", 4.0)
```

---

## Player State Signals

| Signal | Parameters | Emitted When |
|---|---|---|
| `player_set` | — | Player reference assigned in GameManager |
| `idle` | — | Player enters Idle state |
| `walk` | — | Player starts walking |
| `jump` | — | Player jumps |
| `dash` | — | Player dashes (ground or air) |
| `airdash` | — | Player air-dashes specifically |
| `land` | — | Player touches floor |
| `wallslide` | — | Player starts wall sliding |
| `walljump` | — | Player wall jumps |
| `charge` | — | Player starts charging |
| `headbump` | — | Player hits ceiling |
| `player_faced_right` | — | Player turns right |
| `player_faced_left` | — | Player turns left |

## Combat Signals

| Signal | Parameters | Emitted When |
|---|---|---|
| `shot` | `weapon` | Any weapon fires |
| `shot_lemon` | `emitter, shot` | Lemon (basic shot) fired |
| `changed_weapon` | `new_weapon` | Weapon switched |
| `damage` | — | Player takes damage |
| `player_death` | — | Player dies |
| `charged_shot_release` | `charged_time` | Charged shot released |
| `shot_layer_enabled` | — | Arm cannon sprite layer activated |
| `shot_layer_disabled` | — | Arm cannon sprite layer deactivated |
| `hit_enemy` | — | Player projectile hits an enemy |
| `charge_hit_enemy` | — | Charged shot hits an enemy |
| `enemy_kill` | `killed_enemy` | An enemy is killed |
| `healable_amount` | `amount` | Life steal potential displayed |
| `disabled_lifesteal` | — | Life steal deactivated |

## Weapon Selection Signals

| Signal | Parameters | Emitted When |
|---|---|---|
| `weapon_select_left` | — | L shoulder pressed |
| `weapon_select_right` | — | R shoulder pressed |
| `weapon_select_buster` | — | L+R pressed or reset_weapon pressed |
| `select_weapon` | `weapon_resource` | Specific weapon selected |

## Cutscene / UI Signals

| Signal | Parameters | Emitted When |
|---|---|---|
| `cutscene_start` | — | Any cutscene begins |
| `end_cutscene_start` | — | Ending cutscene begins |
| `cutscene_over` | — | Cutscene finishes |
| `pause` | — | Game paused |
| `unpause` | — | Game unpaused |
| `pause_menu_opened` | — | Pause menu shown |
| `pause_menu_closed` | — | Pause menu hidden |
| `update_options` | — | Options changed |
| `fadeout_startmenu` | — | Start menu fading out |
| `input_dash` | — | Dash input detected (for buffering) |

## Camera Signals

| Signal | Parameters | Emitted When |
|---|---|---|
| `new_camera_focus` | `new_focus` | Camera target changed |
| `camera_follow_target` | — | Camera returns to follow mode |
| `camera_move_y` | — | Camera vertical movement |
| `camera_move` | — | Camera generic movement |
| `camera_movement_concluded` | — | Camera transition complete |
| `camera_ahead` | — | Camera looks ahead of player |
| `camera_center` | — | Camera centers on player |
| `new_camera_limits` | — | Camera boundaries changed |
| `new_camera_bounds_set` | `current_bounds` | New bounds applied |
| `camera_offset` | `offset` | Camera offset applied |

## Boss Signals

| Signal | Parameters | Emitted When |
|---|---|---|
| `boss_start` | `boss` | Boss fight begins |
| `boss_health_appear` | `boss` | Boss health bar shows |
| `boss_health_hide` | — | Boss health bar hides |
| `boss_door_open` | — | Boss door opens |
| `boss_door_closed` | — | Boss door closes |
| `boss_door_exploded` | — | Boss door exploded (bike) |
| `boss_cutscene_start` | — | Boss intro cutscene starts |
| `play_boss_music` | — | Switch to boss music |
| `play_angry_boss_music` | — | Switch to desperation music |
| `boss_death_screen_flash` | — | Flash on boss death |
| `set_boss_bar` | `new_bar` | Set boss health bar reference |

## Stage Signals

| Signal | Parameters | Emitted When |
|---|---|---|
| `stage_start` | — | Stage begins |
| `stage_clear` | — | Stage completed |
| `stage_rotate` | — | Primrose rotation starts |
| `rotate_stage_in_degrees` | `degrees, room` | Specific rotation triggered |
| `stage_rotate_end` | — | Rotation complete |
| `stage_teleport` | — | Teleport sequence starts |
| `stage_teleport_end` | — | Teleport complete |
| `door_transition_start` | — | Door transition begins |
| `door_transition_end` | — | Door transition ends |
| `disable_exit` | — | Stage exit disabled |

## Music Signals

| Signal | Parameters | Emitted When |
|---|---|---|
| `play_stage_song` | — | Play stage background music |
| `play_boss_music` | — | Play boss battle music |
| `play_angry_boss_music` | — | Play desperation boss music |
| `play_stage_clear_music` | — | Play stage clear jingle |
| `play_miniboss_music` | — | Play mini-boss music |
| `normal_music_volume` | — | Restore normal volume |
| `half_music_volume` | — | Reduce volume by half |

## Collectible Signals

| Signal | Parameters | Emitted When |
|---|---|---|
| `collected` | `collectable` | Any item collected |
| `add_to_subtank` | `amount, played_song` | Energy added to sub tank |
| `add_to_ammo_reserve` | `amount` | Ammo reserve increased |
| `use_any_subtank` | — | Use best available sub tank |
| `use_subtank` | `id` | Use specific sub tank |
| `added_subtank` | — | New sub tank collected |
| `subtank_health_restore` | — | Sub tank used to heal |

## Vile Signals

| Signal | Parameters | Emitted When |
|---|---|---|
| `vile_door_open` | — | Vile's door opens |
| `vile_door_closed` | — | Vile's door closes |
| `vile_door_exploded` | — | Vile's door exploded |
| `vile_cutscene_start` | — | Vile cutscene starts |
| `vile_defeated` | — | Vile defeated |
| `vile_eject` | `devilbear` | Vile ejects from Devil Bear |
| `set_vile_respawn` | `value` | Set Vile respawn flag |
| `vile_intro` | — | Vile intro sequence |

## Special Ability Signals

| Signal | Parameters | Emitted When |
|---|---|---|
| `screenshake` | `amount` | Camera shake triggered |
| `fade_out` | — | Screen fade to black |
| `full_hermes` | — | Full Hermes armor equipped |
| `full_icarus` | — | Full Icarus armor equipped |
| `mixed_set` | — | Mixed armor equipped |
| `ridearmor_activate` | — | Ride Armor mounted |
| `ridearmor_deactivate` | — | Ride Armor dismounted |
| `xdrive` | — | XDrive activated |
| `gigacrash` | — | GigaCrash activated |
| `special_activated` | `special_ability` | Any special ability starts |
| `special_deactivated` | `special_ability` | Any special ability ends |

## Gateway / Endgame Signals

| Signal | Parameters | Emitted When |
|---|---|---|
| `gateway_crystal_get` | `boss_name` | Gateway crystal collected |
| `gateway_boss_spawned` | `boss_name` | Gateway boss appears |
| `gateway_boss_defeated` | `boss_name` | Gateway boss beaten |
| `gateway_lock_capsules` | — | Lock gateway capsules |
| `gateway_unlock_capsules` | — | Unlock gateway capsules |
| `gateway_final_section` | — | Final gateway section reached |
| `copy_sigma_desperation` | — | Copy Sigma desperation starts |
| `copy_sigma_flash` | — | Copy Sigma flash attack |
| `copy_sigma_end_desperation` | — | Copy Sigma desperation ends |
| `sigma_walls` | — | Sigma wall attack |
| `sigma_desperation` | `atk_direction` | Sigma desperation attack |
| `trilobyte_desperation` | — | Trilobyte desperation starts |
| `trilobyte_end` | — | Trilobyte sequence ends |
| `lumine_death` | — | Lumine dies |
| `lumine_went_seraph` | — | Lumine transforms to Seraph |
| `lumine_desperation` | — | Seraph Lumine desperation |
| `beat_seraph_lumine` | — | Final boss defeated |
| `final_fade_out` | — | Final game fadeout |

## Teleport Signals (Boss-specific)

| Signal | Emitted When |
|---|---|
| `teleport_rooster` | Burn Rooster teleports |
| `teleport_manowar` | Gigabolt Manowar teleports |
| `teleport_trilobyte` | Earthrock Trilobyte teleports |
| `teleport_panda` | Bamboo Pandamonium teleports |
| `teleport_antonion` | Gravity Antonion teleports |
| `teleport_mantis` | Dark Mantis teleports |
| `teleport_sunflower` | Optic Sunflower teleports |
| `teleport_yeti` | Avalanche Yeti teleports |

## Miscellaneous Signals

| Signal | Parameters | Emitted When |
|---|---|---|
| `noahspark_cutscene_start` | — | Noah's Park cutscene begins |
| `noahspark_cutscene_end` | — | Noah's Park cutscene ends |
| `alarm` | — | Alarm triggered |
| `darkness` | — | Dark area entered |
| `pitch_black_energized` | — | Pitch Black powered up |
| `jellyfish_start` | — | Jellyfish sequence begins |
| `crystal_wall_created` | `wall` | Crystal wall spawned |
| `reached_checkpoint` | `checkpoint` | Player reaches checkpoint |
| `moved_player_to_checkpoint` | `checkpoint` | Player respawned at checkpoint |
| `weapon_get` | `weapon, current_armor` | Weapon acquired |
| `translation_updated` | — | Language changed |
| `got_rank_s` | `section_name` | S rank achieved in section |
| `got_rank_sss` | — | SSS rank achieved |
| `respawned` | `enemy` | Enemy respawned |
| `disable_unneeded_objects` | — | Performance optimization trigger |
| `show_warning` | — | Boss warning starts |
| `show_ready` | — | "READY" text shows |
| `warning_done` | — | Warning sequence complete |
| `ready_done` | — | Ready sequence complete |
| `dialog_started` | — | Dialog begins |
| `dialog_concluded` | — | Dialog ends |
| `character_talking` | `character_name` | Character starts speaking |
| `character_stopped_talking` | `character_name` | Character stops speaking |
| `capsule_open` | — | Light capsule opens |
| `capsule_entered` | — | Player enters capsule |
| `capsule_dialogue_end` | — | Capsule dialog finishes |
| `game_over` | — | Game over screen |
| `intro_x` | — | X's intro sequence |
| `x_appear` | — | X appears on screen |
| `gameplay_start` | — | Gameplay begins |
| `disable_victory_ending` | — | Victory ending disabled |
| `kingcrab_crash` | — | King Crab crash event |
