# cWaterData
**Size:** `0x1B0`
**Count:** `0x1C`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `Vector2` | **size** |
| `0x08` | `Char` | **reflection** |
| `0x48` | `Char` | **mask** |
| `0x88` | `Char` | **normal_mask** |
| `0xC8` | `Char` | **splash_effect** |
| `0x108` | `Char` | **foam_effect** |
| `0x148` | `Vector3` | **diffuseTint** |
| `0x154` | `Vector3` | **specularTint** |
| `0x160` | `Vector3` | **depthFogColor** |
| `0x16C` | `Vector2` | **tile** |
| `0x174` | `Float` | **normalLevel** |
| `0x178` | `Float` | **specExponent** |
| `0x17C` | `Float` | **fresnel_bias** |
| `0x180` | `Float` | **fresnel_power** |
| `0x184` | `Float` | **refract_level** |
| `0x188` | `Float` | **reflect_level** |
| `0x18C` | `Float` | **depth_fog** |
| `0x190` | `Float` | **refract_cue_bias** |
| `0x194` | `Float` | **refract_cue_scale** |
| `0x198` | `Float` | **reflect_cue_bias** |
| `0x19C` | `Float` | **reflect_cue_scale** |
| `0x1A0` | `Float` | **normal_cue_bias** |
| `0x1A4` | `Float` | **normal_cue_scale** |
| `0x1A8` | `Int` | **simulation** |
| `0x1AC` | `Bool` | **soft_edges** |
| `0x1AD` | `Bool` | **interactive** |
| `0x1AE` | `Bool` | **enable** |
| `0x1AF` | `Bool` | **display_volume** |

> ### Reference
> Used by:
> [`cLabsMarker`](cLabsMarker)

