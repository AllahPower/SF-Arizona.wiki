Raw API нужен, когда важно сохранить байты, разобрать неизвестный тип или работать с точным битовым окном. Подключение SF.Protocol необязательно, если используются только frames из Abstractions.

## Подписка

```csharp
using SFSharp.Abstractions.Network;

Context.RegisterDisposable(Context.SF.Samp.Packets.SubscribeIncoming(207, frame =>
{
    Context.IncrementCounter("packets.onfoot.raw");
    Context.SetDetail("last.bits", frame.DataBitLength.ToString());
}));
```

Frame Data - ReadOnlyMemory, отделённая от native-пакета копия. Она не становится недействительной после callback. Не путайте её с ReadOnlySpan, передаваемым фильтру: тот ограничен временем вызова. Самостоятельное удержание большого количества frame продолжает удерживать их byte buffers.

Для входящего RPC:

```csharp
Context.RegisterDisposable(Context.SF.Samp.Rpc.SubscribeIncoming(93, frame =>
{
    int startBit = frame.DataBitOffset;
    int payloadBits = frame.DataBitLength;
    Context.SetDetail("rpc.window", $"{startBit}+{payloadBits}");
}));
```

Не делайте `Data.Slice(DataBitOffset / 8)`, если offset не выровнен по байту. Это потеряет начальные биты. Передавайте reader точные offset и длину либо используйте штатный parser.

## Streams

Packets и Rpc имеют StreamIncoming/StreamOutgoing по числовому ID. Передавайте токен запуска и завершайте перечисление при stop. Длительная обработка одного сообщения может накапливать очередь: stream сам по себе не является системой гарантированной записи на диск с backpressure.

Подписка Incoming(207) выбирает исходный wire ID 207. Она не получает внутренний 207, завёрнутый в Timestamp(40). Если нужны оба варианта, подпишитесь на оба ID и разбирайте timestamp явно.

## Синхронные фильтры

```csharp
Context.RegisterDisposable(Context.SF.Samp.Packets.RegisterIncomingFilter(
    static (packetId, data, bitLength) => false));
```

Этот пример ничего не отменяет. Возврат true блокирует дальнейшую обработку соответствующего пакета. Есть перегрузки для конкретного ID и catch-all, для входа/выхода, пакетов/RPC.

Filter вызывается на native hook thread. В нём нельзя await, блокирующие locks, файловый лог или игровой UI. Не вызывайте регистрацию ресурсов и переход на главный поток с ожиданием. Span нельзя удержать после возврата. Решение должно опираться на уже подготовленное быстро читаемое состояние.

## Отправка

`SendPacket` принимает полный пакет. `SendRpc` принимает ID отдельно и точное число бит payload. Если строите строку вручную, учитывайте кодировку и формат length-prefix, а не число UTF-16 символов в .NET. Для этого предусмотрен [BitStreamWriter](BitStream).

Исходящий observer сообщает о клиентском вызове, но не заменяет ответ сервера. `SimulateIncoming*` - локальная инъекция в тестовых целях, а не способ отправить входящий пакет другому игроку.

Источники: [frames](https://github.com/AllahPower/SF-Arizona/tree/main/src/SF.Abstractions/Network), [filter delegates](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Network/SFNetworkFilters.cs), [ISFRpc](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Network/ISFRpc.cs), [ISFNetwork](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Network/ISFNetwork.cs), [memory tests](https://github.com/AllahPower/SF-Arizona/blob/main/tests/SF.Network.Tests/PacketMemoryTests.cs).
