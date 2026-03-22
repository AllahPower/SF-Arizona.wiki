# Система пакетов и RPC

## Архитектура

```
Входящие RPC:  samp.dll → IncomingRpcPacketHook → диспетчер основного потока → RpcHandlerManager
Исходящие RPC: samp.dll → OutgoingRpcPacketHook → диспетчер основного потока → OutgoingRpcManager
Входящие пкт:  RakClient::Receive → IncomingPacketHook → диспетчер → IncomingPacketManager
Исходящие пкт: RakClient::Send → OutgoingPacketHook → диспетчер → OutgoingPacketManager
```

Все хуки перехватывают на уровне RakNet. События группируются и диспетчеризуются на основном потоке.

## Подписка на RPC

```csharp
// Обработчик одного RPC
RpcSubscription sub = SF.Rpc.Subscribe(ERpcId.Chat, args =>
{
    BitStreamReader reader = args.CreateReader();
    // парсинг...
});
sub.Dispose(); // отписка

// Исходящие RPC
RpcSubscription sub = SF.Rpc.SubscribeOutgoing(ERpcId.Chat, args => { });

// Асинхронный поток
await foreach (var args in SF.Rpc.Stream(ERpcId.Chat, cancellationToken))
{
    // обработка каждого входящего RPC
}
```

## Подписка на пакеты

```csharp
// Входящий пакет
RpcSubscription sub = SF.Packets.SubscribeIncoming(EPacketId.ArizonaCef, args =>
{
    BitStreamReader reader = args.CreateReader();
    reader.SkipBytes(1); // пропустить ID пакета
    int subId = ArizonaPacket.ReadSubId220(ref reader);
});

// Исходящий пакет
RpcSubscription sub = SF.Packets.SubscribeOutgoing(EPacketId.PlayerSync, args => { });

// Асинхронные потоки
await foreach (var pkt in SF.Packets.StreamIncoming(EPacketId.ArizonaCef, token)) { }
await foreach (var pkt in SF.Packets.StreamOutgoing(EPacketId.PlayerSync, token)) { }
```

## BitStreamReader

[Исходный код](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/BitStreamReader.cs)

Ref struct для парсинга битовых потоков без аллокаций.

### Создание

```csharp
BitStreamReader reader = args.CreateReader();  // из аргументов RPC/пакета
```

### Методы чтения

| Метод | Читает |
|---|---|
| `ReadBool8()` | 1 байт как boolean |
| `ReadBitBool()` | 1 бит как boolean |
| `ReadUInt8()` | 1 байт |
| `ReadUInt16()` | 2 байта (little-endian) |
| `ReadUInt32()` | 4 байта |
| `ReadInt32()` | 4 байта со знаком |
| `ReadFloat()` | 4 байта IEEE 754 |
| `Read<T>()` | `sizeof(T)` байт как unmanaged struct |
| `ReadFixedString(int len)` | Строка фиксированной длины с null-терминатором |
| `ReadStringUInt8Length()` | Строка с u8 префиксом длины |
| `ReadStringUInt16Length()` | Строка с u16 префиксом длины |
| `ReadStringUInt32Length()` | Строка с u32 префиксом длины |
| `ReadBytes(int count)` | Сырой массив байт |
| `ReadRemainingBytes()` | Все оставшиеся байты |

### Навигация

| Метод | Описание |
|---|---|
| `SkipBits(int)` | Переместить позицию вперед на биты |
| `SkipBytes(int)` | Переместить позицию вперед на байты |
| `Reset()` | Вернуться в начало |

### Свойства

| Свойство | Тип | Описание |
|---|---|---|
| `RemainingBits` | `int` | Осталось бит для чтения |
| `OffsetBits` | `int` | Текущее смещение в битах |
| `LengthBits` | `int` | Общая длина в битах |
| `LengthBytes` | `int` | Общая длина в байтах |

## Arizona-пакеты

Arizona RP использует два кастомных транспорта пакетов:

| Packet ID | Транспорт | Размер SubId |
|---|---|---|
| `EPacketId.ArizonaCef` (220) | Arizona220 | `uint8` (0-255) |
| `EPacketId.ArizonaCefEx` (221) | Arizona221 | `uint16` (0-65535) |

### Парсинг Arizona-пакетов

[Точка входа парсеров](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Arizona/ArizonaPacket.cs)

[Модели пакета 220](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Arizona/Models/ArizonaPacket220Models.cs)

[Модели пакета 221](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Arizona/Models/ArizonaPacket221Models.cs)

[Парсеры пакета 220](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Arizona/Parsing/ArizonaPacket220CefParsers.cs)

[Парсеры пакета 221](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Arizona/Parsing/ArizonaPacket221Parsers.cs)

```csharp
BitStreamReader reader = args.CreateReader();
reader.SkipBytes(1); // пропустить сырой байт ID пакета

// Чтение subId в зависимости от транспорта
int subId = ArizonaPacket.ReadSubId220(ref reader);   // для пакета 220
int subId = ArizonaPacket.ReadSubId221(ref reader);   // для пакета 221

// Известные ID пакетов в перечислениях EArizonaPacketId / EArizonaPacketIdEx
```

### Каталог парсеров пакетов

[Основной каталог](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.cs)

[Регистрация Arizona-парсеров](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.Arizona.cs)

[Регистрация обычных пакетов](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.Standard.cs)

```csharp
// Попытка парсинга входящего пакета
if (SF.PacketParsers.TryParseIncoming(args, out PacketParseResult result))
{
    IParsedIncomingPacket packet = (IParsedIncomingPacket)result.Packet!;
    string name = packet.Name;
    string? detail = packet.Detail;
}
```

## Часто используемые RPC ID

См. [перечисление `ERpcId`](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Packets/Enum/ERpcId.cs). Основные:

| RPC | Направление | Описание |
|---|---|---|
| `Chat` | Двунаправленный | Клиент→Сервер: отправка; Сервер→Клиент: сообщение чата |
| `ClientMessage` | Сервер→Клиент | Серверное сообщение (цветное) |
| `ShowDialog` | Сервер→Клиент | Показать SA-MP диалог |
| `DestroyObject` | Сервер→Клиент | Удалить объект |
| `SetPlayerPos` | Сервер→Клиент | Телепортировать игрока |

## Часто используемые Packet ID

См. [перечисление `EPacketId`](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/Packets/Enum/EPacketId.cs). Основные:

| Пакет | Описание |
|---|---|
| `PlayerSync` | Синхронизация игрока пешком |
| `VehicleSync` | Синхронизация транспорта |
| `ArizonaCef` (220) | Кастомный Arizona payload (u8 subId) |
| `ArizonaCefEx` (221) | Расширенный Arizona payload (u16 subId) |

## Enum-файлы

Arizona-специфичные перечисления вынесены в отдельные папки:

- `src/Interop/RakNet/Arizona/Enum/EArizonaPacketId.cs`
- `src/Interop/RakNet/Arizona/Enum/EArizonaPacketIdEx.cs`
- `src/Interop/RakNet/Arizona/Enum/EArizonaCoreCustomPacketId.cs`
- `src/Interop/RakNet/Packets/Enum/EPacketId.cs`
- `src/Interop/RakNet/Packets/Enum/ERpcId.cs`
