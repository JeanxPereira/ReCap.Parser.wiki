# cLobParams
**Size:** `0x54`
**Count:** `0x9`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x48` | `Float` | **planeDirLinearParam** |
| `0x4C` | `Float` | **upLinearParam** |
| `0x50` | `Float` | **upQuadraticParam** |
| `0x18` | `Vector3` | **lobUpDir** |
| `0x3C` | `Vector3` | **planeDir** |
| `0x30` | `Int` | **bounceNum** |
| `0x34` | `Float` | **bounceRestitution** |
| `0x38` | `Bool` | **groundCollisionOnly** |
| `0x39` | `Bool` | **stopBounceOnCreatures** |

> ### Reference
> Used by:
> [`cLocomotionData`](cLocomotionData)

