# Работа с сырыми RPC и пакетами

> [!NOTE]
> Примеры с `SF`, нативными обёртками и `*Args` используют host API Runtime. Для внешнего плагина используйте `Context.SF` и контракты `SF.Abstractions`; методы и типы могут отличаться. Актуальные namespace и границы API: [архитектура и совместимость](Architecture-and-Compatibility). Примеры без зависимости от Runtime: [внешние плагины](External-Plugins).

## Когда использовать raw API

Этот слой нужен в трёх случаях:

- пакет или RPC ещё не описан в parser catalog
- нужно читать `BitStreamReader` вручную
- нужен доступ к transport-деталям: `ERpcId`, `EPacketId`, `DataBitLength`, raw payload и offset

Если parser уже есть и нужен просто типизированный payload, обычно удобнее использовать `SF.Events`.

## Raw RPC API

Исходник:

- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Networking/SFRpc.cs`

### Подписка на входящий RPC по enum

```csharp
using SFSharp.Abstractions.Interop.RakNet;
using SFSharp.Runtime;
using SFSharp.Runtime.Network.RakNet;
using SFSharp.Runtime.Network.RakNet.Arizona;
using SFSharp.Runtime.Network.RakNet.Incoming;
using SFSharp.Runtime.Network.RakNet.Rpc;

using IDisposable sub = SF.Rpc.Subscribe(ERpcId.ShowDialog, args =>
{
    BitStreamReader reader = args.CreateReader();
    ushort dialogId = reader.ReadUInt16();
    DialogStyle style = (DialogStyle)reader.ReadUInt8();
    string title = reader.ReadStringUInt8Length();

    SF.Chat.Add($"dialog={dialogId} title={title}");
});
```

### Подписка с parser-функцией

```csharp
using IDisposable sub = SF.Rpc.Bind(
    ERpcId.ShowDialog,
    SampRpc.ParseShowDialog,
    (rpc, raw) =>
    {
        SF.Chat.Add($"dialog={rpc.DialogId} title={rpc.Title}");
    },
    name: "Wiki.ShowDialog");
```

### Стрим входящего RPC

```csharp
await foreach (IncomingRpcPayload payload in SF.Rpc.Stream(ERpcId.ClientMessage, cancellationToken))
{
    ClientMessageRpc rpc = payload.Parse(SampRpc.ParseClientMessage);
    SF.Chat.Add(rpc.Text);
}
```

## Raw packet API

Исходники:

- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Networking/SFPacketParsers.cs`
- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Interop/RakNet/BitStreamReader.cs`

### Подписка на обычный пакет

```csharp
using IDisposable sub = SF.Packets.SubscribeIncoming(EPacketId.PlayerSync, args =>
{
    BitStreamReader reader = args.CreateReader();
    byte packetId = reader.ReadUInt8();
    SF.Chat.Add($"player sync packet={packetId} payloadBits={reader.RemainingBits}");
});
```

### Подписка на исходящий пакет

Входящая и исходящая синхронизация имеют разные payload. Не читайте входящий onfoot как исходящую raw-структуру: используйте типизированный парсер сжатого формата.

```csharp
using IDisposable sub = SF.Packets.SubscribeOutgoing(EPacketId.StatsUpdate, args =>
{
    BitStreamReader reader = args.CreateReader();
    byte packetId = reader.ReadUInt8();
    SF.Chat.Add($"outgoing packet={packetId}");
});
```

## Arizona transport 220 и 221

Для Arizona есть отдельные transport path.

- `EPacketId.ArizonaCef` (`220`) использует `u8 subId`
- `EPacketId.ArizonaCefEx` (`221`) использует `u16 subId`

### Чтение subId вручную

```csharp
using IDisposable sub = SF.Packets.SubscribeIncoming(EPacketId.ArizonaCef, args =>
{
    BitStreamReader reader = args.CreateReader();
    reader.SkipBytes(1);
    int subId = ArizonaPacket.ReadSubId220(ref reader);

    SF.Chat.Add($"220:{subId}");
});
```

### Работа через `SF.Arizona`

Если нужен уже разделённый transport с готовым `SubId`, удобнее использовать `SF.Arizona`:

```csharp
using IDisposable sub220 = SF.Arizona.SubscribeIncoming(EArizona.TranslateObservedTextDrawPosition, args =>
{
    BitStreamReader reader = args.CreateReader();
    ushort textdrawId = reader.ReadUInt16();
    float x = reader.ReadFloat();
    float y = reader.ReadFloat();

    SF.Chat.Add($"220:{args.SubId} td={textdrawId} pos=({x}, {y})");
});
```

## Enum или свой parser

Оба варианта нормальные. Выбор зависит от ситуации.

### Вариант 1. Работа по enum

Подходит, если нужно просто поймать transport event:

```csharp
using IDisposable sub = SF.Rpc.Subscribe(ERpcId.ServerJoin, args =>
{
    SF.Chat.Add($"ServerJoin bits={args.DataBitLength}");
});
```

### Вариант 2. Свой parser

Подходит, если нужен свой формат или тестовый парсинг:

```csharp
static (ushort Id, string Text) ParseMyDialog(IncomingRpcArgs args)
{
    BitStreamReader reader = args.CreateReader();
    ushort id = reader.ReadUInt16();
    reader.ReadUInt8();
    string title = reader.ReadStringUInt8Length();
    reader.ReadStringUInt8Length();
    reader.ReadStringUInt8Length();
    string text = reader.ReadStringUInt16Length();
    return (id, title + " | " + text);
}

