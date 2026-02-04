# LootSuffix
**Size:** `0x248`
**Count:** `0x57`

## Structure
| Offset | DataType | Name |
| :-: | :- | :- |
| `0x00` | `UInt32` | **suffixId** |
| `0x10` | `Key` | **suffixName** |
| `0x14` | `Int` | **minLevel** |
| `0x18` | `Int` | **maxLevel** |
| `0x1C` | `Array` [`(LootData)`](LootData) | **partTypes** |
| `0x24` | `Array` [`(LootData)`](LootData) | **classTypes** |
| `0x2C` | `Array` [`(LootData)`](LootData) | **scienceTypes** |
| `0x34` | `Bool` | **isUnique** |
| `0x35` | `Bool` | **isBasic** |
| `0x208` | `Array` [`(LootData)`](LootData) | **modifierGranted** |
| `0x210` | `Array` [`(LootData)`](LootData) | **abilityImproved** |
| `0x38` | `Float` | **strength** |
| `0x3C` | `Float` | **dexterity** |
| `0x40` | `Float` | **mind** |
| `0x48` | `Float` | **health** |
| `0x4C` | `Float` | **mana** |
| `0x60` | `Float` | **critical** |
| `0x90` | `Float` | **criticalDamage** |
| `0x54` | `Float` | **physicalDefense** |
| `0x5C` | `Float` | **energyDefense** |
| `0xA0` | `Float` | **projectileSpeed** |
| `0x98` | `Float` | **cooldown** |
| `0xCC` | `Float` | **aoeDamage** |
| `0xA4` | `Float` | **aoeResistance** |
| `0xF8` | `Float` | **movementSpeed** |
| `0xC4` | `Float` | **lifeSteal** |
| `0x108` | `Float` | **manaSteal** |
| `0x94` | `Float` | **attackSpeed** |
| `0xD8` | `Float` | **damageLifeType** |
| `0xD0` | `Float` | **damageTechType** |
| `0xD4` | `Float` | **damageQuantumType** |
| `0xE0` | `Float` | **damageNecroType** |
| `0xDC` | `Float` | **damagePlasmaType** |
| `0xEC` | `Float` | **resistLifeType** |
| `0xE4` | `Float` | **resistTechType** |
| `0xE8` | `Float` | **resistQuantumType** |
| `0xF4` | `Float` | **resistNecroType** |
| `0xF0` | `Float` | **resistPlasmaType** |
| `0x130` | `Float` | **aoeRadius** |
| `0x134` | `Float` | **petDamage** |
| `0x138` | `Float` | **petHealth** |
| `0x13C` | `Float` | **crystalFind%** |
| `0x154` | `Float` | **lootFind%** |
| `0x140` | `Float` | **dnaDropped%** |
| `0x144` | `Float` | **rangeIncrease** |
| `0x148` | `Float` | **orbEffect** |
| `0x14C` | `Float` | **overdriveBuildup%** |
| `0x150` | `Float` | **overdriveDuration%** |
| `0x158` | `Float` | **surefooted%** |
| `0x100` | `Float` | **buffDuration%** |
| `0x104` | `Float` | **debuffShorten%** |
| `0x10C` | `Float` | **debuffLengthen%** |
| `0x18C` | `Float` | **dotDamage%** |
| `0x190` | `Float` | **aggroInc%** |
| `0x194` | `Float` | **aggroDec%** |
| `0x198` | `Float` | **physDmg%** |
| `0x19C` | `Float` | **physAbDmg%** |
| `0x1A0` | `Float` | **energyDmg%** |
| `0x1A4` | `Float` | **energyAbDmg%** |
| `0x15C` | `Float` | **immStun** |
| `0x128` | `Float` | **immBanish** |
| `0x12C` | `Float` | **immKnockBack** |
| `0x164` | `Float` | **immSleep** |
| `0x168` | `Float` | **immTaunt** |
| `0x16C` | `Float` | **immTerror** |
| `0x170` | `Float` | **immSilence** |
| `0x174` | `Float` | **immCurse** |
| `0x178` | `Float` | **immPoison** |
| `0x17C` | `Float` | **immBurn** |
| `0x180` | `Float` | **immRoot** |
| `0x184` | `Float` | **immSlow** |
| `0x188` | `Float` | **immPull** |
| `0x1A8` | `Float` | **channelTime%** |
| `0x1AC` | `Float` | **ccDur%** |
| `0x1B0` | `Float` | **dotDur%** |
| `0x1B4` | `Float` | **aoeDurInc%** |
| `0x1B8` | `Float` | **healInc%** |
| `0x1CC` | `Float` | **deploy** |
| `0x1D0` | `Float` | **physDmgDecFlat** |
| `0x1D4` | `Float` | **energyDmgDecFlat** |
| `0x1D8` | `Float` | **minWpnDmg** |
| `0x1DC` | `Float` | **maxWpnDmg** |
| `0x1E0` | `Float` | **minWpnDmg%** |
| `0x1E4` | `Float` | **maxWpnDmg%** |
| `0x1E8` | `Float` | **attDmg** |
| `0x1EC` | `Float` | **attDmg%** |
| `0x1F4` | `Float` | **xpBoost%** |

