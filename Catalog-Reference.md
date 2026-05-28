# Catalog Reference

The catalog is the set of format definitions the parser knows how to read. Each one is a fluent stub in `src/Core/Catalog/` that registers a field table; this section of the wiki is **generated automatically** from those registrations, so it always matches the code.

Every catalogued format has its own page listing its size, field offsets, and types, with cross-links to the structs and enums it references. Browse the complete list in the sidebar under **Catalog Assets** (grouped into **Structures** and **Enums**), or start from the highlights below.

> New to the field tables? Read [[Binary Format]] first — it explains what `Array`, `Nullable`, `Char`, the value types, and the offset columns mean. To add a format that isn't here yet, see [[Adding a Format]].

## Structures vs Enums

- **Structures** — the formats and nested structs. Top-level loadable assets ([[Noun]], [[Level]], [[Phase]], …) and the structs they nest ([[WeaponDef]], [[cAIDirector]], [[Gfx]], …).
- **Enums** — named value tables referenced by struct fields ([[NounType]], [[LevelType]], [[CollisionShape]], …).

## Top-level formats

These are the formats you load directly by file extension.

| Format | Role |
| :-- | :-- |
| [[Noun]] | Master game-object def — every creature, NPC, and prop. |
| [[Level]] / [[Markerset]] | Level layout and spawn/marker placement. |
| [[Phase]] | Phase / encounter definition. |
| [[PlayerClass]] / [[NonPlayerClass]] / [[ClassAttributes]] | Hero and enemy class stat blocks. |
| [[ability]] / [[Condition]] | Ability defs and their conditions — the combat scripting entry point. |
| [[objective]] / [[LevelObjectives]] | Level objective defs. |
| [[labsPlayer]] / [[labsCharacter]] / [[labsCrystal]] | The player / character / catalyst reflection triad. |
| [[AIDefinition]] / [[CharacterAnimation]] | AI behaviour and animation defs. |
| [[Catalog]] / [[CatalogEntry]] | The `catalog_*.bin` index that lists what's in a package. |

## Shared building blocks

Structs that show up nested inside many formats:

- Geometry & transforms — [[cSPBoundingBox]], [[OrbitDef]], [[cToolPos]]
- Graphics — [[Gfx]], [[cGfxComponentDef]], [[cGraphicsData]], [[cDecalData]]
- Properties — [[cAssetProperty]], [[cAssetPropertyList]], [[cKeyAsset]], [[cLongDescription]]
- AI & combat — [[cAIDirector]], [[cAINode]], [[cAICondition]], [[CombatantDef]], [[WeaponDef]], [[ProjectileDef]]
- Triggers & volumes — [[TriggerVolumeDef]], [[cVolumeDef]], [[TeleporterDef]], [[InteractableDef]]
- Loot — [[LootData]], [[LootPreferences]], [[LootPrefix]], [[LootSuffix]], [[LootRigblock]]

## Coverage

About **94 of 143** registered formats are catalogued. The gap is concentrated in typed gameplay defs (some creature/class/ability variants) and lower-value scalar tuning configs. Each missing one is a mechanical, data-only addition — the generic parser already handles every wire shape, so no new parser code is ever needed (see [[Adding a Format]]).

> The reverse-engineering ground truth — every registered format with its `Darkspore.exe` address and a present/missing matrix — lives in the ReCap project under `docs/architecture/assetdata-system/FORMAT_COVERAGE.md`.
