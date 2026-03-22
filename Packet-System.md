# Packet & RPC System

## Architecture

```
Incoming RPC:  samp.dll → IncomingRpcPacketHook → main-thread dispatcher → RpcHandlerManager
Outgoing RPC:  samp.dll → OutgoingRpcPacketHook → main-thread dispatcher → OutgoingRpcManager
Incoming Pkt:  RakClient::Receive → IncomingPacketHook → dispatcher → IncomingPacketManager
Outgoing Pkt:  RakClient::Send → OutgoingPacketHook → dispatcher → OutgoingPacketManager
```

All hooks intercept at the RakNet level. Events are batched and dispatched on the main thread.

## Subscribing to RPC

```csharp
// Single RPC handler
RpcSubscription sub = SF.Rpc.Subscribe(ERpcId.Chat, args =>
{
    BitStreamReader reader = args.CreateReader();
    // parse...
});
sub.Dispose(); // unsubscribe

// Outgoing RPC
RpcSubscription sub = SF.Rpc.SubscribeOutgoing(ERpcId.Chat, args => { });

// Async stream
await foreach (var args in SF.Rpc.Stream(ERpcId.Chat, cancellationToken))
{
    // process each incoming RPC
}
```

## Subscribing to Packets

```csharp
// Incoming packet
RpcSubscription sub = SF.Packets.SubscribeIncoming(EPacketId.ArizonaCef, args =>
{
    BitStreamReader reader = args.CreateReader();
    reader.SkipBytes(1); // skip packet ID
    int subId = ArizonaPacket.ReadSubId220(ref reader);
});

// Outgoing packet
RpcSubscription sub = SF.Packets.SubscribeOutgoing(EPacketId.PlayerSync, args => { });

// Async streams
await foreach (var pkt in SF.Packets.StreamIncoming(EPacketId.ArizonaCef, token)) { }
await foreach (var pkt in SF.Packets.StreamOutgoing(EPacketId.PlayerSync, token)) { }
```

## BitStreamReader

[Source](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/BitStreamReader.cs)

Ref struct for zero-allocation bitstream parsing.

### Creating

```csharp
BitStreamReader reader = args.CreateReader();  // from RPC/packet args
```

### Reading Methods

| Method | Reads |
|---|---|
| `ReadBool8()` | 1 byte as boolean |
| `ReadBitBool()` | 1 bit as boolean |
| `ReadUInt8()` | 1 byte |
| `ReadUInt16()` | 2 bytes (little-endian) |
| `ReadUInt32()` | 4 bytes |
| `ReadInt32()` | 4 bytes signed |
| `ReadFloat()` | 4 bytes IEEE 754 |
| `Read<T>()` | `sizeof(T)` bytes as unmanaged struct |
| `ReadFixedString(int len)` | Fixed-length null-terminated string |
| `ReadStringUInt8Length()` | u8 length prefix + string |
| `ReadStringUInt16Length()` | u16 length prefix + string |
| `ReadStringUInt32Length()` | u32 length prefix + string |
| `ReadBytes(int count)` | Raw byte span |
| `ReadRemainingBytes()` | All remaining as byte[] |

### Navigation

| Method | Description |
|---|---|
| `SkipBits(int)` | Advance bit position |
| `SkipBytes(int)` | Advance byte-aligned position |
| `Reset()` | Return to start |

### Properties

| Property | Type | Description |
|---|---|---|
| `RemainingBits` | `int` | Bits left to read |
| `OffsetBits` | `int` | Current bit offset |
| `LengthBits` | `int` | Total length in bits |
| `LengthBytes` | `int` | Total length in bytes |

## Arizona Packets

Arizona RP uses two custom packet transports:

| Packet ID | Transport | SubId Size |
|---|---|---|
| `EPacketId.ArizonaCef` (220) | Arizona220 | `uint8` (0-255) |
| `EPacketId.ArizonaCefEx` (221) | Arizona221 | `uint16` (0-65535) |

### Parsing Arizona Packets

[Packet parser entrypoints](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Arizona/ArizonaPacket.cs)

[Packet 220 models](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Arizona/Models/ArizonaPacket220Models.cs)

[Packet 221 models](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Arizona/Models/ArizonaPacket221Models.cs)

[Packet 220 parsers](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Arizona/Parsing/ArizonaPacket220CefParsers.cs)

[Packet 221 parsers](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Arizona/Parsing/ArizonaPacket221Parsers.cs)

```csharp
BitStreamReader reader = args.CreateReader();
reader.SkipBytes(1); // skip raw packet ID byte

// Read subId based on transport
int subId = ArizonaPacket.ReadSubId220(ref reader);   // for packet 220
int subId = ArizonaPacket.ReadSubId221(ref reader);   // for packet 221

// Known packet IDs are in EArizonaPacketId / EArizonaPacketIdEx
```

### Packet Parser Catalog

[Main catalog](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.cs)

[Arizona registrations](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.Arizona.cs)

[Standard packet registrations](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.Standard.cs)

```csharp
// Try parse incoming packet
if (SF.PacketParsers.TryParseIncoming(args, out PacketParseResult result))
{
    IParsedIncomingPacket packet = (IParsedIncomingPacket)result.Packet!;
    string name = packet.Name;
    string? detail = packet.Detail;
}
```

## Common RPC IDs

See [`ERpcId` enum](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Packets/Enum/ERpcId.cs) for the full list. Common ones:

| RPC | Direction | Description |
|---|---|---|
| `Chat` | Bidirectional | Client→Server: send chat; Server→Client: chat message |
| `ClientMessage` | Server→Client | Server message (colored) |
| `ShowDialog` | Server→Client | Show SA-MP dialog |
| `DestroyObject` | Server→Client | Remove object |
| `SetPlayerPos` | Server→Client | Teleport player |

## Common Packet IDs

See [`EPacketId` enum](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Packets/Enum/EPacketId.cs). Common ones:

| Packet | Description |
|---|---|
| `PlayerSync` | Player on-foot sync |
| `VehicleSync` | Vehicle sync |
| `ArizonaCef` (220) | Arizona custom payload (u8 subId) |
| `ArizonaCefEx` (221) | Arizona extended payload (u16 subId) |

## Packet Enums

Arizona-specific enums were moved into dedicated enum folders:

- `src/Interop/RakNet/Arizona/Enum/EArizonaPacketId.cs`
- `src/Interop/RakNet/Arizona/Enum/EArizonaPacketIdEx.cs`
- `src/Interop/RakNet/Arizona/Enum/EArizonaCoreCustomPacketId.cs`
- `src/Interop/RakNet/Packets/Enum/EPacketId.cs`
- `src/Interop/RakNet/Packets/Enum/ERpcId.cs`
