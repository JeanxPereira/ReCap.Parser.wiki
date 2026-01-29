# cGrassData
**Size:** `0x124`
**Count:** `0x16`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `Char` | **diffuse** |
| `0x40` | `Char` | **normal** |
| `0x80` | `Char` | **mat** |
| `0xC0` | `Vector3` | **diffuseTint** |
| `0xCC` | `Vector3` | **specularTint** |
| `0xD8` | `Vector3` | **size** |
| `0xE4` | `Vector2` | **offset** |
| `0xEC` | `Vector2` | **tile** |
| `0xF4` | `Float` | **normalLevel** |
| `0xF8` | `Float` | **flexibility** |
| `0xFC` | `Float` | **glowLevel** |
| `0x100` | `Float` | **emissiveLevel** |
| `0x104` | `Float` | **density** |
| `0x108` | `Float` | **posVari** |
| `0x10C` | `Float` | **heightVari** |
| `0x110` | `Float` | **width** |
| `0x114` | `Float` | **bend** |
| `0x118` | `Float` | **bendVari** |
| `0x11C` | `Float` | **seed** |
| `0x120` | `Bool` | **cast_shadows** |
| `0x121` | `Bool` | **enable** |
| `0x122` | `Bool` | **display_volume** |

> ### Reference
> Used by:
> [`cLabsMarker`](cLabsMarker)

