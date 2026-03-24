# AZVoice

## What AZVoice is

`EPacketId.AZVoice` is packet `252`.

Inside the project, AZVoice is split into two independent incoming flows:

1. Control packets with `EAZVoice` IDs
2. Voice data packets with raw audio payload

This split is important. Incoming voice packets and incoming control packets do not use the same subscription path.

## Runtime flow

```text
Incoming control packet:
AZVoice.asi -> IncomingAZVoiceRpcHook -> main-thread dispatcher -> IncomingAZVoiceControlManager -> SF.Arizona.SubscribeIncomingAZVoice(...)

Incoming voice packet:
AZVoice.asi -> IncomingAZVoicePacketHook -> main-thread dispatcher -> IncomingAZVoiceDataManager -> SF.Arizona.SubscribeIncomingAZVoiceData(...)

Outgoing voice packet:
RakClient::Send -> OutgoingPacketHook -> OutgoingPacketManager -> SF.Arizona.SubscribeOutgoingAZVoiceData(...)
```

## Public API

### Control packets

```csharp
using SFSharp;

RpcSubscription sub = SF.Arizona.SubscribeIncomingAZVoice(EAZVoice.CreateFullStream, args =>
{
    BitStreamReader reader = args.CreateReader();
    // reader starts at packet payload
});
```

### Raw incoming voice frames

```csharp
RpcSubscription sub = SF.Arizona.SubscribeIncomingAZVoiceData(args =>
{
    BitStreamReader reader = args.CreateReader();
    // raw packet 252 voice payload
});
```

### Raw outgoing voice frames

```csharp
RpcSubscription sub = SF.Arizona.SubscribeOutgoingAZVoiceData(args =>
{
    BitStreamReader reader = args.CreateReader();
    // outgoing microphone payload
});
```

## Notes about the debugger

The web debugger subscribes to AZVoice separately from normal packet subscriptions.

It does not rely on generic incoming packet routing for `EPacketId.AZVoice`.

Instead it uses:

- `SF.Arizona.SubscribeIncomingAZVoice(...)`
- `SF.Arizona.SubscribeIncomingAZVoiceData(...)`
- `SF.Arizona.SubscribeOutgoingAZVoiceData(...)`

## Relevant source files

- `src/SF/SFArizonaPackets.cs`
- `src/Interop/RakNet/Arizona/AZVoice/AZVoiceTransport.cs`
- `src/Interop/RakNet/Arizona/AZVoice/Incoming/IncomingAZVoiceControlManager.cs`
- `src/Interop/RakNet/Arizona/AZVoice/Incoming/IncomingAZVoiceDataManager.cs`
- `src/Interop/RakNet/Hooks/AZVoice/IncomingAZVoicePacketHook.cs`
- `src/Interop/RakNet/Hooks/AZVoice/IncomingAZVoiceRpcHook.cs`
- `src/Modules/DebugWeb/DebugModule.cs`
- `src/Interop/RakNet/Arizona/Enum/EAZVoice.cs`

## When to use `SF.Packets`

Use `SF.Packets` for generic RakNet packet subscriptions.

Do not use generic incoming `SF.Packets.SubscribeIncoming(EPacketId.AZVoice, ...)` when you need AZVoice control packets or split incoming voice handling. Use `SF.Arizona` instead.
