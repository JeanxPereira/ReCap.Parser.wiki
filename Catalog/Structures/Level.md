# Level
**Size:** `0x98`
**Count:** `0x13`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `Array` [`(LevelMarkerset)`](LevelMarkerset) | **markersets** |
| `0x14` | `Key` | **music** |
| `0x24` | `Key` | **navMesh** |
| `0x34` | `Key` | **physicsMesh** |
| `0x44` | `Key` | **renderingConfig** |
| `0x54` | `Key` | **footstepEffect** |
| `0x58` | `Nullable` [`(LevelConfig)`](LevelConfig) | **levelConfig** |
| `0x5C` | `Nullable` [`(LevelConfig)`](LevelConfig) | **firstTimeConfig** |
| `0x60` | `Key` | **planetConfig** |
| `0x64` | `Asset` | **levelObjectives** |
| `0x68` | `UInt32` | **name** |
| `0x6C` | `UInt32` | **briefDescription** |
| `0x70` | `UInt32` | **description** |
| `0x74` | `Enum` [`(LevelType)`](LevelType) | **primaryType** |
| `0x78` | `Enum` [`(LevelType)`](LevelType) | **secondaryType** |
| `0x7C` | `Enum` [`(LevelType)`](LevelType) | **tertiaryType** |
| `0x80` | `Enum` [`(LevelType)`](LevelType) | **quadernaryType** |
| `0x90` | `Key` | **planetScreenBG** |
| `0x94` | `Nullable` [`(LevelCameraSettings)`](LevelCameraSettings) | **cameraSettings** |

