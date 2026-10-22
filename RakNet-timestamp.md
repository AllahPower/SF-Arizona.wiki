`IncomingPacketFrame.RakNetTimestamp` - необязательное транспортное значение из входящего ID_TIMESTAMP. Это не local receive time, не UTC и не гарантированное время исходного отправителя.

## Wire layout

```text
byte   40 (ID_TIMESTAMP)
uint32 timestamp, little-endian
byte   inner packet ID
...    inner packet body
```

Prefix перед внутренним ID занимает 5 байт. Полный распознаваемый header вместе с внутренним ID - минимум 6 байт и 48 valid bits. Header не подтверждает корректность тела.

## Поля кадра

| Член | Значение |
|---|---|
| `PacketId` | Исходный wire ID, остаётся 40 для wrapper |
| `Data`, `DataBitLength` | Полный исходный буфер и valid bits без удаления prefix |
| `RakNetTimestamp` | nullable uint; 0 - допустимый присутствующий timestamp |
| `EffectivePacketId` | Внутренний ID полного envelope, иначе PacketId |
| `PacketDataBitOffset` | 40 бит для полного prefix, иначе 0 |
| `PacketData` | Zero-copy view начиная с внутреннего ID, не с тела после ID |
| `PacketDataBitLength` | Valid bits оставшейся части |
| `TryGetTimestampEnvelope` | Разбор header один раз в value type |

Нет нового буфера или полей экземпляра ради computed views. Конструктор и deconstruction исходных трёх полей сохранены. Неполный header, несовместимый raw ID и число valid bits за пределами буфера не дают timestamp и не сдвигают view.

## Маршрутизация

```csharp
Context.RegisterDisposable(Context.SF.Samp.Packets.SubscribeIncoming(40, frame =>
{
    if (!frame.TryGetTimestampEnvelope(out var envelope)) return;
    Context.SetDetail("wire.inner-id", envelope.PacketId.ToString());
    Context.SetDetail("wire.timestamp", envelope.Timestamp.ToString());
}));
```

Обычная подписка на 207 не получает wrapped-207 автоматически. Для обоих видов нужны подписки на 207 и 40. Filters видят original ID и оригинальные bytes. DebugWeb отдельно использует effective ID для своих view/capture allowlists; это правило конкретного инструмента, не изменение raw API.

Если sync пришёл без ID_TIMESTAMP, оставляйте null. Не подставляйте Environment.TickCount, порядковый номер или native LastUpdate в поле RakNetTimestamp. Для сбора поведения записывайте отдельное monotonic receive/capture time со своей семантикой. Значение uint32 переполняется, а RakNet может корректировать транспортное время.

`Samp.Actions.RemotePlayers` имеет NativeTimestamp - аргумент native Update. Он не объявлен копией wire envelope и отсутствует для части видов sync. Смешивать оба timestamp под одним именем нельзя.

Источники: [IncomingPacketFrame](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Network/IncomingPacketFrame.cs), [RakNetTimestampEnvelope](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Network/RakNetTimestampEnvelope.cs), [remote sync event](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Samp/Events/SampRemoteEvents.cs), [allocation/lifetime tests](https://github.com/AllahPower/SF-Arizona/blob/main/tests/SF.Network.Tests/PacketMemoryTests.cs).

English: the raw timestamp wrapper remains intact and subscriptions still use original ID 40. PacketData begins at the inner ID. A missing timestamp stays null; zero is valid. Neither local arrival time nor native bookkeeping may be silently substituted for this wrapping transport clock.
