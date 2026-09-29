# Кастомные пакеты Arizona

## Обзор

Arizona RP использует несколько семейств кастомных пакетов поверх стандартного SA-MP и RakNet трафика.

На данный момент в проекте наиболее важны:

- `220` -> Arizona220
- `221` -> Arizona221
- `252` -> AZVoice

Эта страница даёт короткую техническую сводку по уже выполненному реверсу, который отражён в коде.

## Пакет 220

`220` это основной Arizona custom transport с `uint8 subId`.

В проекте он представлен через:

- `EPacketId.ArizonaCef`
- `EArizona`
- `ArizonaPacket220Models.cs`
- `ArizonaPacket220CefParsers.cs`

### Что уже известно

Сейчас уже подтверждена и описана заметная часть `220` пакетов:

- CEF и browser пакеты из `vorbisFile.dll`
- core gameplay и UI пакеты из `core.asi`
- различные utility packet path для маршрутов, транспорта, порталов, иконок и интерфейса

### Подтверждённая transport shape

```text
packet 220 -> u8 subId -> payload
```

### Подтверждённые модули-источники

- `vorbisFile.dll`
- `core.asi`

### Примечание

Не все `220` пакеты относятся к одной подсистеме.

Часть транспорта связана с браузером, часть относится к core gameplay logic, а часть обрабатывается отдельными listener-модулями Arizona.

## Пакет 221

`221` это расширенный Arizona custom transport с `uint16 subId`.

В проекте он представлен через:

- `EPacketId.ArizonaCefEx`
- `EArizonaEx`
- `ArizonaPacket221Models.cs`
- `ArizonaPacket221Parsers.cs`

### Что уже известно

`221` используется бот и ped подсистемой, реализованной в `libcef.asi`, который по факту работает как `libPED` модуль.

Реверсинг подтвердил значительную часть таблицы `221` subId и многих их payload layout.

Уже покрыты группы:

- создание и удаление ped в мире
- bot sync пакеты
- движение ботов и состояние в транспорте
- внешний вид и состояние ped
- операции с attached object
- анимации и combat related packet path

### Подтверждённая transport shape

```text
packet 221 -> u16 subId -> payload
```

### Подтверждённый модуль-источник

- `libcef.asi` как `libPED`

### Примечание

Большая часть работы по `221` делалась от dispatcher вниз:

1. найти внешний packet dispatcher
2. найти внутреннюю маршрутизацию по subId
3. определить каждый `ReadFromBitStream` path
4. перенести payload layout в C# record и parser

Часть полей в коде намеренно оставлена нейтральной, если wire format уже подтверждён, но игровая семантика ещё не доказана.

## Пакет 252

`252` это AZVoice.

Он описан отдельно на странице [AZVoice](AZVoice-RU).

## Зачем это нужно

Цель этой работы не только в том, чтобы назвать пакеты.

Главная задача это точно повторить реальный wire format настолько, чтобы:

- packet parser не падал на реальном трафике
- веб-дебаггер показывал правильный тип пакета
- модульный API мог подписываться на эти пакеты без эвристик
- дальнейший реверсинг продолжался от чистой и понятной базы

## Где смотреть в коде

Основные файлы:

- `src/SF.Abstractions/Interop/RakNet/Arizona/Enum/EArizona.cs`
- `src/SF.Abstractions/Interop/RakNet/Arizona/Enum/EArizonaEx.cs`
- `src/SF.Runtime/Networking/RakNet/Arizona/ArizonaPacket.cs`
- `src/SF.Runtime/Networking/RakNet/Arizona/Models/ArizonaPacket220Models.cs`
- `src/SF.Runtime/Networking/RakNet/Arizona/Models/ArizonaPacket221Models.cs`
- `src/SF.Runtime/Networking/RakNet/Arizona/Parsing/ArizonaPacket220CefParsers.cs`
- `src/SF.Runtime/Networking/RakNet/Arizona/Parsing/ArizonaPacket221Parsers.cs`
- `src/SF.Runtime/Networking/RakNet/Packets/Catalog/PacketParserCatalog.Arizona.cs`

## Текущее состояние исследований

Проект уже содержит заметный объём подтверждённой работы по `220` и `221`.

При этом реверсинг всё ещё продолжается.

Это означает следующее:

- подтверждённые названия и layout важнее догадок
- неизвестные поля могут оставаться нейтральными до подтверждения
- комментарии к пакетам должны отражать уровень уверенности, а не предположения
