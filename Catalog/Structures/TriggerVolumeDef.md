# TriggerVolumeDef
**Size:** `0x88`
**Count:** `0x17`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x0C` | `Key` | **onEnter** |
| `0x1C` | `Key` | **onExit** |
| `0x2C` | `Key` | **onStay** |
| `0x30` | `Nullable` [`(TriggerVolumeEvents)`](TriggerVolumeEvents) | **events** |
| `0x34` | `Bool` | **useGameObjectDimensions** |
| `0x35` | `Bool` | **isKinematic** |
| `0x38` | `Enum` [`(TriggerShape)`](TriggerShape) | **shape** |
| `0x3C` | `Vector3` | **offset** |
| `0x48` | `Float` | **timeToActivate** |
| `0x4C` | `Bool` | **persistentTimer** |
| `0x4D` | `Bool` | **triggerOnceOnly** |
| `0x4E` | `Bool` | **triggerIfNotBeaten** |
| `0x50` | `Enum` [`(TriggerActivationType)`](TriggerActivationType) | **triggerActivationType** |
| `0x54` | `CharPtr` | **luaCallbackOnEnter** |
| `0x58` | `CharPtr` | **luaCallbackOnExit** |
| `0x5C` | `CharPtr` | **luaCallbackOnStay** |
| `0x60` | `Float` | **boxWidth** |
| `0x64` | `Float` | **boxLength** |
| `0x68` | `Float` | **boxHeight** |
| `0x6C` | `Float` | **sphereRadius** |
| `0x70` | `Float` | **capsuleHeight** |
| `0x74` | `Float` | **capsuleRadius** |
| `0x78` | `Bool` | **serverOnly** |

> ### Reference
> Used by:
> [`AudioTriggerDef`](AudioTriggerDef)
> [`Noun`](Noun)
> [`SpawnTriggerDef`](SpawnTriggerDef)
> [`TeleporterDef`](TeleporterDef)
> [`TriggerVolumeComponentDef`](TriggerVolumeComponentDef)

