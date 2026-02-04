# sporelabsObject
**Size:** `0x308`
**Count:** `0x17`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x54` | `UInt8` | **mTeam** |
| `0x5C` | `Bool` | **mbPlayerControlled** |
| `0x58` | `UInt32` | **mInputSyncStamp** |
| `0x55` | `UInt8` | **mPlayerIdx** |
| `0x34` | `Vector3` | **mLinearVelocity** |
| `0x40` | `Vector3` | **mAngularVelocity** |
| `0x18` | `Vector3` | **mPosition** |
| `0x24` | `Vector4` | **mOrientation** |
| `0x10` | `Float` | **mScale** |
| `0x14` | `Float` | **mMarkerScale** |
| `0xAC` | `UInt32` | **mLastAnimationState** |
| `0xB8` | `UInt64` | **mLastAnimationPlayTimeMs** |
| `0xC0` | `UInt32` | **mOverrideMoveIdleAnimationState** |
| `0x258` | `UInt32` | **mGraphicsState** |
| `0x260` | `UInt64` | **mGraphicsStateStartTimeMs** |
| `0x268` | `UInt64` | **mNewGraphicsStateStartTimeMs** |
| `0x5F` | `Bool` | **mVisible** |
| `0x60` | `Bool` | **mbHasCollision** |
| `0x50` | `ObjId` | **mOwnerID** |
| `0x61` | `UInt8` | **mMovementType** |
| `0x284` | `Bool` | **mDisableRepulsion** |
| `0x288` | `UInt32` | **mInteractableState** |
| `0x88` | `UInt32` | **sourceMarkerKey.markerId** |

