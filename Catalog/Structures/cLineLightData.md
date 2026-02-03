# cLineLightData
**Size:** `0x54`
**Count:** `0xF`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `Vector3` | **diffuse_color** |
| `0x0C` | `Float` | **diffuse_lamp_power** |
| `0x10` | `Float` | **specular_lamp_power** |
| `0x14` | `Float` | **inner_radius** |
| `0x18` | `Float` | **radius** |
| `0x1C` | `Float` | **length** |
| `0x2C` | `Key` | **gobo** |
| `0x2C` | `Int` | **frames** |
| `0x3C` | `Bool` | **has_spec** |
| `0x31` | `Bool` | **enable** |
| `0x32` | `Bool` | **show_volume** |
| `0x34` | `Bool` | **wind_blown** |
| `0x0C` | `Vector3` | **wind_pivot_pos** |
| `0x44` | `Vector3` | **wind_pivot_rot** |
| `0x50` | `Float` | **wind_flex** |

> ### Reference
> Used by:
> [`cLabsMarker`](cLabsMarker)

