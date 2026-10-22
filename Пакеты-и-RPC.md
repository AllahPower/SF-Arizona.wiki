Packet ID и RPC ID принадлежат разным пространствам. Совпадающие числа не означают одинаковый тип сообщения. Для стандартных ID используются `RakNetPacketId` и `SampRpcId` из `SFSharp.Abstractions.Network.Protocol`; старые `EPacketId`/`ERpcId` и Arizona enum в ядре отсутствуют.

## Вход и выход

Направление считается относительно клиента. Incoming - получено клиентом, outgoing - отправлено им. У sync-сообщений направление влияет на формат: пересылаемая сервером структура может содержать player ID и компрессию, которых нет в локальной outgoing-форме. Нельзя накладывать один struct на оба направления по одному номеру 207 или 200.

`SF.Protocol` содержит модели стандартных RPC, sync и каталоги parser-ов. Отсутствие модели не убирает raw frame. И наоборот, совпадение known ID не доказывает, что payload корректен. Parser может отвергнуть укороченные или неизвестные данные.

## Биты

Длина RPC payload не обязана делиться на восемь. Входящий raw RPC имеет `DataBitOffset` и `DataBitLength`; его Data может включать кодированный заголовок. Считать `Data.Length * 8` длиной payload неверно. У outgoing RPC обычно в Data только payload. Raw viewer должен показывать исходный буфер и отдельно отмечать valid-bit окно.

Packet Data включает ID. При ID_TIMESTAMP исходный ID - 40, а внутренний ID находится после 5-байтового prefix. Смотрите [правила timestamp](RakNet-timestamp), не сдвигайте данные повторно после использования PacketData.

## Парсинг и расширение

Проверяйте результат TryParse. Для клиентских private IDs установите библиотеку с decoder и metadata. Без неё данные доступны как raw, но имя и sub-ID не должны угадываться ядром. Значение enum или ToString() record не заменяют описание wire layout.

Источники: [packet enum](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Network/Protocol/RakNetPacketId.cs), [RPC enum](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Network/Protocol/SampRpcId.cs), [Protocol](https://github.com/AllahPower/SF-Arizona/tree/main/src/SF.Protocol), [parser contracts](https://github.com/AllahPower/SF-Arizona/tree/main/src/SF.Abstractions/Parsing).
