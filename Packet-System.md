# Packet & RPC System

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

All hooks intercept at the RakNet level. Events are queued and dispatched on the main thread.

## Subscribing to RPC

```csharp
RpcSubscription sub = SF.Rpc.Subscribe(ERpcId.Chat, args =>
{
    BitStreamReader reader = args.CreateReader();
    // parse...
});

RpcSubscription outgoing = SF.Rpc.SubscribeOutgoing(ERpcId.Chat, args =>
{
    // parse outgoing RPC
});

await foreach (IncomingRpcArgs args in SF.Rpc.Stream(ERpcId.Chat, cancellationToken))
{
    // process each incoming RPC
}
```

## Subscribing to Standard Packets

```csharp
RpcSubscription sub = SF.Packets.SubscribeIncoming(EPacketId.ArizonaCef, args =>
{
    BitStreamReader reader = args.CreateReader();
    reader.SkipBytes(1);
    int subId = ArizonaPacket.ReadSubId220(ref reader);
});

RpcSubscription outgoing = SF.Packets.SubscribeOutgoing(EPacketId.PlayerSync, args =>
{
    // parse outgoing packet
});
```

## Arizona 220 and 221

Arizona RP uses two custom packet transports:

| Packet ID | Transport | SubId Size |
|---|---|---|
| `EPacketId.ArizonaCef` (220) | Arizona220 | `uint8` |
| `EPacketId.ArizonaCefEx` (221) | Arizona221 | `uint16` |

### Reading raw subId

```csharp
BitStreamReader reader = args.CreateReader();
reader.SkipBytes(1);

int subId220 = ArizonaPacket.ReadSubId220(ref reader);
int subId221 = ArizonaPacket.ReadSubId221(ref reader);
```

### Arizona enums

Arizona-specific enums live here:

- `src/Interop/RakNet/Arizona/Enum/EArizona.cs`
- `src/Interop/RakNet/Arizona/Enum/EArizonaEx.cs`
- `src/Interop/RakNet/Arizona/Enum/EArizonaCoreCustomPacketId.cs`
- `src/Interop/RakNet/Arizona/Enum/EAZVoice.cs`
- `src/Interop/RakNet/Packets/Enum/EPacketId.cs`
- `src/Interop/RakNet/Packets/Enum/ERpcId.cs`

### Arizona parser files

- `src/Interop/RakNet/Arizona/ArizonaPacket.cs`
- `src/Interop/RakNet/Arizona/Models/ArizonaPacket220Models.cs`
- `src/Interop/RakNet/Arizona/Models/ArizonaPacket221Models.cs`
- `src/Interop/RakNet/Arizona/Parsing/ArizonaPacket220CefParsers.cs`
- `src/Interop/RakNet/Arizona/Parsing/ArizonaPacket221Parsers.cs`
- `src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.Arizona.cs`

## AZVoice

AZVoice is not handled like a normal Arizona220 or Arizona221 transport.

There are two incoming paths:

1. Voice data packets
2. Control RPC packets

### Public API

Use `SF.Arizona` for AZVoice subscriptions.

```csharp
using SFSharp;

RpcSubscription control = SF.Arizona.SubscribeIncomingAZVoice(EAZVoice.CreateFullStream, args =>
{
    // args.PacketId == EPacketId.AZVoice
    // args.SubId == (int)EAZVoice.CreateFullStream
});

RpcSubscription incomingVoice = SF.Arizona.SubscribeIncomingAZVoiceData(args =>
{
    BitStreamReader reader = args.CreateReader();
    // raw packet 252 payload
});

RpcSubscription outgoingVoice = SF.Arizona.SubscribeOutgoingAZVoiceData(args =>
{
    BitStreamReader reader = args.CreateReader();
    // outgoing microphone frame
});
```

### Debug module behavior

The web debugger does not use generic `SF.Packets.SubscribeIncoming(EPacketId.AZVoice, ...)` for incoming AZVoice packets.

Instead it subscribes through:

- `SF.Arizona.SubscribeIncomingAZVoice(...)`
- `SF.Arizona.SubscribeIncomingAZVoiceData(...)`
- `SF.Arizona.SubscribeOutgoingAZVoiceData(...)`

This matches the real transport split inside the project.

## BitStreamReader

[Source](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/BitStreamReader.cs)

`BitStreamReader` is a zero-allocation `ref struct` for packet and RPC parsing.

### Common methods

| Method | Reads |
|---|---|
| `ReadBool8()` | 1 byte as boolean |
| `ReadBitBool()` | 1 bit as boolean |
| `ReadUInt8()` | 1 byte |
| `ReadUInt16()` | 2 bytes |
| `ReadUInt32()` | 4 bytes |
| `ReadInt32()` | 4 bytes signed |
| `ReadFloat()` | 4 bytes IEEE 754 |
| `ReadFixedString(int len)` | Fixed-size string |
| `ReadStringUInt8Length()` | `u8 len + data` |
| `ReadStringUInt16Length()` | `u16 len + data` |
| `ReadStringUInt32Length()` | `u32 len + data` |
| `ReadBytes(int count)` | Raw byte span |
| `ReadRemainingBytes()` | Remaining bytes |

## Packet parser catalog

The parser catalog is split by responsibility:

- `src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.cs`
- `src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.Standard.cs`
- `src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.Arizona.cs`
- `src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.AZVoice.cs`

```csharp
if (SF.PacketParsers.TryParseIncoming(args, out PacketParseResult result))
{
    IParsedIncomingPacket packet = (IParsedIncomingPacket)result.Packet!;
    string name = packet.Name;
    string? detail = packet.Detail;
}
```
