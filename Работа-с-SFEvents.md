# Работа с SFEvents

> [!NOTE]
> Примеры с `SF`, нативными обёртками и `*Args` используют host API Runtime. Для внешнего плагина используйте `Context.SF` и контракты `SF.Abstractions`; методы и типы могут отличаться. Актуальные namespace и границы API: [архитектура и совместимость](Architecture-and-Compatibility). Примеры без зависимости от Runtime: [внешние плагины](External-Plugins).

## Когда использовать `SF.Events`

Этот слой нужен, когда parser уже существует и ты хочешь работать с типом, а не с `BitStreamReader`.

Он особенно удобен для модулей, потому что:

- убирает ручной разбор payload
- поддерживает подписки и async stream
- использует общий upstream bind на тип, а не отдельный hook на каждый модуль
- удобно подключается через `ModuleContext`

## Основные файлы

- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Events/SFEvents.cs`
- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Events/SFEvents.ParsedRpc.cs`
- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Events/SFEvents.ParsedPackets.cs`
- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Modules/Hosting/ModuleContextEventExtensions.cs`
- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Networking/SFRpcParsers.cs`
- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Networking/SFPacketParsers.cs`

## Подписка на RPC

```csharp
using IDisposable sub = SF.Events.OnIncomingRpc<ShowDialogRpc>(rpc =>
{
    SF.Chat.Add($"dialog={rpc.DialogId} title={rpc.Title}");
});
```

### Важный момент

В parser catalog RPC обычно регистрируются как wrapper `IncomingRpc<TPayload>` и `OutgoingRpc<TPayload>`, но `SF.Events` умеет принимать и сам payload.

То есть оба варианта валидны:

```csharp
SF.Events.OnIncomingRpc<ShowDialogRpc>(handler);
SF.Events.OnIncomingRpc<IncomingRpc<ShowDialogRpc>>(handler);
```

На практике почти всегда стоит использовать именно payload-тип.

## Подписка на пакеты

```csharp
using IDisposable sub = SF.Events.OnIncomingPacket<IncomingOnfootPacket>(packet =>
{
    SF.Chat.Add($"player={packet.PlayerId} pos={packet.Data.Position}");
});
```

Для Arizona subpacket API работает так же. Если parser возвращает `IncomingSubPacket<TPayload>`, `SF.Events` может отдать и wrapper, и сам payload.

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

## Подключение через `ModuleContext`

Для модулей есть sugar extension methods:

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

Доступные расширения:

- `Context.RegisterIncomingRpc<T>()`
- `Context.RegisterOutgoingRpc<T>()`
- `Context.RegisterIncomingPacket<T>()`
- `Context.RegisterOutgoingPacket<T>()`

## Чем `SF.Events` отличается от raw API

### `SF.Events`

Плюсы:

- короче код
- меньше ручного парсинга
- единый типизированный surface
- удобно для модулей
- подписки нормально снимаются через `IDisposable`

Минусы:

- зависит от parser catalog
- если пакет ещё не описан, сначала нужно добавить parser
- для reverse engineering raw path обычно удобнее

### Raw API

Плюсы:

- полный доступ к payload и bitstream
- легко анализировать неизвестные пакеты
- удобно для сетевого дебага

Минусы:

- больше шаблонного кода
- больше шанс ошибиться в разборе

## Как выбирать

Используй `SF.Events`, если:

- тип уже есть в `SampRpc`, packet models или Arizona models
- ты пишешь прикладной модуль
- тебе не нужен transport-level доступ

Используй raw API, если:

- parser ещё не существует
- ты исследуешь новый пакет
- тебе нужны `DataBitLength`, `SubId`, offset, ручное чтение полей

## Пример разницы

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

Во втором варианте меньше шума и меньше шансов ошибиться.
