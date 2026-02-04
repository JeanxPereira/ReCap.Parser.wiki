# UnlockDef
**Size:** `0x50`
**Count:** `0xB`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `Int` | **id** |
| `0x04` | `Int` | **prerequisite** |
| `0x08` | `Int` | **cost** |
| `0x0C` | `Int` | **level** |
| `0x10` | `Int` | **rank** |
| `0x14` | `Enum` [`(UnlockDef.unlockType)`](UnlockDef.unlockType) | **unlockType** |
| `0x18` | `Int` | **value** |
| `0x1C` | `Enum` [`(UnlockDef.unlockFunction)`](UnlockDef.unlockFunction) | **unlockFunction** |
| `0x2C` | `Key` | **image** |
| `0x3C` | `Key` | **title** |
| `0x4C` | `Key` | **description** |

> ### Reference
> Used by:
> [`UnlocksTuning`](UnlocksTuning)

