# Architecture and Compatibility / Архитектура и совместимость

This wiki follows the maintained [main branch](https://github.com/AllahPower/SF-Arizona/tree/main), not a fixed project version. The current version is defined in [Version.props](https://github.com/AllahPower/SF-Arizona/blob/main/Version.props).

Wiki описывает актуальную ветку `main`, без привязки к номеру релиза. Старая NativeAOT-реализация находится в [legacy/master-outdated](https://github.com/AllahPower/SF-Arizona/tree/legacy/master-outdated).

## Runtime and dependency boundaries

- `SF.Native` is a native win-x86 loader. It hosts `SF.Runtime.dll` through hostfxr.
- Runtime is framework-dependent .NET 10 managed code, not a single-file NativeAOT distribution.
- Players need **ASP.NET Core Runtime .NET 10 x86**. The archive does not include .NET.
- `SF.Runtime` references `SF.Abstractions`; Abstractions has no project reference to Runtime.
- External plugins reference only Abstractions and use `IModuleContext.SF`.
- Built-in modules can use `SFSharp.Runtime.SF`, `SFModuleBase` and native-facing Runtime wrappers.
- Managed routing, filters, catalogs, parsers and packet models belong in `src/SF.Runtime/Networking/`. Native wrappers, hooks and ABI adapters belong in `Interop/`.
- This is a modular layered runtime, not complete assembly-enforced Clean Architecture. Do not introduce empty Domain/Application projects merely for naming.

Внешний плагин - обычная managed DLL с `ISFModule` и `[SFModule]`. Пересобирать Runtime для его установки не нужно. `SFModuleBase` и статический `SF` находятся в Runtime и не являются зависимостями Abstractions-only плагина.

## Namespaces

Folder names and namespace names are not always identical. In particular, the Runtime `Networking/` folder uses **`SFSharp.Runtime.Network`**, and both managed bitstream types for plugins live in the **`.BitStream`** namespace.

| Types / responsibility | Namespace |
|---|---|
| `ISF`, `ISFEvents`, `SFColor`, `SFColors` | `SFSharp.Abstractions` |
| Chat, dialogs, keyboard, camera contracts and UI models | `SFSharp.Abstractions.Ui` |
| Player, vehicle and pool contracts / snapshots | `SFSharp.Abstractions.Game` |
| RPC, packets, network contracts, frames and filter delegates | `SFSharp.Abstractions.Network` |
| Arizona chat and packet contracts | `SFSharp.Abstractions.Arizona` |
| `ISFModule`, `IModuleContext`, `IModuleTelemetry`, descriptors, attributes | `SFSharp.Abstractions.Modules` |
| Lifecycle enums and snapshots | `SFSharp.Abstractions.Modules.Lifecycle` |
| Config and storage contracts | `SFSharp.Abstractions.Storage` |
| Packet and RPC parser contracts | `SFSharp.Abstractions.Parsing` |
| Packet IDs, RPC IDs, Arizona enums, RakNet priority / reliability | `SFSharp.Abstractions.Interop.RakNet` |
| Plugin `BitStreamReader` / `BitStreamWriter` | `SFSharp.Abstractions.Interop.RakNet.BitStream` |
| `SF` proxy, `SFHost`, `SFPaths` | `SFSharp.Runtime` |
| Chat, dialogs, keyboard | `SFSharp.Runtime.Ui` |
| Players, entities, pools, world | `SFSharp.Runtime.Game.Players`, `.Entities`, `.Pools`, `.World` |
| Network facades | `SFSharp.Runtime.Network` |
| Native bitstreams and RakNet services | `SFSharp.Runtime.Network.RakNet` and subnamespaces |
| Parsed RPC models | `SFSharp.Runtime.Network.RakNet.Rpc` |
| Packet models / catalogs | `SFSharp.Runtime.Network.RakNet.Packets` |
| Arizona models / parsers | `SFSharp.Runtime.Network.RakNet.Arizona` |
| Typed event implementations | `SFSharp.Runtime.Events` |
| Module hosting, lifecycle, plugin loading, storage implementations | `SFSharp.Runtime.Modules` |
| Main-thread bootstrap | `SFSharp.Runtime.Bootstrap` |
| Logging | `SFSharp.Runtime.Diagnostics` |
| `DebugModule` and bootstrap `Program` | `SFSharp.Runtime.Modules` |
| Native wrappers, Win32, hooks, offsets | `SFSharp.Runtime.Interop.*` |

Do not keep the old `using SFSharp;`. Import the namespace that owns each type. Runtime examples can use the repository's [GlobalUsings.cs](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/GlobalUsings.cs) as reference; an external plugin must not import that Runtime surface.

## Public plugin API versus Runtime examples

| Runtime example | External plugin |
|---|---|
| Static `SF.Chat`, `SF.Network` | `Context.SF.Chat`, `Context.SF.Network` |
| `SFModuleBase`, protected hooks | `ISFModule`, public lifecycle methods |
| `SF.Rpc.Subscribe(ERpcId, ...)` with native `IncomingRpcArgs` | `Context.SF.Rpc.SubscribeIncoming((int)ERpcId, ...)` with copied `IncomingRpcFrame` |
| Native `*Args.CreateReader()` | Copied frame `Data` / bit window and managed Abstractions reader |
| Enum-based raw async streams | Plugin-facing int-id streams yielding copied `*Frame` records |
| Runtime builder delegate for `SendRpc` / `SendPacket` | Build with the Abstractions writer, pass `AsSpan()` and `BitLength` |
| `StreamLocalChatEntries` / `StreamServerChatEntries` | `StreamEntries` / `StreamServerEntries` |
| `SF.Modules.Storage` mutable host settings | `Context.SF.Modules` public module catalog |

Frames expose `ReadOnlyMemory<byte>`. RPC frames include a bit offset: preserve both `DataBitOffset` and `DataBitLength` when reading them.

The Abstractions reader stores a pointer. When reading managed frame data, pin its buffer with `fixed` for the **entire** reader lifetime; do not retain the reader or pointer across an `await`. The host-only reader also supports SA-MP's native Huffman string compressor; it is not part of the managed plugin reader.

Existing typed payload models such as `ClientMessageRpc` and `IncomingOnfootPacket` still live in Runtime. Generic `ISFEvents` does not make every Runtime payload type available to an Abstractions-only plugin. Use public raw frames or payload types supplied through an explicitly available shared contract.

## Threading, encoding and ownership

- Native game actions, network sends and emulation require the main game thread. From background work, await `Context.SwitchToMainThreadAsync()` first.
- Filter callbacks run synchronously on the RakNet hook thread. Return `true` to drop traffic; keep callbacks fast and do not retain their spans.
- Register subscriptions and commands with `Context.RegisterDisposable` / `RegisterChatCommand`. Honour cancellation and release callbacks, timers and background tasks on stop.
- Stopping a module and unloading its DLL are different operations. Collectible plugin contexts cannot unload while external code still retains plugin delegates, tasks or types.
- Bitstream string helpers default to Windows-1251. CEF InjectCode JS uses explicit UTF-8 bytes, not those default string helpers.
- Rebuild old plugins after namespace changes. A DLL compiled against `SFSharp.ISFModule` cannot resolve the current `SFSharp.Abstractions.Modules.ISFModule`; assembly resolution does not rename CLR types. Do not overwrite the host's Abstractions assembly.

## Versioning and release rules

`Version.props` owns the base version. Numeric assembly/file versions are derived from it; commit count alone does not require a version bump.

- Tags `vX.Y.Z` create stable releases; suffixed tags create prereleases.
- The numeric tag version must match `Version.props`.
- Untagged `main` pushes build and verify an archive but do not publish a stable release.
- `experiment/jit-runtime` pushes publish unique preview prereleases; previews never become latest.
- Automatic NuGet publication is not configured.

See [Installation](Installation), [Установка](Установка) and [External Plugins](External-Plugins).
