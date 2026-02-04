# cEffectEventData
**Size:** `0x40`
**Count:** `0xD`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x0C` | `Key` | **name** |
| `0x10` | `Bool` | **bScaleWithObject** |
| `0x18` | `Key` | **localizedTextKey** |
| `0x11` | `Bool` | **bHasTextValue** |
| `0x12` | `Bool` | **bSetModelPointer** |
| `0x13` | `Bool` | **bZUpAlignment** |
| `0x14` | `Bool` | **bCreatureOrientationAlignment** |
| `0x15` | `Bool` | **bUseTargetPoint** |
| `0x16` | `Bool` | **bSetDirectionFromSecondaryObject** |
| `0x30` | `Float` | **screenShakeScaleLocalPlayer** |
| `0x34` | `Float` | **screenShakeScaleEveryone** |
| `0x38` | `Float` | **screenShakeScaleLocalPlayerCritical** |
| `0x3C` | `Float` | **screenShakeScaleEveryoneCritical** |

> ### Reference
> Used by:
> [`ServerEventDef`](ServerEventDef)

