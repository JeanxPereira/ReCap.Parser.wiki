# Noun
**Size:** `0x1E0`
**Count:** `0x40`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `Enum` [`(NounType)`](NounType) | **nounType** |
| `0x04` | `Bool` | **clientOnly** |
| `0x05` | `Bool` | **isFixed** |
| `0x06` | `Bool` | **isSelfPowered** |
| `0x08` | `Enum` [`(GfxPickMethod)`](GfxPickMethod) | **gfxPickMethod** |
| `0x0C` | `Float` | **lifetime** |
| `0x10` | `Key` | **prefab** |
| `0x14` | `Float` | **graphicsScale** |
| `0x24` | `Key` | **modelKey** |
| `0x34` | `Key` | **levelEditorModelKey** |
| `0x38` | [`(cSPBoundingBox)`](cSPBoundingBox) | **bbox** |
| `0x50` | `Enum` [`(PresetExtents)`](PresetExtents) | **presetExtents** |
| `0x60` | `Key` | **voice** |
| `0x70` | `Key` | **foot** |
| `0x80` | `Key` | **flightSound** |
| `0x84` | `Nullable` [`(cGameObjectGfxStates)`](cGameObjectGfxStates) | **gfxStates** |
| `0x88` | `Nullable` [`(cDoorDef)`](cDoorDef) | **doorDef** |
| `0x8C` | `Nullable` [`(cSwitchDef)`](cSwitchDef) | **switchDef** |
| `0x90` | `Nullable` [`(cPressureSwitchDef)`](cPressureSwitchDef) | **pressureSwitchDef** |
| `0x94` | `Nullable` [`(CrystalDef)`](CrystalDef) | **crystalDef** |
| `0x98` | `UInt64` | **assetId** |
| `0xA0` | `Asset` | **npcClassData** |
| `0xA4` | `Asset` | **playerClassData** |
| `0xA8` | `Asset` | **characterAnimationData** |
| `0xAC` | `Nullable` [`(cThumbnailCaptureParameters)`](cThumbnailCaptureParameters) | **creatureThumbnailData** |
| `0xB0` | `Array` `(UInt64)` | **eliteAssetIds** |
| `0xB8` | `Enum` [`(PhysicsType)`](PhysicsType) | **physicsType** |
| `0xBC` | `Float` | **density** |
| `0xCC` | `Key` | **physicsKey** |
| `0xD0` | `Bool` | **affectsNavMesh** |
| `0xD1` | `Bool` | **dynamicWall** |
| `0xD4` | `Asset` | **aiDefinition** |
| `0xD8` | `Bool` | **hasNetworkComponent** |
| `0xD9` | `Bool` | **hasCameraComponent** |
| `0xDA` | `Bool` | **hasCombatantComponent** |
| `0xDB` | `Bool` | **hasLocomotion** |
| `0xDC` | `Enum` [`(LocomotionType)`](LocomotionType) | **locomotionType** |
| `0xE0` | `Enum` [`(spawnTeamId)`](spawnTeamId) | **spawnTeamId** |
| `0xE4` | `Bool` | **isIslandMarker** |
| `0xE8` | `CharPtr` | **activateFnNamespace** |
| `0xEC` | `CharPtr` | **tickFnNamespace** |
| `0xF0` | `CharPtr` | **deactivateFnNamespace** |
| `0xF4` | `CharPtr` | **startFnNamespace** |
| `0xF8` | `CharPtr` | **endFnNamespace** |
| `0xFC` | [`(SharedComponentData)`](SharedComponentData) | **componentData** |
| `0x124` | `Nullable` [`(TriggerVolumeDef)`](TriggerVolumeDef) | **triggerVolume** |
| `0x128` | `Nullable` [`(ProjectileDef)`](ProjectileDef) | **projectile** |
| `0x12C` | `Nullable` [`(OrbitDef)`](OrbitDef) | **orbit** |
| `0x130` | `Nullable` [`(LocomotionTuning)`](LocomotionTuning) | **locomotionTuning** |
| `0x134` | `Asset` | **gravityData** |
| `0x144` | `Key` | **toonType** |
| `0x148` | `Bool` | **isFlora** |
| `0x149` | `Bool` | **isMineral** |
| `0x14A` | `Bool` | **isCreature** |
| `0x14B` | `Bool` | **isPlayer** |
| `0x14C` | `Bool` | **isSpawned** |
| `0x15C` | `Key` | **modelEffect** |
| `0x16C` | `Key` | **removalEffect** |
| `0x18C` | `Key` | **meleeDeathEffect** |
| `0x19C` | `Key` | **meleeCritEffect** |
| `0x1AC` | `Key` | **energyDeathEffect** |
| `0x1BC` | `Key` | **energyCritEffect** |
| `0x1CC` | `Key` | **plasmaDeathEffect** |
| `0x1DC` | `Key` | **plasmaCritEffect** |

