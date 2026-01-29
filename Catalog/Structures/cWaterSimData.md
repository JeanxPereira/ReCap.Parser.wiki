# cWaterSimData
**Size:** `0xC8`
**Count:** `0xF`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `Vector2` | **water_pos** |
| `0x08` | `Vector2` | **water_pos_vari** |
| `0x10` | `Vector2` | **water_size** |
| `0x18` | `Vector2` | **water_size_vari** |
| `0x20` | `Float` | **water_angle** |
| `0x24` | `Float` | **water_angle_vari** |
| `0x28` | `Float` | **water_intensity** |
| `0x2C` | `Float` | **water_intensity_vari** |
| `0x30` | `Float` | **water_freq** |
| `0x38` | `Float` | **water_wave_speed** |
| `0x3C` | `Float` | **water_dampening** |
| `0x40` | `Float` | **water_normal_scale** |
| `0x44` | `Char` | **water_brush** |
| `0x84` | `Char` | **water_mask** |
| `0xC4` | `Bool` | **water_blend** |

> ### Reference
> Used by:
> [`cGraphicsData`](cGraphicsData)

