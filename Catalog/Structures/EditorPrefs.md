# EditorPrefs
**Size:** `0x9C`
**Count:** `0x1A`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `Enum` [`(EditorPrefs.cameraMode)`](EditorPrefs.cameraMode) | **cameraMode** |
| `0x04` | `Asset` | **lastLevel** |
| `0x08` | `Bool` | **lastLevelLoadedSuccessfully** |
| `0x18` | `CharPtr` | **lastActiveMarkersetString** |
| `0x20` | [`(cToolPos)`](cToolPos) | **assetBrowser** |
| `0x34` | [`(cToolPos)`](cToolPos) | **propBrowser** |
| `0x48` | [`(cToolPos)`](cToolPos) | **aiEditor** |
| `0x5C` | [`(cToolPos)`](cToolPos) | **layers** |
| `0x71` | `Bool` | **showEditorWidgets** |
| `0x70` | `Bool` | **toolbarVisible** |
| `0x09` | `Bool` | **rotateTool** |
| `0x10` | `Bool` | **HashFunctionn** |
| `0x0B` | `Bool` | **scaleTool** |
| `0x1C` | `Enum` [`(EditorPrefs.transformSpace)`](EditorPrefs.transformSpace) | **transformSpace** |
| `0x0C` | `Bool` | **useClipboardCopy** |
| `0x10` | `Enum` `(Unknown)` | **checkoutProtection** |
| `0x14` | `Bool` | **newLayerInNewFile** |
| `0x72` | `Bool` | **randomRotate** |
| `0x73` | `Bool` | **randomScale** |
| `0x74` | `Float` | **randomScalePercent** |
| `0x78` | `Float` | **gridUnit** |
| `0x7C` | `Float` | **snapAngle** |
| `0x80` | `Array` [`(cAssetQueryString)`](cAssetQueryString) | **recentQueries** |
| `0x88` | `Array` [`(cAssetQueryString)`](cAssetQueryString) | **recentLayerQueries** |
| `0x90` | `Array` [`(cLayerPrefs)`](cLayerPrefs) | **layerPrefs** |
| `0x98` | `Bool` | **useCurrentPositionAsPlayerStartingPoint** |

