# cLabsMarker
**Size:** `0xC8`
**Count:** `0x26`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `CharPtr` | **markerName** |
| `0x04` | `UInt32` | **markerId** |
| `0x08` | `Asset` | **nounDef** |
| `0x10` | `Array` `(UInt64)` | **assetOverrideId** |
| `0x1C` | `Vector3` | **pos** |
| `0x28` | `Vector3` | **rotDegrees** |
| `0x34` | `Float` | **scale** |
| `0x38` | `Vector3` | **dimensions** |
| `0x44` | `Bool` | **visible** |
| `0x45` | `Bool` | **castShadows** |
| `0x46` | `Bool` | **backFaceShadows** |
| `0x47` | `Bool` | **onlyShadows** |
| `0x48` | `Bool` | **createWithCollision** |
| `0x49` | `Bool` | **debugDisplayKDTree** |
| `0x4A` | `Bool` | **debugDisplayNormals** |
| `0x4C` | `Enum` [`(cLabsMarker.navMeshSetting)`](cLabsMarker.navMeshSetting) | **navMeshSetting** |
| `0x50` | `Bool` | **ignoreOnXBox** |
| `0x51` | `Bool` | **ignoreOnMinSpec** |
| `0x52` | `Bool` | **ignoreOnPC** |
| `0x53` | `Bool` | **highSpecOnly** |
| `0x54` | `UInt32` | **targetMarkerId** |
| `0x58` | `Nullable` | **volumeDef** |
| `0x5C` | `Nullable` | **pointLightData** |
| `0x60` | `Nullable` | **spotLightData** |
| `0x64` | `Nullable` | **lineLightData** |
| `0x68` | `Nullable` | **parallelLightData** |
| `0x70` | `Nullable` | **graphicsData** |
| `0x74` | `Nullable` | **cameraComponentData** |
| `0x78` | `Nullable` | **animatorData** |
| `0x7C` | `Nullable` | **animatedData** |
| `0x80` | `Nullable` | **decalData** |
| `0x84` | `Nullable` | **waterData** |
| `0x88` | `Nullable` | **grassData** |
| `0x8C` | `Nullable` | **mapCameraData** |
| `0x90` | `Nullable` | **occluderData** |
| `0x94` | `Nullable` | **splineCameraData** |
| `0x98` | `Nullable` | **splineCameraNodeData** |
| `0x9C` | [`(SharedComponentData)`](SharedComponentData) | **componentData** |

> ### Reference
> Used by:
> [`Markerset`](Markerset)

