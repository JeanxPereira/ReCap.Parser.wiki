# AudioTriggerDef
**Size:** `0x20`
**Count:** `0x8`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `Enum` [`(type)`](type) | **type** |
| `0x10` | `Key` | **sound** |
| `0x14` | `Bool` | **bIs3D** |
| `0x15` | `Bool` | **retrigger** |
| `0x16` | `Bool` | **hardStop** |
| `0x17` | `Bool` | **isVoiceover** |
| `0x18` | `Float` | **voiceLifetime** |
| `0x1C` | `Nullable` [`(TriggerVolumeDef)`](TriggerVolumeDef) | **triggerVolume** |

> ### Reference
> Used by:
> [`SharedComponentData`](SharedComponentData)

