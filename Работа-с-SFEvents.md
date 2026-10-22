`Context.SF.Samp.Events` даёт подписки по типу разобранного payload. Это удобнее raw bytes, если стандартная модель уже есть в SF.Protocol. Тип должен происходить из той же host-shared сборки: собственная копия одинакового класса с тем же именем не станет тем же .NET Type.

## Callback

```csharp
using SFSharp.Protocol.Rpc;

Context.RegisterDisposable(Context.SF.Samp.Events.OnIncomingRpc<ClientMessageRpc>(message =>
{
    Context.IncrementCounter("chat.server-lines");
    Context.SetDetail("chat.last", message.Text);
}));
```

Не выводите каждую полученную строку обратно в тот же поток чата без проверки источника: можно создать цикл через локальные наблюдения. Для мониторинга всех локально добавленных строк есть Chat.StreamEntries; для серверных строк - StreamServerEntries.

## Поток сообщений

```csharp
await foreach (ClientMessageRpc message in
    Context.SF.Samp.Events.StreamIncomingRpc<ClientMessageRpc>(cancellationToken))
{
    Context.IncrementCounter("chat.server-lines");
}
```

Доступны четыре направления: IncomingRpc, OutgoingRpc, IncomingPacket, OutgoingPacket - в callback и stream форме. Регистрация thread-safe; обработчики доставляются на главный поток. Тяжёлые расчёты всё равно нужно вынести из callback, передав worker только owned managed-данные.

Парсер может не распознать сообщение. Typed API не является полным raw-recorder и не должен подменять неудачный разбор вымышленной моделью. Для неизвестного ID или анализа повреждённого payload используйте raw frame и TryParse.

## Жизненный цикл

Callback-регистрацию передавайте RegisterDisposable. Для await foreach используйте токен текущего запуска; окончание перечисления удаляет его consumer. Не оставляйте фоновые перечисления без ownership. Weak type keys защищают пустой cache от удержания типов плагина, но не освобождают активного подписчика.

Native `Samp.Actions.RemotePlayers.OnSyncProcessed` сообщает о декодированных структурах самого клиента, а не о той же wire-модели Events. Выбор между ними зависит от того, исследуете ли вы сеть или обработку состояния клиентом.

Источники: [ISFEvents](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/ISFEvents.cs), [RPC модели](https://github.com/AllahPower/SF-Arizona/tree/main/src/SF.Protocol/Rpc), [SFEventChannel](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Events/SFEventChannel.cs), [тесты channels](https://github.com/AllahPower/SF-Arizona/blob/main/tests/SF.Network.Tests/EventChannelTests.cs).
