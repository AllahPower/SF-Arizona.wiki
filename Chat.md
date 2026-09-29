# Chat (SF.Chat & SF.ArizonaChat)

> [!NOTE]
> `SF.Chat` is the host Runtime API. External plugins use `Context.SF.Chat` with `StreamEntries` and `StreamServerEntries`. `GetHistory`, `AddDirect` and `StreamLocalChatEntries` are not members of `ISFChat`. `ChatEntry` and `ServerChatEntry` are in `SFSharp.Abstractions.Ui`.

[SFChat source](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Ui/SFChat.cs) · [SFArizonaChat source](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Ui/SFArizonaChat.cs)

## Writing to chat

```csharp
SF.Chat.Add("Hello from my module");
SF.Chat.Add(SFColors.Cyan.Apply("Coloured message"));
SF.Chat.Add("Prefixed line", textColor: 0xFFAAAAAA, prefix: "[MyMod]", prefixColor: 0xFF00FFFF);
```

`Add` calls `CChat.AddEntry` with `EntryType.Debug`, preserving the prefix and ARGB colors. `AddDirect` and `GetHistory` are obsolete host-only compatibility APIs; prefer the regular add and stream methods.

## Sending as the local player

```csharp
SF.Chat.Send("/me waves");
```

Equivalent to submitting text through the in-game chat input. Commands prefixed with `/` go through the same routing SA-MP itself uses.

## Chat history snapshot

```csharp
NativeChatEntry[] history = SF.Chat.GetHistory();
NativeChatEntry[] last20 = SF.Chat.GetHistory(count: 20);
```

Returns entries from the native ring buffer (`SampOffsets.CChat.EntryCount` == full buffer). Each entry exposes `Text`, `Prefix`, `TextColor`, `PrefixColor`, `Type`.

## Registering chat commands

Prefer `Context.RegisterChatCommand` inside a module - it attaches telemetry and auto-disposes on module stop. The lower-level `SF.Chat.RegisterChatCommand` is available outside of a module context:

```csharp
using IDisposable cmd = SF.Chat.RegisterChatCommand("mycmd", args =>
{
    SF.Chat.Add($"args = {args ?? "(none)"}");
});
```

The callback receives the argument string (everything after `/mycmd `) or `null` for no arguments.

## Streaming chat entries

```csharp
await foreach (ChatEntry entry in SF.Chat.StreamChatEntries(token))
{
    // server-originated chat entries, without the ServerChatEntry wrapper
}

await foreach (ChatEntry entry in SF.Chat.StreamLocalChatEntries(token))
{
    // only entries that SF modules (or the local client) produced
}

await foreach (ServerChatEntry entry in SF.Chat.StreamServerChatEntries(token))
{
    // entries originated from server RPCs - with the source ERpcId attached
}
```

`ServerChatEntry.Kind` distinguishes `ClientMessage` and `Chat`. Use it when you need to react to chat coming from a specific RPC channel rather than the merged chat window.

## Arizona chat rooms (SF.ArizonaChat)

Arizona exposes per-category chat rooms (global, district, faction, etc.) over packet 220 sub-ids. `SF.ArizonaChat` manages a persistent registry of user-defined rooms and writes to them.

```csharp
if (SF.ArizonaChat.IsAvailable)
{
    SF.ArizonaChat.CreateRoom(
        roomId: 42,
        name: "MyChannel",
        colorArgb: SFColors.Mint,
        icon: "",
        visible: true);

    SF.ArizonaChat.WriteToRoom(42, "hello from SF", SFColors.Mint);
}
```

| Method | Purpose |
|---|---|
| `CreateRoom(id, name, argb, icon, visible)` | Register (or replace) a user room |
| `RemoveRoom(id)` | Remove a previously registered room |
| `WriteToRoom(id, text, argb)` | Append a line to the native Arizona chat panel |
| `GetUserRooms()` | Snapshot of all rooms the framework registered |
| `IsUserRoom(id)` | True if a room id belongs to SF (safe to remove/update) |

Room registration is persistent across game states - SF re-applies it when Arizona chat reloads.
