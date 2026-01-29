# cSpotLightData
**Size:** `0x60`
**Count:** `0x13`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `Vector3` | **diffuse_color** |
| `0x0C` | `Float` | **diffuse_lamp_power** |
| `0x10` | `Float` | **specular_lamp_power** |
| `0x14` | `Float` | **inner_radius** |
| `0x18` | `Float` | **radius** |
| `0x1C` | `Float` | **falloff** |
| `0x20` | `Float` | **length** |
| `0x24` | `Float` | **shadow_bias** |
| `0x32` | `Key` | **frames** |
| `0x34` | `Key` | **gobo** |
| `0x3C` | `Bool` | **has_spec** |
| `0x3D` | `Bool` | **enable** |
| `0x3E` | `Bool` | **shadow_caster** |
| `0x3F` | `Bool` | **show_frustum** |
| `0x40` | `Vector3` | **show_volume** |
| `0x42` | `Vector3` | **wind_blown** |
| `0x44` | `Vector3` | **wind_pivot_pos** |
| `0x50` | `Vector3` | **wind_pivot_rot** |
| `0x5C` | `Float` | **wind_flex** |

> ### Reference
> Used by:
> [`cLabsMarker`](cLabsMarker)

