# CatalogEntry
**Size:** `0x28`
**Count:** `0x7`

## Structure
| Offset | DataType | Name |
| :--- | :--- | :--- |
| `0x00` | `CharPtr` | **assetNameWType** |
| `0x08` | `Int64` | **compileTime** |
| `0x10` | `Int` | **version** |
| `0x14` | `UInt` | **typeCrc** |
| `0x18` | `UInt` | **dataCrc** |
| `0x1C` | `CharPtr` | **sourceFileNameWType** |
| `0x20` | `Array<CharPtr>` | **tags** |

---
## Reference
> Used by:

- [[`Catalog`|Catalog]]

