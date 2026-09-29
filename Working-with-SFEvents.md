# Working with SFEvents

> [!NOTE]
> Examples using `SF`, native wrappers and `*Args` target the host Runtime API. External plugins use `Context.SF` and `SF.Abstractions` contracts; method names and types may differ. See [Architecture and Compatibility](Architecture-and-Compatibility) for namespaces and [External Plugins](External-Plugins) for Abstractions-only examples.

## When to use `SF.Events`

Use this layer when a parser already exists and you want a typed payload instead of manual `BitStreamReader` code.

It is a good default for gameplay modules because it:

- removes manual payload parsing
- supports callbacks and async streams
- shares one upstream bind per parsed type
- integrates cleanly with `ModuleContext`

## Main source files

- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Events/SFEvents.cs`
- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Events/SFEvents.ParsedRpc.cs`
- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Events/SFEvents.ParsedPackets.cs`
- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Modules/Hosting/ModuleContextEventExtensions.cs`
- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Networking/SFRpcParsers.cs`
- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Networking/SFPacketParsers.cs`

## Subscribe to RPC

```csharp
using IDisposable sub = SF.Events.OnIncomingRpc<ShowDialogRpc>(rpc =>
{
    SF.Chat.Add($"dialog={rpc.DialogId} title={rpc.Title}");
});
```

### Important detail

The RPC parser catalog usually registers wrapper types such as `IncomingRpc<TPayload>` and `OutgoingRpc<TPayload>`, but `SF.Events` can unwrap those wrappers for you.

Both forms work:

```csharp
SF.Events.OnIncomingRpc<ShowDialogRpc>(handler);
SF.Events.OnIncomingRpc<IncomingRpc<ShowDialogRpc>>(handler);
```

In most modules you should prefer the payload type.

## Subscribe to packets

```csharp
using IDisposable sub = SF.Events.OnIncomingPacket<IncomingOnfootPacket>(packet =>
{
    SF.Chat.Add($"player={packet.PlayerId} pos={packet.Data.Position}");
});
```

The same applies to Arizona subpackets. If a parser returns `IncomingSubPacket<TPayload>`, `SF.Events` can expose either the wrapper or the payload.

## Async stream

```csharp
await foreach (ClientMessageRpc rpc in SF.Events.StreamIncomingRpc<ClientMessageRpc>(cancellationToken))
{
    SF.Chat.Add(rpc.Text);
}
```

```csharp
await foreach (IncomingOnfootPacket packet in SF.Events.StreamIncomingPacket<IncomingOnfootPacket>(cancellationToken))
{
    // packet.Data
}
```

## ModuleContext sugar

There are extension methods for modules:

```csharp
using IDisposable dialogSub = Context.RegisterIncomingRpc<ShowDialogRpc>(rpc =>
{
    SF.Chat.Add($"dialog={rpc.DialogId} title={rpc.Title}");
});

using IDisposable weatherSub = Context.RegisterIncomingRpc<SetWeatherRpc>(rpc =>
{
    SF.Chat.Add($"weather={rpc.WeatherId}");
});

using IDisposable packetSub = Context.RegisterIncomingPacket<IncomingOnfootPacket>(packet =>
{
    SF.Chat.Add($"onfoot from={packet.PlayerId}");
});
```

Available helpers:

- `Context.RegisterIncomingRpc<T>()`
- `Context.RegisterOutgoingRpc<T>()`
- `Context.RegisterIncomingPacket<T>()`
- `Context.RegisterOutgoingPacket<T>()`

## SF.Events vs raw API

### `SF.Events`

Pros:

- less code
- no manual parsing for known payloads
- typed API surface
- very good fit for feature modules
- subscriptions dispose normally through `IDisposable`

Cons:

- depends on the parser catalog
- if the packet is unknown, you still need raw parsing first
- raw transport inspection is less direct

### Raw API

Pros:

- full payload access
- better for unknown packets
- better for reverse engineering and transport-level debugging

Cons:

- more boilerplate
- easier to make parsing mistakes

## Side by side example

### Raw RPC

```csharp
using IDisposable sub = SF.Rpc.Subscribe(ERpcId.ShowDialog, args =>
{
    ShowDialogRpc rpc = SampRpc.ParseShowDialog(args);
    SF.Chat.Add(rpc.Title);
});
```

### `SF.Events`

```csharp
using IDisposable sub = SF.Events.OnIncomingRpc<ShowDialogRpc>(rpc =>
{
    SF.Chat.Add(rpc.Title);
});
```

The second form is usually the right default once a parser exists.
