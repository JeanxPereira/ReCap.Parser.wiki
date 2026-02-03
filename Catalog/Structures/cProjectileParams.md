# cProjectileParams
**Size:** `0x290`
**Count:** `0xF`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `Float` | **mSpeed** |
| `0x04` | `Float` | **mAcceleration** |
| `0x08` | `UInt32` | **mJinkInfo** |
| `0x0C` | `Float` | **mRange** |
| `0x10` | `Float` | **mSpinRate** |
| `0x14` | `Vector3` | **mDirection** |
| `0x20` | `UInt8` | **mProjectileFlags** |
| `0x24` | `Float` | **mHomingDelay** |
| `0x28` | `Float` | **mTurnRate** |
| `0x2C` | `Float` | **mTurnAcceleration** |
| `0x34` | `Float` | **mEccentricity** |
| `0x30` | `Bool` | **mPiercing** |
| `0x31` | `Bool` | **mIgnoreGroundCollide** |
| `0x32` | `Bool` | **mIgnoreCreatureCollide** |
| `0x38` | `Bool` | **mCombatantSweepHeight** |

> ### Reference
> Used by:
> [`cLocomotionData`](cLocomotionData)

