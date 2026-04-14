# Writing Modules

## Minimal Module

```csharp
using Microsoft.Extensions.Logging;
using SFSharp;

[SFModule("my-module", "MyModule", Description = "Does something useful", Order = 100)]
public sealed class MyModule : SFModuleBase
{
    protected override async Task ExecuteAsync(CancellationToken cancellationToken)
    {
        Log.LogInformation("started");

        while (!cancellationToken.IsCancellationRequested)
        {
            using (ModuleLoopScope _ = Context.TrackLoop("tick"))
            {
                Context.Heartbeat("running");
                // Your work here
            }

            await Task.Yield();
        }
    }
}
```

Register in [`Program.cs`](https://github.com/AllahPower/SF-Arizona/blob/master/src/Modules/Program.cs):

```csharp
container.RegisterModule<MyModule>();
```

## Loop Pattern

> **Important:** Always place `await Task.Yield()` outside the `using` block. `ModuleLoopScope` measures synchronous work only.

```csharp
while (!cancellationToken.IsCancellationRequested)
{
    using (ModuleLoopScope _ = Context.TrackLoop("poll"))
    {
        // synchronous work
    }

    await Task.Yield();
}
```

## Chat Commands

```csharp
protected override async Task ExecuteAsync(CancellationToken cancellationToken)
{
    using IDisposable cmd = Context.RegisterChatCommand("mycmd", OnCommand);

    while (!cancellationToken.IsCancellationRequested)
    {
        await Task.Yield();
    }
}

private void OnCommand(string? args)
{
    SF.Chat.Add($"You said: {args ?? "(nothing)"}");
}
```

## RPC and Packet Subscription

```csharp
protected override async Task ExecuteAsync(CancellationToken cancellationToken)
{
    using IDisposable rpcSub = Context.RegisterDisposable(
        SF.Rpc.Subscribe(ERpcId.Chat, OnChatRpc));

    using IDisposable packetSub = Context.RegisterDisposable(
        SF.Packets.SubscribeIncoming(EPacketId.ArizonaCef, OnArizonaPacket));

    using IDisposable azVoiceControlSub = Context.RegisterDisposable(
        SF.Arizona.SubscribeIncomingAZVoice(EAZVoice.CreateFullStream, OnAzVoiceControl));

    using IDisposable azVoiceDataSub = Context.RegisterDisposable(
        SF.Arizona.SubscribeIncomingAZVoiceData(OnAzVoiceData));

    while (!cancellationToken.IsCancellationRequested)
    {
        await Task.Yield();
    }
}

private void OnChatRpc(IncomingRpcArgs args)
{
    BitStreamReader reader = args.CreateReader();
}

private void OnArizonaPacket(IncomingPacketArgs args)
{
    BitStreamReader reader = args.CreateReader();
    reader.SkipBytes(1);
    int subId = ArizonaPacket.ReadSubId220(ref reader);
}

private void OnAzVoiceControl(IncomingArizonaPacketArgs args)
{
    BitStreamReader reader = args.CreateReader();
}

private void OnAzVoiceData(IncomingPacketArgs args)
{
    BitStreamReader reader = args.CreateReader();
}
```

## Async Streams

```csharp
await foreach (IncomingRpcArgs args in SF.Rpc.Stream(ERpcId.Chat, cancellationToken))
{
    // handle chat RPC
}

await foreach (IncomingPacketArgs pkt in SF.Packets.StreamIncoming(EPacketId.PlayerSync, cancellationToken))
{
    // handle raw packet
}

await foreach (IncomingArizonaPacketArgs pkt in SF.Arizona.StreamIncomingAZVoice(EAZVoice.CreateFullStream, cancellationToken))
{
    // handle AZVoice control packet
}

await foreach (IncomingPacketArgs pkt in SF.Arizona.StreamIncomingAZVoiceData(cancellationToken))
{
    // handle raw incoming voice frame
}
```

## Dialogs

```csharp
SFDialogButton result = await SF.Dialog.ShowMessage("Title", "Body text");

var listResult = await SF.Dialog.ShowList(
    "Title",
    new[] { "Item 1\tValue 1", "Item 2\tValue 2" },
    "Header Col1\tHeader Col2"
);

var inputResult = await SF.Dialog.ShowInput("Title", "Enter value:");
```

## Counters and Details

```csharp
Context.IncrementCounter("requests.total");
Context.IncrementCounter("bytes.received", byteCount);

Context.SetDetail("status", "processing");
Context.SetDetail("target", playerId.ToString());
Context.SetDetail("status", null);
```

## File I/O

Use the storage handles on `Context` instead of raw `File.*` calls. See [Module Storage](Module-Storage) for the full reference.

```csharp
// user-writable data: <MyDocuments>\GTA San Andreas User Files\SF\<moduleId>\
Context.UserData.WriteAllText("state.json", json);

// assets next to gta_sa.exe: <GameDir>\SF\<moduleId>\
byte[] blob = Context.Assets.ReadAllBytes("preset.bin");

// typed JSON config (requires a source-generated JsonTypeInfo for AOT)
MyConfig cfg = Context.Config.Load(MyConfigContext.Default.MyConfig, static () => new MyConfig());
Context.Config.Save(MyConfigContext.Default.MyConfig, cfg);
```
