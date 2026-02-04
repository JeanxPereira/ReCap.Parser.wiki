# NonPlayerClass
**Size:** `0x7C`
**Count:** `0x13`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `Bool` | **testingOnly** |
| `0x04` | `Enum` [`(NonPlayerClass.creatureType)`](NonPlayerClass.creatureType) | **creatureType** |
| `0x08` | `Asset` | **mpClassEffect** |
| `0x0C` | `Asset` | **mpClassAttributes** |
| `0x10` | `cLocalizedAssetString` | **name** |
| `0x24` | `Int` | **challengeValue** |
| `0x28` | `Array` `Enum` [`(NonPlayerClass.dropType)`](NonPlayerClass.dropType) | **dropType** |
| `0x34` | `Float` | **dropDelay** |
| `0x38` | `Float` | **aggroRange** |
| `0x3C` | `Float` | **alertRange** |
| `0x40` | `Float` | **dropAggroRange** |
| `0x44` | `Enum` [`(NonPlayerClass.mNPCType)`](NonPlayerClass.mNPCType) | **mNPCType** |
| `0x48` | `Int` | **npcRank** |
| `0x4C` | `Bool` | **targetable** |
| `0x50` | `cLocalizedAssetString` | **description** |
| `0x64` | `Float` | **playerCountHealthScale** |
| `0x68` | `Array` [`(cLongDescription)`](cLongDescription) | **longDescription** |
| `0x70` | `Array` [`(cEliteAffix)`](cEliteAffix) | **eliteAffix** |
| `0x78` | `Bool` | **playerPet** |

