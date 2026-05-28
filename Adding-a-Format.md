# Adding a Format

Because the parser is generic, supporting a new asset format means **describing its fields once** — no new parser code, no factory, no per-format loader. This mirrors the client exactly: a format is a reflection stub that registers a field table (see [[Asset System]]).

## The shape of a stub

Drop a class in `src/Core/Catalog/` that extends `AssetCatalog` and overrides `Build()`:

```csharp
namespace AssetData.Parser.Catalog;

public sealed class MyFormat : AssetCatalog
{
    protected override void Build() => Struct("myFormat", size: 0x20,
        Field("id",      DataType.UInt32, 0x0),
        Asset("noun",                     0x4),
        Array("entries", DataType.Float,  0x10));
}
```

`AssetParser` discovers every `AssetCatalog` subclass via reflection at construction and merges its definitions into the `TypeRegistry`. That's the entire registration path.

## DSL helpers

| Helper | Describes | Wire shape ([[Binary Format]]) |
| :-- | :-- | :-- |
| `Field(name, DataType, offset)` | A scalar or vector at a fixed header offset. | value type |
| `Asset(name, offset)` | A load-now asset reference. | `Asset` |
| `Key(name, offset)` | A deferred reference (stored as a hash/key string). | `Key` |
| `CharBuffer(name, offset, size)` | A fixed inline `char[size]`. | `Char` |
| `Array(name, element, offset)` | A counted array; element is a `DataType` or a struct name. | `Array` |
| `Nullable` / `NStruct(name, structName, offset)` | An optional nested struct in the blob. | `Nullable` |
| `IStruct(name, structName, offset)` | An inline nested struct at the header offset. | registered struct |
| `EnumField(name, enumName, offset)` | A `u32` resolved against an enum table. | `Enum` |
| `LocalizedAssetString(name, offset)` | A localized string pair. | `cLocalizedAssetString` |

Enums are declared with the `Enum(...)` builder and bound to fields by name at registration (`ResolveEnumReferences`).

## Field order is part of the contract

The blob cursor advances in **field-declaration order**, not offset order. Declare fields in the same order the client declares them, or variable-length data (strings, arrays, nullable structs) will be read from the wrong position and every field after it will drift. Offsets pin where header scalars live; declaration order pins how the blob is consumed.

## A reliable workflow

1. **Find the stub address.** In the Ghidra ground truth ([`FORMAT_COVERAGE.md`](https://github.com/JeanxPereira/AssetData.Parser)), each registered format lists its `AssetData::Foo` address (e.g. `Noun` at `0x00f6d2b0`).
2. **Decompile `AssetData::Foo`.** It builds the field-descriptor table: for each field you get the name, the declared type hash (a value type, a sentinel, or another struct), the in-struct offset, and — for arrays/pointers — the element type and stride.
3. **Translate each descriptor to one DSL call**, preserving declaration order. Map the type hash to a `DataType` or struct name using the tables on [[Binary Format]].
4. **Test against a real asset.** Parse a known instance with the CLI (`-v`) and eyeball the tree. Misaligned cursors show up as garbage strings or wildly wrong counts shortly after the offending field — that's your cue that a field type, size, or order is wrong.

## Tips

- Most "cursor misalignment" bugs are a wrong `Char` buffer size, a scalar typed as the wrong width, or a field declared out of order. Check those first.
- A field that references another format you haven't catalogued yet will resolve as an unregistered hash. Add the referenced struct too, or stub it.
- Arrays of `Nullable` / `Key` / `cLocalizedAssetString` don't exist on disk — if a stub seems to need one, re-read the descriptor.

## Coverage

~94 of 143 registered formats are catalogued today; the remainder are mechanical, data-only additions concentrated in the typed gameplay defs (creatures, classes, abilities). See [[Catalog Reference]] for the live list and [[Asset System]] for why the generic-parser approach makes each one cheap.
