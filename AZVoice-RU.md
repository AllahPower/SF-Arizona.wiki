# AZVoice

> [!NOTE]
> Примеры с `SF`, нативными обёртками и `*Args` используют host API Runtime. Для внешнего плагина используйте `Context.SF` и контракты `SF.Abstractions`; методы и типы могут отличаться. Актуальные namespace и границы API: [архитектура и совместимость](Architecture-and-Compatibility). Примеры без зависимости от Runtime: [внешние плагины](External-Plugins).

## Что такое AZVoice

`EPacketId.AZVoice` это пакет `252`.

Внутри проекта AZVoice разделён на два независимых входящих потока:

1. Control packets с ID из `EAZVoice`
2. Voice data packets с raw audio payload

Это важно. Входящие voice-пакеты и входящие control-пакеты идут не по одному и тому же пути подписки.

## Runtime flow

```text
Входящий control packet:
AZVoice.asi -> IncomingAZVoiceRpcHook -> диспетчер основного потока -> IncomingAZVoiceControlManager -> SF.Arizona.SubscribeIncomingAZVoice(...)

Входящий voice packet:
AZVoice.asi -> IncomingAZVoicePacketHook -> диспетчер основного потока -> IncomingAZVoiceDataManager -> SF.Arizona.SubscribeIncomingAZVoiceData(...)

Исходящий voice packet:
RakClient::Send -> OutgoingPacketHook -> OutgoingPacketManager -> SF.Arizona.SubscribeOutgoingAZVoiceData(...)
```

## Публичный API

### Control packets

```csharp
using SFSharp.Abstractions.Interop.RakNet;
using SFSharp.Runtime;
using SFSharp.Runtime.Network.RakNet;

using IDisposable sub = SF.Arizona.SubscribeIncomingAZVoice(EAZVoice.CreateFullStream, args =>
{
    BitStreamReader reader = args.CreateReader();
    // reader начинается с payload пакета
});
```

### Raw входящие voice frames

```csharp
using IDisposable sub = SF.Arizona.SubscribeIncomingAZVoiceData(args =>
{
    BitStreamReader reader = args.CreateReader();
    // raw payload пакета 252
});
```

### Raw исходящие voice frames

```csharp
using IDisposable sub = SF.Arizona.SubscribeOutgoingAZVoiceData(args =>
{
    BitStreamReader reader = args.CreateReader();
    // исходящий микрофонный payload
});
```

## Как это использует веб-дебаггер

Веб-дебаггер подписывается на AZVoice отдельно от обычных packet subscriptions.

Он не использует generic incoming routing для `EPacketId.AZVoice`.

Вместо этого он использует:

- `SF.Arizona.SubscribeIncomingAZVoice(...)`
- `SF.Arizona.SubscribeIncomingAZVoiceData(...)`
- `SF.Arizona.SubscribeOutgoingAZVoiceData(...)`

## Важные файлы исходников

- `src/SF.Runtime/Networking/SFArizonaPackets.cs`
- `src/SF.Runtime/Networking/RakNet/Arizona/AZVoice/AZVoiceTransport.cs`
- `src/SF.Runtime/Networking/RakNet/Arizona/AZVoice/Incoming/IncomingAZVoiceControlManager.cs`
- `src/SF.Runtime/Networking/RakNet/Arizona/AZVoice/Incoming/IncomingAZVoiceDataManager.cs`
- `src/SF.Runtime/Interop/RakNet/Hooks/AZVoice/IncomingAZVoicePacketHook.cs`
- `src/SF.Runtime/Interop/RakNet/Hooks/AZVoice/IncomingAZVoiceRpcHook.cs`
- `src/SF.Runtime/Diagnostics/DebugWeb/DebugModule.cs`
- `src/SF.Abstractions/Interop/RakNet/Arizona/Enum/EAZVoice.cs`

## Когда использовать `SF.Packets`

`SF.Packets` подходит для generic подписок на RakNet пакеты.

Не используйте generic `SF.Packets.SubscribeIncoming(EPacketId.AZVoice, ...)`, если вам нужны AZVoice control packets или раздельная обработка входящего голоса. Для этого используйте `SF.Arizona`.
