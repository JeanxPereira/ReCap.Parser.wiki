# cDecalData
**Size:** `0x10C`
**Count:** `0x10`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `Vector3` | **size** |
| `0x0C` | `CharPtr` | **material** |
| `0x4C` | `Int` | **layer** |
| `0x50` | `Char` | **diffuse** |
| `0x90` | `Char` | **normal** |
| `0xD0` | `Vector3` | **diffuseTint** |
| `0xDC` | `Float` | **opacity** |
| `0xE0` | `Vector3` | **specularTint** |
| `0xEC` | `Float` | **opacityNormal** |
| `0xF0` | `Vector2` | **tile** |
| `0xF8` | `Float` | **normalLevel** |
| `0xFC` | `Float` | **glowLevel** |
| `0x100` | `Float` | **emissiveLevel** |
| `0x104` | `Float` | **specExponent** |
| `0x108` | `Bool` | **enable** |
| `0x109` | `Bool` | **display_volume** |

> ### Reference
> Used by:
> [`cLabsMarker`](cLabsMarker)

