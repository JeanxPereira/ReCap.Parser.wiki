# SpaceshipTuning
**Size:** `0x29C`
**Count:** `0x4D`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `Asset` | **level** |
| `0x04` | `Float` | **conga_line_move_speed** |
| `0x08` | `Vector3` | **dias_offset** |
| `0x14` | `Float` | **ui_delay_after_animation** |
| `0x18` | `Float` | **ui_delay_mouseover** |
| `0x1C` | `Vector3` | **dias_light_default_color** |
| `0x28` | `Vector3` | **dias_light_swap_color** |
| `0x34` | `Vector3` | **dias_light_locked_color** |
| `0x40` | `Vector3` | **dias_light_collectable_color** |
| `0x4C` | `Vector3` | **dias_light_in_deck_color** |
| `0x58` | `Array` [`(cSpaceshipCameraTuning)`](cSpaceshipCameraTuning) | **camera_start_collection** |
| `0x60` | `Array` [`(cSpaceshipCameraTuning)`](cSpaceshipCameraTuning) | **camera_start_map** |
| `0x68` | `Array` [`(cSpaceshipCameraTuning)`](cSpaceshipCameraTuning) | **camera_start_planet** |
| `0x70` | `Array` [`(cSpaceshipCameraTuning)`](cSpaceshipCameraTuning) | **camera_collection_map** |
| `0x78` | `Array` [`(cSpaceshipCameraTuning)`](cSpaceshipCameraTuning) | **camera_collection_editor** |
| `0x80` | `Array` [`(cSpaceshipCameraTuning)`](cSpaceshipCameraTuning) | **camera_map_collection** |
| `0x88` | `Array` [`(cSpaceshipCameraTuning)`](cSpaceshipCameraTuning) | **camera_map_editor** |
| `0x90` | `Array` [`(cSpaceshipCameraTuning)`](cSpaceshipCameraTuning) | **camera_editor_collection** |
| `0x98` | `Array` [`(cSpaceshipCameraTuning)`](cSpaceshipCameraTuning) | **camera_editor_map** |
| `0xA0` | `Array` [`(cSpaceshipCameraTuning)`](cSpaceshipCameraTuning) | **camera_map_planet** |
| `0xA8` | `Array` [`(cSpaceshipCameraTuning)`](cSpaceshipCameraTuning) | **camera_planet_game** |
| `0xB0` | `Array` [`(cSpaceshipCameraTuning)`](cSpaceshipCameraTuning) | **camera_planet_collection** |
| `0xB8` | `Array` [`(cSpaceshipCameraTuning)`](cSpaceshipCameraTuning) | **camera_planet_editor** |
| `0xC0` | `Vector3` | **small_placard_offset_base** |
| `0xCC` | `Vector3` | **small_placard_rotation_base** |
| `0xD8` | `Float` | **small_placard_scale_base** |
| `0xDC` | `Array` `(Vector3)` | **small_placard_offset** |
| `0xE4` | `Array` `(Vector3)` | **small_placard_rotation** |
| `0xEC` | `Array` `(Float)` | **small_placard_scale** |
| `0xF4` | `Vector3` | **small_deck_placard_offset_base** |
| `0x100` | `Vector3` | **small_deck_placard_rotation_base** |
| `0x10C` | `Float` | **small_deck_placard_scale_base** |
| `0x0C` | `Array` `(Vector3)` | **small_deck_placard_offset** |
| `0x118` | `Array` `(Vector3)` | **small_deck_placard_rotation** |
| `0x120` | `Array` `(Float)` | **small_deck_placard_scale** |
| `0x128` | `Vector3` | **large_placard_offset_base** |
| `0x134` | `Vector3` | **large_placard_rotation_base** |
| `0x140` | `Float` | **large_placard_scale_base** |
| `0x144` | `Array` `(Vector3)` | **large_placard_offset** |
| `0x14C` | `Array` `(Vector3)` | **large_placard_rotation** |
| `0x154` | `Array` `(Float)` | **large_placard_scale** |
| `0x15C` | `Vector3` | **large_deck_placard_offset_base** |
| `0x168` | `Vector3` | **large_deck_placard_rotation_base** |
| `0x174` | `Float` | **large_deck_placard_scale_base** |
| `0x178` | `Array` `(Vector3)` | **large_deck_placard_offset** |
| `0x180` | `Array` `(Vector3)` | **large_deck_placard_rotation** |
| `0x188` | `Array` `(Float)` | **large_deck_placard_scale** |
| `0x190` | `Vector3` | **context_menu_offset_base** |
| `0x19C` | `Vector3` | **context_menu_rotation_base** |
| `0x1A8` | `Float` | **context_menu_scale_base** |
| `0x1AC` | `Float` | **context_menu_offset** |
| `0x1B4` | `Array` `(Vector3)` | **context_menu_rotation** |
| `0x1BC` | `Array` `(Float)` | **context_menu_scale** |
| `0x1C4` | `Vector3` | **deck_context_menu_offset_base** |
| `0x1D0` | `Vector3` | **deck_context_menu_rotation_base** |
| `0x1DC` | `Float` | **deck_context_menu_scale_base** |
| `0x1E0` | `Array` `(Vector3)` | **deck_context_menu_offset** |
| `0x1E8` | `Array` `(Vector3)` | **deck_context_menu_rotation** |
| `0x1F0` | `Array` `(Float)` | **deck_context_menu_scale** |
| `0x1F8` | `Vector3` | **empty_squad_slot_offset_base** |
| `0x204` | `Vector3` | **empty_squad_slot_rotation_base** |
| `0x210` | `Float` | **empty_squad_slot_scale_base** |
| `0x214` | `Array` `(Vector3)` | **empty_squad_slot_offset** |
| `0x21C` | `Array` `(Vector3)` | **empty_squad_slot_rotation** |
| `0x224` | `Array` `(Float)` | **empty_squad_slot_scale** |
| `0x22C` | `Vector3` | **controls_offset** |
| `0x238` | `Vector3` | **controls_rotation** |
| `0x244` | `Float` | **controls_scale** |
| `0x248` | `Vector3` | **squad_controls_offset** |
| `0x254` | `Vector3` | **squad_controls_rotation** |
| `0x260` | `Float` | **squad_controls_scale** |
| `0x264` | `Vector3` | **map_room_ui_offset** |
| `0x270` | `Vector3` | **map_room_ui_rotation** |
| `0x27C` | `Float` | **map_room_ui_scale** |
| `0x280` | `Vector3` | **planet_screen_ui_offset** |
| `0x28C` | `Vector3` | **planet_screen_ui_rotation** |
| `0x298` | `Float` | **planet_screen_ui_scale** |

