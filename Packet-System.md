# Packet & RPC System

## What to use

The framework exposes two layers:

- Raw API via `SF.Rpc`, `SF.Packets`, `SF.Arizona`
- Typed API via `SF.Events`

Use the raw API when you need manual bitstream parsing, unsupported packets, or transport-level behavior.

Use `SF.Events` when a parser already exists and you want a typed payload instead of working with `BitStreamReader` directly.

## Architecture

```text
Incoming RPC:  samp.dll -> IncomingRpcPacketHook -> main-thread dispatcher -> RpcHandlerManager
Outgoing RPC:  samp.dll -> OutgoingRpcPacketHook -> main-thread dispatcher -> OutgoingRpcManager
Incoming Pkt:  RakClient::Receive -> IncomingPacketHook -> main-thread dispatcher -> IncomingPacketManager
Outgoing Pkt:  RakClient::Send -> OutgoingPacketHook -> main-thread dispatcher -> OutgoingPacketManager

AZVoice incoming voice:    AZVoice.asi -> IncomingAZVoicePacketHook -> main-thread dispatcher -> IncomingAZVoiceDataManager
AZVoice incoming control:  AZVoice.asi -> IncomingAZVoiceRpcHook -> main-thread dispatcher -> IncomingAZVoiceControlManager
AZVoice outgoing voice:    RakClient::Send -> OutgoingPacketHook -> main-thread dispatcher -> OutgoingPacketManager
```

All network callbacks are queued first and then executed on the main thread.

Filters (`SF.Rpc.RegisterIncomingFilter`, `SF.Packets.RegisterOutgoingFilter`, …) run synchronously on the hook thread and can cancel a frame before it is queued for the dispatcher.

Outbound helpers and synthetic-incoming injection live on [`SF.Network`](Networking), which builds on `CRakClientInterface::Send` / `RPC` and on `AllocPacket` + `WriteLock`/`WriteUnlock` for rakhook-style emulation.

## Pages

- [Networking (SF.Network)](Networking)
- [Working with raw RPC and packets](Raw-RPC-and-Packets)
- [Working with SFEvents](Working-with-SFEvents)
- [Arizona Custom Packets](Arizona-Custom-Packets)
- [AZVoice](AZVoice)

## Main enums and catalogs

- `src/Interop/RakNet/Packets/Enum/EPacketId.cs`
- `src/Interop/RakNet/Rpc/ERpcId.cs`
- `src/Interop/RakNet/Arizona/Enum/EArizona.cs`
- `src/Interop/RakNet/Arizona/Enum/EArizonaEx.cs`
- `src/Interop/RakNet/Arizona/Enum/EAZVoice.cs`
- `src/Interop/RakNet/Rpc/Parsing/RpcParserCatalog.cs`
- `src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.cs`

## Useful source files

- `src/SF/Networking/SFRpc.cs`
- `src/SF/Networking/SFRpcParsers.cs`
- `src/SF/Networking/SFPacketParsers.cs`
- `src/SF/Events/SFEvents.cs`
- `src/SF/Events/SFEvents.ParsedRpc.cs`
- `src/SF/Events/SFEvents.ParsedPackets.cs`
- `src/Modules/Core/ModuleContextEventExtensions.cs`
