# ServerEvent
**Size:** `0x98`
**Count:** `0x1A`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x04` | `UInt32` | **simpleSwarmEffectID** |
| `0x08` | `UInt8` | **objectFxIndex** |
| `0x04` | `Bool` | **bRemove** |
| `0x0A` | `Bool` | **bHardStop** |
| `0x0B` | `UInt32` | **bForceAttach** |
| `0x0C` | `UInt32` | **bCritical** |
| `0x10` | `Asset` | **asset** |
| `0x18` | `ObjId` | **objectId** |
| `0x1C` | `ObjId` | **secondaryObjectId** |
| `0x20` | `ObjId` | **attackerId** |
| `0x24` | `Vector3` | **position** |
| `0x30` | `Vector3` | **facing** |
| `0x3C` | `Vector4` | **orientation** |
| `0x4C` | `Vector3` | **targetPoint** |
| `0x58` | `Int` | **textValue** |
| `0x5C` | `UInt32` | **clientEventID** |
| `0x60` | `UInt8` | **clientIgnoreFlags** |
| `0x68` | `UInt64` | **lootReferenceId** |
| `0x70` | `UInt64` | **lootInstanceId** |
| `0x78` | `UInt32` | **lootRigblockId** |
| `0x7C` | `UInt32` | **lootSuffixAssetId** |
| `0x80` | `UInt32` | **lootPrefixAssetId1** |
| `0x84` | `UInt32` | **lootPrefixAssetId2** |
| `0x88` | `Int` | **lootItemLevel** |
| `0x8C` | `Int` | **lootRarity** |
| `0x90` | `UInt32` | **lootCreationTime** |

