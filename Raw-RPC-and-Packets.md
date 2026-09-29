# Working with Raw RPC and Packets

> [!NOTE]
> Examples using `SF`, native wrappers and `*Args` target the host Runtime API. External plugins use `Context.SF` and `SF.Abstractions` contracts; method names and types may differ. See [Architecture and Compatibility](Architecture-and-Compatibility) for namespaces and [External Plugins](External-Plugins) for Abstractions-only examples.

## When to use the raw API

Use this layer when:

- a packet or RPC is not described in the parser catalog yet
- you want to read `BitStreamReader` manually
- you need transport details such as `ERpcId`, `EPacketId`, `DataBitLength`, raw payload, or offsets

If a parser already exists and you only need a typed payload, `SF.Events` is usually the better choice.

## Raw RPC API

Source:

- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Networking/SFRpc.cs`

### Subscribe to an incoming RPC by enum

```csharp
using SFSharp.Abstractions.Interop.RakNet;
using SFSharp.Runtime;
using SFSharp.Runtime.Network.RakNet;
using SFSharp.Runtime.Network.RakNet.Arizona;
using SFSharp.Runtime.Network.RakNet.Incoming;
using SFSharp.Runtime.Network.RakNet.Rpc;

using IDisposable sub = SF.Rpc.Subscribe(ERpcId.ShowDialog, args =>
{
    BitStreamReader reader = args.CreateReader();
    ushort dialogId = reader.ReadUInt16();
    DialogStyle style = (DialogStyle)reader.ReadUInt8();
    string title = reader.ReadStringUInt8Length();

    SF.Chat.Add($"dialog={dialogId} title={title}");
});
```

### Subscribe with a parser function

```csharp
using IDisposable sub = SF.Rpc.Bind(
    ERpcId.ShowDialog,
    SampRpc.ParseShowDialog,
    (rpc, raw) =>
    {
        SF.Chat.Add($"dialog={rpc.DialogId} title={rpc.Title}");
    },
    name: "Wiki.ShowDialog");
```

### Stream incoming RPCs

```csharp
await foreach (IncomingRpcPayload payload in SF.Rpc.Stream(ERpcId.ClientMessage, cancellationToken))
{
    ClientMessageRpc rpc = payload.Parse(SampRpc.ParseClientMessage);
    SF.Chat.Add(rpc.Text);
}
```

## Raw packet API

### Subscribe to a standard packet

```csharp
using IDisposable sub = SF.Packets.SubscribeIncoming(EPacketId.PlayerSync, args =>
{
    BitStreamReader reader = args.CreateReader();
    byte packetId = reader.ReadUInt8();
    SF.Chat.Add($"player sync packet={packetId} payloadBits={reader.RemainingBits}");
});
```

### Subscribe to an outgoing packet

Incoming and outgoing sync payloads differ. Do not read incoming onfoot sync as an outgoing raw struct; use the typed parser for its compressed layout.

```csharp
using IDisposable sub = SF.Packets.SubscribeOutgoing(EPacketId.StatsUpdate, args =>
{
    BitStreamReader reader = args.CreateReader();
    byte packetId = reader.ReadUInt8();
    SF.Chat.Add($"outgoing packet={packetId}");
});
```

## Arizona 220 and 221

Arizona has two custom transport channels:

- `EPacketId.ArizonaCef` (`220`) with `u8 subId`
- `EPacketId.ArizonaCefEx` (`221`) with `u16 subId`

### Read subId manually

```csharp
using IDisposable sub = SF.Packets.SubscribeIncoming(EPacketId.ArizonaCef, args =>
{
    BitStreamReader reader = args.CreateReader();
    reader.SkipBytes(1);
    int subId = ArizonaPacket.ReadSubId220(ref reader);

    SF.Chat.Add($"220:{subId}");
});
```

### Use `SF.Arizona`

```csharp
using IDisposable sub220 = SF.Arizona.SubscribeIncoming(EArizona.TranslateObservedTextDrawPosition, args =>
{
    BitStreamReader reader = args.CreateReader();
    ushort textdrawId = reader.ReadUInt16();
    float x = reader.ReadFloat();
    float y = reader.ReadFloat();

    SF.Chat.Add($"220:{args.SubId} td={textdrawId} pos=({x}, {y})");
});
```

## Enum or custom parser

### Enum-only hook

```csharp
using IDisposable sub = SF.Rpc.Subscribe(ERpcId.ServerJoin, args =>
{
    SF.Chat.Add($"ServerJoin bits={args.DataBitLength}");
});
```

### Custom parser

```csharp
static (ushort Id, string Text) ParseMyDialog(IncomingRpcArgs args)
{
    BitStreamReader reader = args.CreateReader();
    ushort id = reader.ReadUInt16();
    reader.ReadUInt8();
    string title = reader.ReadStringUInt8Length();
    reader.ReadStringUInt8Length();
    reader.ReadStringUInt8Length();
    string text = reader.ReadStringUInt16Length();
    return (id, title + " | " + text);
}

using IDisposable sub = SF.Rpc.Bind(
    ERpcId.ShowDialog,
    ParseMyDialog,
    (rpc, _) => SF.Chat.Add($"dialog={rpc.Id} {rpc.Text}"),
    name: "Wiki.CustomDialog");
```

## Sending and emulating traffic

Reading is half the story - to *send* or to *inject* traffic use [`SF.Network`](Networking). It exposes `SendPacket` / `SendRpc` over the real `CRakClientInterface`, and `SimulateIncomingPacket` / `SimulateIncomingRpc` which push synthetic frames into RakPeer's receive queue the way `rakhook::emul_packet` and `emul_rpc` do. Synthetic traffic travels through the full native pipeline and is observed by every filter, parser and subscriber.

```csharp
SF.Network.SimulateIncomingRpc(ERpcId.ClientMessage, static (ref BitStreamWriter w) =>
{
    w.WriteUInt32(0xFFAAAAAAu);
    w.WriteStringUInt32Length("test");
});
```

## Cancelling traffic with filters

`SF.Rpc` and `SF.Packets` expose copy-on-write filter registries that run on the hook thread - returning `true` cancels the frame before it reaches the main-thread dispatcher:

```csharp
using IDisposable f = SF.Rpc.RegisterIncomingFilter(ERpcId.ClientMessage,
    (nint payload, int bitLength) => IsSpam(payload, bitLength));

using IDisposable global = SF.Packets.RegisterOutgoingFilter((id, ptr, bits) =>
    id == (int)EPacketId.PlayerSync && ShouldSuppressSync(ptr, bits));
```

Keep filters allocation-free; heavy work belongs in a regular subscription.

## Why use the raw API

Pros:

- full control over the bitstream
- works for unknown packets
- easy to inspect payload size and offsets
- good for reverse engineering

Cons:

- more boilerplate
- you maintain the parser yourself
- easier to make a parsing mistake
