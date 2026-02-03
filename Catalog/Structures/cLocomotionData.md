# cLocomotionData
**Size:** `0x290`
**Count:** `0x12`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0xD8` | `UInt64` | **lobStartTime** |
| `0xE0` | `UInt64` | **lobPrevSpeedModifier** |
| `0xE4` | [`(cLobParams)`](cLobParams) | **lobParams** |
| `0x44` | [`(cProjectileParams)`](cProjectileParams) | **mProjectileParams** |
| `0x144` | `UInt32` | **mGoalFlags** |
| `0x148` | `Vector3` | **mGoalPosition** |
| `0x154` | `Vector3` | **mPartialGoalPosition** |
| `0x178` | `Vector3` | **mFacing** |
| `0x184` | `Vector3` | **mExternalLinearVelocity** |
| `0x190` | `Vector3` | **mExternalForce** |
| `0x19C` | `Float` | **mAllowedStopDistance** |
| `0x1A0` | `Float` | **mDesiredStopDistance** |
| `0x90` | `ObjId` | **mTargetObjectId** |
| `0x1AC` | `Vector3` | **mTargetPosition** |
| `0x84` | `Vector3` | **mExpectedGeoCollision** |
| `0x9C` | `Vector3` | **mInitialDirection** |
| `0x138` | `Vector3` | **mOffset** |
| `0x08` | `Int` | **reflectedLastUpdate** |

