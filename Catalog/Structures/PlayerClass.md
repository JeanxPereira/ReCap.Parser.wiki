# PlayerClass
**Size:** `0x100`
**Count:** `0x1A`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `Bool` | **testingOnly** |
| `0x10` | `CharPtr` | **speciesName** |
| `0x20` | `Key` | **nameLocaleKey** |
| `0x30` | `Key` | **shortNameLocaleKey** |
| `0x40` | `Key` | **localeTableID** |
| `0x44` | `Bool` | **homeworld** |
| `0x48` | `Enum` [`(PlayerClass.creatureClass)`](PlayerClass.creatureClass) | **creatureClass** |
| `0x4C` | `Enum` [`(PlayerClass.primaryAttribute)`](PlayerClass.primaryAttribute) | **primaryAttribute** |
| `0x50` | `Int` | **unlockLevel** |
| `0x60` | `Key` | **basicAbility** |
| `0x70` | `Key` | **specialAbility1** |
| `0x80` | `Key` | **specialAbility2** |
| `0x90` | `Key` | **specialAbility3** |
| `0xA0` | `Key` | **passiveAbility** |
| `0xAC` | `Vector3` | **sharedAbilityOffset** |
| `0x0C` | `Asset` | **mpClassAttributes** |
| `0x08` | `Asset` | **mpClassEffect** |
| `0xC4` | `Key` | **originalHandBlock** |
| `0xD4` | `Key` | **originalFootBlock** |
| `0xE4` | `Key` | **originalWeaponBlock** |
| `0xE8` | `Float` | **weaponMinDamage** |
| `0xEC` | `Float` | **weaponMaxDamage** |
| `0xF8` | `Bool` | **noHands** |
| `0xF9` | `Bool` | **noFeet** |
| `0xA4` | `Array` `Enum` [`(PlayerClass.descriptionTag)`](PlayerClass.descriptionTag) | **descriptionTag** |
| `0xF0` | `Array` [`(cKeyAsset)`](cKeyAsset) | **editableCharacterPart** |

