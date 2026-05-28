# Getting Started

Parse your first Darkspore asset. You'll need a copy of `AssetData_Binary.package` from a Darkspore installation — it is not redistributed with this project.

## Install

### Option A — download a release (no .NET needed)

Grab a self-contained binary for your platform from the [latest release](https://github.com/JeanxPereira/AssetData.Parser/releases/latest):

| Platform | CLI | Editor |
| :-- | :-- | :-- |
| Windows | `AssetData-CLI-<version>-windows.zip` | `AssetData-Editor-<version>-windows.zip` |
| Linux | `AssetData-CLI-<version>-linux.tar.gz` | `AssetData-Editor-<version>-linux.tar.gz` |
| macOS | `AssetData-CLI-<version>-macos.tar.gz` | `AssetData-Editor-<version>-macos.tar.gz` |

Each release also ships `SHA256SUMS.txt`; verify with `sha256sum -c SHA256SUMS.txt` (or `Get-FileHash` on Windows). The binaries are single-file and self-contained — unzip and run.

### Option B — build from source

Requires the **.NET 10 SDK**.

```
git clone https://github.com/JeanxPereira/AssetData.Parser
cd AssetData.Parser
dotnet build
```

### Option C — use the library

The Core library is published as a NuGet package (`AssetData.Parser.Core`) to GitHub Packages on each release.

## CLI

The CLI parses one asset, lists a package, or batch-exports.

```
dotnet run --project src/CLI -- -d AssetData_Binary.package -r registries -v -a PC_EL_Rogue.noun
```

| Flag | Meaning |
| :-- | :-- |
| `-d`, `--dbpf` | Path to the DBPF package (`AssetData_Binary.package`). |
| `-r`, `--registries` | Directory of registry files for name resolution. |
| `-a`, `--asset` | Asset to parse by name. Accepts `random:*:N` to batch-parse N random assets. |
| `-v` | Verbose — dump the full parsed tree. |
| `-o`, `--output` | Output directory for XML export. |
| `--xml` | Export the parsed asset to XML. |
| `--list` | List assets in the package. |
| `-h` | Full help. |

`catalog_N.bin` files are recognized automatically.

## As a library

```csharp
using AssetData.Parser;
using AssetData.Parser.Model;

using var dbpf = new DbpfReader("AssetData_Binary.package");
var service = new AssetService();

byte[]? bytes = dbpf.GetAsset("PC_EL_Rogue.noun");
AssetValue root = service.Load(bytes, "noun", headerSize: 8);

// Walk the tree — pure POCO, no observable bookkeeping.
foreach (var child in root.Children)
{
    switch (child)
    {
        case StringValue s when s.Kind == AssetValueKind.Asset:
            Console.WriteLine($"asset {s.Name} = {s.Value}");
            break;
        case NumberValue n:
            Console.WriteLine($"{n.OriginalType} {n.Name} = {n.Value}");
            break;
        case StructValue sub:
            Console.WriteLine($"struct {sub.Name} ({sub.TypeName})");
            break;
    }
}
```

The shapes you'll encounter (`StringValue`, `NumberValue`, `StructValue`, `ArrayValue`, …) and what their `Kind`/`OriginalType` mean are described on [[Binary Format]] and [[Parser Architecture]].

## In the editor

The Avalonia editor opens a package, browses its assets, and renders the parsed tree with two-way-bindable fields. It consumes the same L1 core and wraps each node in an `EditorNode` adapter; edits round-trip through XML. See [[Parser Architecture]] for the L1/L2 split.

## Where to next

- New to the format? Read [[Asset System]] then [[Binary Format]].
- Want to support a format that isn't catalogued yet? [[Adding a Format]].
- Looking for a specific struct or enum? [[Catalog Reference]].
