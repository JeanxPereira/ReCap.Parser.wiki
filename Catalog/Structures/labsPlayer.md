# labsPlayer
**Size:** `0x14B8`
**Count:** `0x18`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `Bool` | **mbDataSetup** |
| `0x0C` | `Int` | **mCurrentDeckIndex** |
| `0x10` | `Int` | **mQueuedDeckIndex** |
| `0x18` | [`(labsCharacter)`](labsCharacter) | **mCharacters** |
| `0x1278` | `UInt8` | **mPlayerIndex** |
| `0x12DC` | `UInt8` | **mTeam** |
| `0x1280` | `UInt8` | **mPlayerOnlineId** |
| `0x04` | `UInt32` | **mStatus** |
| `0x08` | `Float` | **mStatusProgress** |
| `0x12E0` | `ObjId` | **mCurrentCreatureId** |
| `0x12E4` | `Float` | **mEnergyPoints** |
| `0x12EC` | `Bool` | **mbIsCharged** |
| `0x12F0` | `Int` | **mDNA** |
| `0x133C` | [`(cPlayerCrystal)`](cPlayerCrystal) | **mCrystals** |
| `0x13CC` | `Bool` | **mCrystalBonuses** |
| `0x12FC` | `UInt32` | **mAvatarLevel** |
| `0x12F8` | `Float` | **mAvatarXP** |
| `0x1304` | `UInt32` | **mChainProgression** |
| `0x1408` | `Bool` | **mLockCamera** |
| `0x1414` | `Bool` | **mbLockedOverdrive** |
| `0x1415` | `Bool` | **mbLockedCrystals** |
| `0x1418` | `UInt32` | **mLockedAbilityMin** |
| `0x1420` | `UInt32` | **mLockedDeckIndexMin** |
| `0x140C` | `UInt32` | **mDeckScore** |

