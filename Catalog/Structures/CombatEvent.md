# CombatEvent
**Size:** `0x10`
**Count:** `0x8`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `UInt16` | **flags** |
| `0x04` | `Float` | **deltaHealth** |
| `0x08` | `Float` | **absorbedAmount** |
| `0x0C` | `ObjId` | **targetID** |
| `0x10` | `ObjId` | **sourceID** |
| `0x14` | `ObjId` | **abilityID** |
| `0x18` | `Vector3` | **damageDirection** |
| `0x24` | `Int32` | **integerHpChange** |

