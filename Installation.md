SF runs inside the 32-bit GTA SA process. Install **ASP.NET Core Runtime .NET 10 x86**. An x64 SDK or runtime alone is insufficient. A ready-made release does not require Visual Studio, Node.js, Python or the source checkout.

## Install the host

Use GTA San Andreas 1.0 US and a recognized SA-MP R1, R3-1 or R5-1 binary. Unknown fingerprints are rejected before native SA-MP hooks are installed; see [client profiles](SA-MP-клиенты). Arizona RP and SAMPFUNCS are optional integrations, not prerequisites. Your game installation also needs ASI loading.

Extract the [release archive](https://github.com/AllahPower/SF-Arizona/releases) beside `gta_sa.exe`:

```text
SF.asi
nethost.dll
SF/
  SF.Runtime.dll
  SF.Abstractions.dll
  SF.Protocol.dll
  SF.Runtime.runtimeconfig.json
  SF.Runtime.deps.json
  ... supplied runtime dependencies ...
```

Keep the dependency set together. Check the adjacent `.sha256` against `Get-FileHash`; `build-info.json` records the build version and source commit. The runtime creates a missing `SF/modules` directory during plugin discovery.

## Install plugins

Place each complete plugin folder under `SF/modules/<folder>/`, with `manifest.json` beside its entry assembly. `module.json` is obsolete. Do not install add-on libraries directly in `SF/` or overwrite host contracts with a plugin's copies. Shared APIs stay beside their exporting plugin and require explicit manifest dependencies. The core archive does not install all examples.

DebugWeb has its own archive and [instructions](DebugWeb). Its built frontend is local; Node.js is a build-time dependency only.

## Check and update

Read `sf_loader.log` and `sf_arz.log` beside the executable. `/sfd` reports build identity; `/sfs` manages modules. Stop the game before replacing the host or resident shared APIs. Preserve user settings. Rebuild plugins after a breaking contract change: editing the manifest alone cannot fix a missing interface implementation.

See [troubleshooting](Диагностика), [INSTALL.md](https://github.com/AllahPower/SF-Arizona/blob/main/INSTALL.md) and the actual [packaging script](https://github.com/AllahPower/SF-Arizona/blob/main/scripts/package.ps1).