using IDisposable sub = SF.Rpc.Bind(
    ERpcId.ShowDialog,
    ParseMyDialog,
    (rpc, _) => SF.Chat.Add($"dialog={rpc.Id} {rpc.Text}"),
    name: "Wiki.CustomDialog");
```

## Отправка и эмуляция трафика

Чтение - половина задачи. Чтобы *отправлять* или *внедрять* трафик используйте [`SF.Network`](Сеть). Он даёт `SendPacket` / `SendRpc` поверх реального `CRakClientInterface`, а также `SimulateIncomingPacket` / `SimulateIncomingRpc`, которые кладут синтетические пакеты в receive-очередь RakPeer - так же как `rakhook::emul_packet` и `emul_rpc`. Синтетический трафик проходит весь нативный пайплайн и его видят все фильтры, парсеры и подписчики.

```csharp
SF.Network.SimulateIncomingRpc(ERpcId.ClientMessage, static (ref BitStreamWriter w) =>
{
    w.WriteUInt32(0xFFAAAAAAu);
    w.WriteStringUInt32Length("test");
});
```

## Отмена трафика фильтрами

`SF.Rpc` и `SF.Packets` содержат copy-on-write реестры фильтров на hook-потоке. Возврат `true` отменяет кадр до main-thread dispatcher:

```csharp
using IDisposable f = SF.Rpc.RegisterIncomingFilter(ERpcId.ClientMessage,
    (nint payload, int bitLength) => IsSpam(payload, bitLength));

using IDisposable global = SF.Packets.RegisterOutgoingFilter((id, ptr, bits) =>
    id == (int)EPacketId.PlayerSync && ShouldSuppressSync(ptr, bits));
```

Фильтры не должны аллоцировать; тяжёлую логику выносите в обычную подписку.

## Что даёт raw API

Плюсы:

- полный контроль над битовым потоком
- можно ловить ещё не описанные пакеты
- легко проверять длину и смещение payload
- подходит для reverse engineering

Минусы:

- больше кода на каждый пакет
- нужно самому поддерживать parser
- выше шанс ошибиться в формате

## Полезные файлы

- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Networking/SFRpc.cs`
- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Networking/SFPacketParsers.cs`
- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Networking/RakNet/Rpc/SampRpc.cs`
- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Networking/RakNet/Arizona/ArizonaPacket.cs`
- `https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Networking/RakNet/Packets/Catalog/PacketParserCatalog.cs`
