# Система пакетов и RPC

## Архитектура

```text
Входящие RPC:  samp.dll -> IncomingRpcPacketHook -> диспетчер основного потока -> RpcHandlerManager
Исходящие RPC: samp.dll -> OutgoingRpcPacketHook -> диспетчер основного потока -> OutgoingRpcManager
Входящие пакеты: RakClient::Receive -> IncomingPacketHook -> диспетчер основного потока -> IncomingPacketManager
Исходящие пакеты: RakClient::Send -> OutgoingPacketHook -> диспетчер основного потока -> OutgoingPacketManager

AZVoice входящий voice:   AZVoice.asi -> IncomingAZVoicePacketHook -> диспетчер основного потока -> IncomingAZVoiceDataManager
AZVoice входящий control: AZVoice.asi -> IncomingAZVoiceRpcHook -> диспетчер основного потока -> IncomingAZVoiceControlManager
AZVoice исходящий voice:  RakClient::Send -> OutgoingPacketHook -> диспетчер основного потока -> OutgoingPacketManager
```

Все хуки работают на уровне RakNet. События ставятся в очередь и обрабатываются на основном потоке.

## Подписка на RPC

```csharp
RpcSubscription sub = SF.Rpc.Subscribe(ERpcId.Chat, args =>
{
    BitStreamReader reader = args.CreateReader();
    // парсинг...
});

RpcSubscription outgoing = SF.Rpc.SubscribeOutgoing(ERpcId.Chat, args =>
{
    // парсинг исходящего RPC
});

await foreach (IncomingRpcArgs args in SF.Rpc.Stream(ERpcId.Chat, cancellationToken))
{
    // обработка входящих RPC
}
```

## Подписка на обычные пакеты

```csharp
RpcSubscription sub = SF.Packets.SubscribeIncoming(EPacketId.ArizonaCef, args =>
{
    BitStreamReader reader = args.CreateReader();
    reader.SkipBytes(1);
    int subId = ArizonaPacket.ReadSubId220(ref reader);
});

RpcSubscription outgoing = SF.Packets.SubscribeOutgoing(EPacketId.PlayerSync, args =>
{
    // парсинг исходящего пакета
});
```

## Arizona 220 и 221

Arizona RP использует два кастомных packet transport:

| Packet ID | Транспорт | Размер SubId |
|---|---|---|
| `EPacketId.ArizonaCef` (220) | Arizona220 | `uint8` |
| `EPacketId.ArizonaCefEx` (221) | Arizona221 | `uint16` |

### Чтение raw subId

```csharp
BitStreamReader reader = args.CreateReader();
reader.SkipBytes(1);

int subId220 = ArizonaPacket.ReadSubId220(ref reader);
int subId221 = ArizonaPacket.ReadSubId221(ref reader);
```

### Arizona enum

Актуальные enum лежат здесь:

- `src/Interop/RakNet/Arizona/Enum/EArizona.cs`
- `src/Interop/RakNet/Arizona/Enum/EArizonaEx.cs`
- `src/Interop/RakNet/Arizona/Enum/EArizonaCoreCustomPacketId.cs`
- `src/Interop/RakNet/Arizona/Enum/EAZVoice.cs`
- `src/Interop/RakNet/Packets/Enum/EPacketId.cs`
- `src/Interop/RakNet/Packets/Enum/ERpcId.cs`

### Arizona parser files

- `src/Interop/RakNet/Arizona/ArizonaPacket.cs`
- `src/Interop/RakNet/Arizona/Models/ArizonaPacket220Models.cs`
- `src/Interop/RakNet/Arizona/Models/ArizonaPacket221Models.cs`
- `src/Interop/RakNet/Arizona/Parsing/ArizonaPacket220CefParsers.cs`
- `src/Interop/RakNet/Arizona/Parsing/ArizonaPacket221Parsers.cs`
- `src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.Arizona.cs`

## AZVoice

AZVoice не обрабатывается как обычный Arizona220 или Arizona221 transport.

У него есть два входящих потока:

1. Voice data packets
2. Control RPC packets

### Публичный API

Для работы с AZVoice используйте `SF.Arizona`.

```csharp
using SFSharp;

RpcSubscription control = SF.Arizona.SubscribeIncomingAZVoice(EAZVoice.CreateFullStream, args =>
{
    // args.PacketId == EPacketId.AZVoice
    // args.SubId == (int)EAZVoice.CreateFullStream
});

RpcSubscription incomingVoice = SF.Arizona.SubscribeIncomingAZVoiceData(args =>
{
    BitStreamReader reader = args.CreateReader();
    // raw payload packet 252
});

RpcSubscription outgoingVoice = SF.Arizona.SubscribeOutgoingAZVoiceData(args =>
{
    BitStreamReader reader = args.CreateReader();
    // исходящий микрофонный frame
});
```

### Как подписывается веб-дебаггер

Веб-дебаггер не использует `SF.Packets.SubscribeIncoming(EPacketId.AZVoice, ...)` для входящих AZVoice пакетов.

Вместо этого он подписывается через:

- `SF.Arizona.SubscribeIncomingAZVoice(...)`
- `SF.Arizona.SubscribeIncomingAZVoiceData(...)`
- `SF.Arizona.SubscribeOutgoingAZVoiceData(...)`

Это соответствует реальному разделению transport path внутри проекта.

## BitStreamReader

[Исходный код](https://github.com/AllahPower/SF-Arizona/blob/master/src/Interop/RakNet/BitStreamReader.cs)

`BitStreamReader` это zero-allocation `ref struct` для парсинга пакетов и RPC.

### Основные методы

| Метод | Читает |
|---|---|
| `ReadBool8()` | 1 байт как boolean |
| `ReadBitBool()` | 1 бит как boolean |
| `ReadUInt8()` | 1 байт |
| `ReadUInt16()` | 2 байта |
| `ReadUInt32()` | 4 байта |
| `ReadInt32()` | 4 байта со знаком |
| `ReadFloat()` | 4 байта IEEE 754 |
| `ReadFixedString(int len)` | Строка фиксированной длины |
| `ReadStringUInt8Length()` | `u8 len + data` |
| `ReadStringUInt16Length()` | `u16 len + data` |
| `ReadStringUInt32Length()` | `u32 len + data` |
| `ReadBytes(int count)` | Сырые байты |
| `ReadRemainingBytes()` | Все оставшиеся байты |

## Каталог парсеров пакетов

Каталог парсеров теперь разделён по зонам ответственности:

- `src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.cs`
- `src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.Standard.cs`
- `src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.Arizona.cs`
- `src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.AZVoice.cs`

```csharp
if (SF.PacketParsers.TryParseIncoming(args, out PacketParseResult result))
{
    IParsedIncomingPacket packet = (IParsedIncomingPacket)result.Packet!;
    string name = packet.Name;
    string? detail = packet.Detail;
}
```
