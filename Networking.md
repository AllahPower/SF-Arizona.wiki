# Networking (SF.Network)

> [!NOTE]
> Examples using `SF`, native wrappers and `*Args` target the host Runtime API. External plugins use `Context.SF` and `SF.Abstractions` contracts; method names and types may differ. See [Architecture and Compatibility](Architecture-and-Compatibility) for namespaces and [External Plugins](External-Plugins) for Abstractions-only examples.

`SF.Network` is the managed RakNet façade. It lets modules send packets and RPCs through the real client and inject synthetic incoming traffic into the receive pipeline the same way `rakhook::emul_packet` / `emul_rpc` does.

[Source](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Networking/SFNetwork.cs)

## Sending packets

```csharp
// packetBytes must contain a complete valid wire packet, including its id.
bool sent = SF.Network.SendPacket(packetBytes);
```

Overloads accept either a `BitStreamBuildAction` delegate or a raw `ReadOnlySpan<byte>`. The packet ID must be the first byte of the payload. Default priority/reliability matches the most common RakNet usage (`High` / `ReliableOrdered`).

```csharp
SF.Network.SendPacket(packetBytes, RakNetPacketPriority.Immediate, RakNetPacketReliability.Reliable);
```

## Sending RPCs

```csharp
SF.Network.SendRpc(ERpcId.ServerCommand, static (ref BitStreamWriter w) =>
{
    w.WriteStringUInt32Length("/help");
});
```

Overloads:

| Signature | Purpose |
|---|---|
| `SendRpc(ERpcId, BitStreamBuildAction, ...)` | Build payload via writer |
| `SendRpc(ERpcId, ReadOnlySpan<byte>, int bits, ...)` | Raw payload + explicit bit length |
| `SendRpc(ERpcId, ...)` | Empty-payload RPC |
| `SendRpc(int rpcId, ...)` | Same as above with a numeric id (unmapped RPCs) |

The `shiftTimestamp` flag maps to RakNet's timestamp-relative header and is off by default.

## Emulating incoming packets

Synthetic packets are allocated through SA-MP's `AllocPacket`, written into the RakPeer producer queue via `WriteLock`/`WriteUnlock`, and picked up by the next `RakClient::Receive` iteration. They travel through the full native pipeline (vorbisFile.dll, core.asi, etc.) and fire every hook and subscriber as if the server had sent them.

```csharp
bool ok = SF.Network.SimulateIncomingPacket(static (ref BitStreamWriter w) =>
{
    byte[] code = System.Text.Encoding.UTF8.GetBytes("alert('hello');");
    w.WriteUInt8((byte)EPacketId.ArizonaCef);
    w.WriteUInt8((byte)EArizona.InjectCode);
    w.WriteUInt32(0); // browserId
    w.WriteUInt16(checked((ushort)code.Length));
    w.WriteUInt8(0); // encodedFlag
    w.WriteBytes(code);
    w.WriteUInt32(0); // requestId
});
```

Emulation only works after the client has received at least one real RPC - the hook needs the server's `PlayerID` and `RakPeer` pointer. `SimulateIncomingPacket` returns `false` if either is unavailable or if the AllocPacket/WriteLock resolution failed.

## Emulating incoming RPCs

`SimulateIncomingRpc` wraps the payload in the canonical `ID_RPC` frame (`[20][id][compressed bit length][payload]`) and routes it through the same packet-queue path, so the synthetic RPC goes through `HandleRpcPacket` and is observed by all filters, parsers and subscribers.

```csharp
SF.Network.SimulateIncomingRpc(ERpcId.ClientMessage, static (ref BitStreamWriter w) =>
{
    w.WriteUInt32(0xFFAAAAAAu);                 // color
    w.WriteStringUInt32Length("Synthetic message");
});
```

Overloads mirror `SendRpc`: builder, raw span + bit length, and parameterless for empty-payload RPCs. Both numeric `int` and typed `ERpcId` ids are accepted.

## Filters

`SF.Rpc` and `SF.Packets` expose copy-on-write filter registries that run on the hook thread and let you cancel traffic before it reaches the main-thread dispatcher. Filters return `true` to cancel.

```csharp
using IDisposable f = SF.Rpc.RegisterIncomingFilter(
    ERpcId.ClientMessage,
    (nint payload, int bitLength) =>
    {
        // drop chat spam before SF.Events / subscribers see it
        return ContainsBlockedTerm(payload, bitLength);
    });
```

Global filters (no explicit id) receive the transport id as the first argument, letting a single handler inspect every RPC or packet stream.

| API | Purpose |
|---|---|
| `SF.Rpc.RegisterIncomingFilter` | Cancel incoming RPCs |
| `SF.Rpc.RegisterOutgoingFilter` | Cancel outgoing RPCs (before `RakClient::RPC`) |
| `SF.Packets.RegisterIncomingFilter` | Cancel incoming raw packets |
| `SF.Packets.RegisterOutgoingFilter` | Cancel outgoing raw packets |

Filters execute synchronously on the RakNet thread - keep them allocation-free and quick. Heavy work belongs in a regular subscription.

## BitStreamWriter

The Runtime builder uses `SFSharp.Runtime.Network.RakNet.BitStreamWriter`. External plugins use `SFSharp.Abstractions.Interop.RakNet.BitStream.BitStreamWriter` and pass `writer.AsSpan()` to `Context.SF.Network`: `ISFNetwork` has no builder overloads. Strings default to Windows-1251; `InjectCode` JS is explicitly encoded as UTF-8 and written with `WriteBytes`.

The writer is a `ref struct` aligned with the RakNet bitstream format used by SA-MP. It grows its backing array on demand and supports bit-level and byte-aligned writes.

| Method | Notes |
|---|---|
| `WriteBitBool` | Single bit |
| `WriteUInt8` / `WriteUInt16` / `WriteInt16` / `WriteUInt32` / `WriteInt32` / `WriteFloat` | Little-endian, bit-packed |
| `Write<T>` | Generic unmanaged write (raw memory copy) |
| `WriteBytes(ReadOnlySpan<byte>)` | Raw byte run |
| `WriteFixedString(string, byteLength)` | Windows-1251 encoded, fixed buffer |
| `WriteStringUInt8Length` / `WriteStringUInt16Length` / `WriteStringUInt32Length` | Length-prefixed strings |
| `WriteCompressedUInt32` | RakNet `WriteCompressed<unsigned int>` - matches the ID_RPC bit-length prefix |

`BitLength` and `ByteLength` expose the current writer size, `AsSpan()` returns the written portion, `ToArray()` copies it out.

## Pitfalls

- Emulation requires an active RakNet session; guard on `SF.Network.SimulateIncomingPacket(...)` returning `true`.
- Packet IDs must be encoded as the first byte of the payload - `SendPacket` does not add them for you.
- Outgoing RPCs participate in the framework's own `OutgoingRpcPacketHook`, which means your own filters and subscribers see them.
- `SimulateIncomingRpc` fires through `HandleRpcPacket`, so filters you register with `SF.Rpc.RegisterIncomingFilter` will observe (and can cancel) synthetic RPCs too.
