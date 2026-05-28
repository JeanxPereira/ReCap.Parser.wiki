# Binary Format Reference

The wire-level contract AssetData.Parser implements. This is the reference you reach for when a field parses wrong or you're decoding a new format by hand. For the bigger picture of *how* the client drives this, read [[Asset System]] first.

## Two regions per asset

Every asset is laid out as a fixed **header** followed by a variable **blob**:

- **Header** — the struct instance. Scalar and vector fields live at fixed byte offsets. Reference/array/string fields store a small **indicator** or **count** here, not the data itself.
- **Blob** — variable-length data (strings, arrays, nested nullable structs), read sequentially by a cursor.

The blob cursor advances in **field-declaration order**, not offset order. This is an invariant of the format and the single easiest thing to break when authoring a stub: declare fields in the order the client declared them.

```mermaid
flowchart LR
    subgraph asset["asset bytes"]
        H["header<br/>fixed-offset fields<br/>+ indicators / counts"]
        B["blob<br/>strings, arrays, nullable structs<br/>(cursor walks in declaration order)"]
    end
    H -.->|indicator / count points into| B
```

## Wire-shape sentinels

When `FindTypeByHash(field.typeHash)` returns nothing, the hash is a **sentinel** describing a shape rather than a struct. These are FNV-1a hashes of canonical type names.

| Hash | Name | `DataType` | Wire shape |
| :-- | :-- | :-- | :-- |
| `0x9C617503` | `asset` | `Asset` | Name string in blob; resolved to a live object (load-now reference). |
| `0x46842E82` | `Key` | `Key` | `u32` indicator in header; if non-zero, a null-terminated key string in the blob (deferred reference). |
| `0x71AB5182` | `Nullable` | `Nullable` | `u32` indicator; if non-zero, a sub-struct is laid out in the blob at the cursor — parser recurses. |
| `0x19E2690D` | `char*` | `CharPtr` | `u32` indicator; if non-zero, one C-string in the blob. The primary string carrier. |
| `0xF6C8069D` | `char` | `Char` | Inline `char[bufferSize]` when `bufferSize > 0`; otherwise dynamic like `CharPtr`. For fixed-size names. |
| `0x1D1FF116` | `cLocalizedAssetString` | `LocalizedAssetString` | Two `u32` indicators (8-byte header); each non-zero one consumes a string from the blob. |
| `0x555CCDF4` | `array` | `Array` | `u32 hasValue` + `u32 count` in header, then `count x stride` bytes in the blob. Element type dictates per-element parsing. |
| `0x096339A2` | `Enum` | `Enum` | `u32` raw value, resolved against the enum table on the field descriptor. |

> `tAssetPropertyVector` (`0xE8A2A5D7`) is a **legacy/unused** sentinel. On disk, property data is a normal registered struct/array (`cAssetPropertyList { mpAssetProperties: array<cAssetProperty> }`), not this sentinel — the parser never hits it. An earlier draft of the C# port fabricated a `DataType.Struct` (`0x8`) and an `AssetPropertyVector` layout; both were corrected to match the client.

Of the heap-owning sentinels, the client flags exactly three as "owns memory" (`Asset`, `Nullable`, `cLocalizedAssetString`) so the destructor knows to recurse before freeing.

## Value types

Copied as raw bytes at the field's header offset.

| Hash | Name | Size | `DataType` |
| :-- | :-- | --: | :-- |
| `0x68FE5F59` | `bool` | 4 | `Bool` |
| `0xCDBE69CA` | `uint8_t` | 1 | `UInt8` |
| `0x7EF65E35` | `uint16_t` | 2 | `UInt16` |
| `0x1F886EB0` | `int` | 4 | `Int` |
| `0x45D8F3DE` | `int32_t` | 4 | `Int32` |
| `0xE48967A3` | `uint32_t` | 4 | `UInt32` |
| `0x2E10AAAE` | `HashId` | 4 | `HashId` |
| `0x1FB04A19` | `tObjID` | 4 | `ObjId` |
| `0x4EDCD7A9` | `float` | 4 | `Float` |
| `0x4C91FF43` | `int64` | 8 | `Int64` |
| `0x5DDA2052` | `uint64_t` | 8 | `UInt64` |
| `0x9EB342FE` | `cSPVector2` | 8 | `Vector2` |
| `0x9EB342FF` | `cSPVector3` | 12 | `Vector3` |
| `0x9EB342F8` | `cSPVector4` | 16 | `Vector4` |
| `0x75EC94F5` | `orientation` | 16 | `Orientation` (quaternion XYZW) |

## Array dispatch

The array branch (`0x555CCDF4`) decides three ways on the **element** type hash:

