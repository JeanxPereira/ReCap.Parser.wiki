# LootRigblock
**Size:** `0x8C`
**Count:** `0xC`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `UInt32` | **rigblockId** |
| `0x10` | `Key` | **rigblockName** |
| `0x20` | `Key` | **rigblockPropKey** |
| `0x24` | `CharPtr` | **rigblockPartType** |
| `0x28` | `Array` [`(LootData)`](LootData) | **classTypes** |
| `0x30` | `Array` [`(LootData)`](LootData) | **scienceTypes** |
| `0x38` | `Array` [`(LootData)`](LootData) | **playerCharacters** |
| `0x40` | `Int` | **minLevel** |
| `0x44` | `Int` | **maxLevel** |
| `0x54` | `Key` | **rigblockPngKey** |
| `0x64` | `Key` | **rigblockCategoryKey** |
| `0x68` | `Bool` | **isUnique** |

