# Installation

These instructions describe **SF-Arizona** on the maintained [main branch](https://github.com/AllahPower/SF-Arizona/tree/main). The [legacy implementation](https://github.com/AllahPower/SF-Arizona/tree/legacy/master-outdated) is outdated.

## Prerequisites

| Requirement | Version |
|---|---|
| GTA San Andreas | 1.0 US |
| SA-MP | 0.3.7 R3-1, Arizona RP |
| SAMPFUNCS | v5.5.0 rel.22 |
| Runtime for playing | **ASP.NET Core Runtime .NET 10 x86** |
| SDK for source builds | Stable .NET 10, selected by `global.json` |
| Native build tools | Visual Studio 2026 C++ x86/x64 tools, v145 |
| Script shell | PowerShell 7 |

Install the x86 ASP.NET Core Runtime from the [official .NET 10 download page](https://dotnet.microsoft.com/download/dotnet/10.0). An x64 runtime alone or the plain .NET runtime without ASP.NET Core is insufficient.

## Installing an Archive

1. Download the matching win-x86 ZIP and SHA-256 checksum from [Releases](https://github.com/AllahPower/SF-Arizona/releases), when available. Untagged `main` builds upload an Actions artifact; they do not create a stable release.
2. Install the required runtime and SAMPFUNCS.
3. Extract the **entire archive** beside `gta_sa.exe` and `samp.dll`:

```text
<GameDir>/
  SF.asi
  nethost.dll
  build-info.json
  SF/
    SF.Runtime.dll
    SF.Abstractions.dll
    SF.Runtime.runtimeconfig.json
    SF.Runtime.deps.json
    ... managed dependencies ...
    debug-web/wwwroot/
```

4. Keep the loader, nethost, managed dependencies and assets together. Preserve existing user data and third-party plugins. Do not overwrite the host's `SF.Abstractions.dll` with an older plugin copy.
5. Start the game, connect to a server and open `/sfs`.

The distribution is framework-dependent: it does not bundle .NET, user data or example plugins. Install external plugins separately under `SF/modules/`; see [External Plugins](External-Plugins).

## Building from Source

Run these commands in PowerShell 7:

```powershell
git clone --branch main https://github.com/AllahPower/SF-Arizona.git
cd SF-Arizona

# Compile the managed Runtime only
dotnet build src/SF.Runtime/SF.Runtime.csproj -c Release

# Verify source boundaries and release routing
./scripts/verify.ps1

# Build Native, Runtime, Abstractions and five examples; publish Runtime
./scripts/build.ps1

# Package the native loader and managed deployment
./scripts/package.ps1
$version = ([xml](Get-Content Version.props -Raw)).Project.PropertyGroup.SFBaseVersion
./scripts/verify.ps1 -Archive "artifacts/releases/SF-Arizona-$version-win-x86.zip"
```

Open `SF-Arizona.sln` in Visual Studio. `dotnet build` alone does not build the native loader or create an installable archive.

| Output | Path |
|---|---|
| Native loader | `artifacts/native/Release/win-x86/SF.asi` |
| Managed deployment | `artifacts/publish/Release/win-x86/SF/` |
| Example plugins | `artifacts/examples/Release/` |
| Archive and checksum | `artifacts/releases/` |

For offline builds, `build.ps1 -RestoreSource` accepts absolute local NuGet-cache paths. Standard CI uses online restore auditing.

## Source Layout

```text
src/
  SF.Abstractions/       # plugin contracts, enums, models, managed bitstreams
  SF.Runtime/
    Bootstrap/          # composition and main-thread dispatch
    Ui/                 # chat, dialogs, keyboard
    Game/               # entities, players, pools, world
    Events/             # typed streams
    Networking/         # managed dispatch, filters, catalogs, parsers
    Modules/            # Hosting, Lifecycle, PluginLoading, BuiltIn
    Storage/            # storage implementations
    Diagnostics/        # logging, DebugWeb and static assets
    Interop/            # native wrappers, offsets, hooks, transport ABI
  SF.Native/            # C++ loader and hostfxr integration
examples/               # plugins referencing only Abstractions
scripts/                # build, package, verification
docs/                   # deployment guidance
artifacts/              # ignored generated output
```

Runtime depends on Abstractions, never the reverse. Folder names do not necessarily equal namespaces; see [Architecture and Compatibility](Architecture-and-Compatibility).

## Verifying Installation

- Inspect `sf_loader.log` for native loader/hostfxr errors.
- Inspect `sf_arz.log` for managed startup and plugin errors.
- Check the version message in chat, `/sfs`, a dialog and plugin load/unload.
- Check the local web debugger at `http://localhost:7777`.

A successful build does not prove native hook or in-game behavior.