```
elemType = FindTypeByHash(field.elementHash)
if elemType is a registered struct:
    repeat N times: DeserializeObject(elemPtr, elemType); elemPtr += stride
elif field.elementHash == 0x19E2690D (CharPtr):
    repeat N times: walk a null-terminated string from the blob
else:
    raw bytes already inline — no per-element parsing
```

So arrays of struct and arrays of string are the only nested cases. **Arrays of `Nullable` / `Key` / `cLocalizedAssetString` are not supported** by the binary parser — the on-disk format never emits them, so this is a non-issue, but it's worth knowing if a stub looks like it should have one.

## Type-descriptor layout

Each registered type is a fixed record. The fields that matter for parsing:

| Offset | Meaning |
| :-- | :-- |
| `0x000` | type name (`char*`) |
| `0x004` | `typeHash` (FNV-1a of name) |
| `0x008` | field descriptors base ptr (stride `0x60`) |
| `0x00C` | field count |
| `0x010` | instance size |
| `0x014` | flattened size (sum of nested instance sizes) |
| `0xA68` | structural fingerprint (schema version) |
| `0xA70` | vtable: Finalize (`+0x0C`), Destroy (`+0x10`) — the only live slots on the parse path |

Each **field descriptor** (`0x60` bytes):

| Offset | Meaning |
| :-- | :-- |
| `0x004` | field type hash (declared type name OR a sentinel) |
| `0x00C` | field name (`char*`) |
| `0x014` | in-struct byte offset |
| `0x018` | declared count (1 = scalar) |
| `0x028` | element type hash (arrays / pointers — the recurse target) |
| `0x02C` | element stride (bytes per element) |
| `0x030` | count storage offset (where `N` lives in the struct) |
| `0x034` | enum value table (when type hash is `Enum`) |

> The `+0x1C` "container strategy" slot decompiles to the identity function — there is **no hidden per-field container logic**. The array / Nullable / string branches in `DeserializeObject` are the complete dynamic-memory story.

## `cAssetProperty` — a worked example

The "property vector" is two ordinary registered structs (not the legacy sentinel):

```
cAssetPropertyList {
    mpAssetProperties : array<cAssetProperty>   // stride 0xBC, count at +4
}

cAssetProperty (0xBC / 188 bytes):
  0x00  key    guid (u32)
  0x04  name   char[80]   (Char sentinel 0xF6C8069D, fixed inline buffer)
  0x54  type   guid (u32) — variant discriminator for `value`
  0x58  value  char[80]   (inline, interpreted per `type`)
  0xA8  ..     ~20 bytes tail / pad
```

`type@0x54` is a **variant discriminator** that selects how `value@0x58` is read. No special wire handling needed — it's a plain struct + array.

## DBPF package wrapper

Assets ship inside `AssetData_Binary.package`, a DBPF/DBBF archive:

```mermaid
flowchart TD
    Open[open package] --> Magic{magic}
    Magic -->|DBPF| V32[32-bit index offsets]
    Magic -->|DBBF| V64[64-bit index offsets]
    Magic -->|other| Err[InvalidDataException]
    V32 & V64 --> Idx[read index header]
    Idx --> Loop[read N entries:<br/>ResourceKey + offset + sizes + compressionFlag]
    Loop --> Names[load sporemaster/names -> registry]
    Names --> Get["GetAsset(name | key)"]
    Get --> Read["seek + read; if compressed, RefPack decompress"]
    Read --> Bytes[(payload bytes)]
```

- **Name resolution** uses three name registries: `reg_type.txt` + `reg_file.txt` (embedded in the Core library) plus `sporemaster/names` from inside the package.
- **RefPack** (EA QFS) decompression is implemented inline.
- Lookups are `O(1)` in this port (the client uses hash buckets; the original C# used linear scans — since fixed).

## Catalog file format

`catalog_*.bin` is itself a parsed asset describing what's in the package:

```
Catalog (8-byte header):
  +0x04  count
  +...   entries[] — array of CatalogEntry, stride 0x28

CatalogEntry (40 bytes):
  +0x00  assetNameWType      (CharPtr — "foo.Noun")
  +0x08  compileTime         (Int64)
  +0x10  version             (Int)
  +0x14  typeCrc             (UInt32)
  +0x18  dataCrc             (UInt32)
  +0x1C  sourceFileNameWType (CharPtr — "foo.noun.xml")
  +0x20  tags[]              (Array<CharPtr>, count at +0x24)
```

This is implemented end-to-end in `Catalog.cs` / `CatalogEntry.cs` and validates against the client's `ProcessCatalogItem`.

## See also

- [[Asset System]] — how the client drives all of the above.
- [[Adding a Format]] — turn this knowledge into a working stub.
- [[Catalog Reference]] — every documented format and enum.
