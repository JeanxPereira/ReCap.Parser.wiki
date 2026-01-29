# cParallelLightData
**Size:** `0x54`
**Count:** `0xD`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x18` | `Vector3` | **diffuse_color** |
| `0x24` | `Float` | **diffuse_lamp_power** |
| `0x28` | `Float` | **specular_lamp_power** |
| `0x2C` | `Vector3` | **fill_diffuse** |
| `0x38` | `Vector3` | **fill_diffuse_power** |
| `0x38` | `Vector3` | **fill_diffuse_power** |
| `0x3C` | `Vector3` | **fill_specular_power** |
| `0x40` | `Bool` | **has_spec** |
| `0x41` | `Bool` | **enable** |
| `0x44` | `Enum` [`(cParallelLightData.type)`](cParallelLightData.type) | **type** |
| `0x48` | `Float` | **radius** |
| `0x4C` | `Float` | **inner_radius** |
| `0x50` | `Enum` [`(cParallelLightData.shadowed)`](cParallelLightData.shadowed) | **shadowed** |

> ### Reference
> Used by:
> [`cLabsMarker`](cLabsMarker)

