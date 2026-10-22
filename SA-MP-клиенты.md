Хост содержит отдельные native profiles для SA-MP 0.3.7 R1, R3-1 и R5-1. Плагин работает с одним набором интерфейсов. Ему не нужно добавлять свою таблицу offsets или определять ревизию по внешнему имени DLL.

## Как выбирается профиль

SampEnvironment проверяет PE32 entry point и точный null-terminated version marker внутри image. Неизвестный entry point, неподходящий marker или конфликт признаков не дают поддерживаемый профиль. Signature scan и подстановка R3 при неизвестной версии не используются.

Результат обнаружения и capabilities публикуется как один immutable snapshot. До появления samp.dll отсутствие результата не кэшируется навсегда: bootstrap может повторить проверку. После обнаружения профиль не переключается, потому что уже созданные function pointers и hooks принадлежат конкретному image.

SampOffsets хранит RVAs функций, SampClientProfile - CNetGame globals и полевые смещения, revision-specific views - отличающиеся packed layouts. Select выбирает значение для ревизии; ModuleResolver добавляет базу DLL только к RVA. Добавлять базу к object field offset было бы ошибкой.

## Отличия, которые нельзя скрыть общим struct

| Поле | R1 | R3-1 | R5-1 |
|---|---:|---:|---:|
| PE entry RVA | `0x31DF13` | `0xCC4D0` | `0xCBC90` |
| CNetGame global RVA | `0x21A0F8` | `0x26E8DC` | `0x26EB94` |
| RakClient field | `+0x3C9` | `+0x2C` | `+0x0` |
| Pools field | `+0x3CD` | `+0x3DE` | `+0x3DE` |
| State field | `+0x3BD` | `+0x3CD` | `+0x3CD` |

Это справка для разработчиков ядра, не публичное обещание стабильных адресов. Чистый R1 содержит marker `0.3.7` на RVA `0xD3B84`, а не `0.3.7-R1`. Проверять готовность CNetGame по ненулевому первому слову нельзя: в R1 там padding. Готовность опирается на RakClient и Pools pointers.

Различаются не только адреса, но и ABI: например, R1 remote Spawn имеет иной набор stack arguments. Поэтому выбор другой RVA при сохранении чужой сигнатуры не является поддержкой ревизии.

## Что видит плагин

`Context.SF.Samp.Client.Version` возвращает R1/R3_1/R5_1. Capabilities описывают реализованные крупные сервисы: Chat, Dialogs, Pools, Network, IncomingEmulation, CompressedStrings. Это не полная карта каждого observer.

`Session.OnConnectAttempt` пока не имеет подтверждённого входа на R1. Подписка выбрасывает SFSampFeatureUnavailableException с Version и Feature. Остальные session observers не нужно отключать только из-за этой одной возможности. Нельзя ловить исключение и пробовать R3 адрес как запасной путь.

## Проверка новой сборки клиента

Для исправления неизвестной версии нужны fingerprint бинарного файла, PE entry/marker, disassembly вызываемых функций, calling conventions и packed layouts. [SAMP-API multiver](https://github.com/BlastHackNet/SAMP-API/tree/6d4db99ab41f19d1a6a7c6cd48f5878bd1e14b62/src/sampapi) служит исходной базой, но не заменяет проверку фактического DLL.

Unit tests и ABI stubs подтверждают конкретные таблицы и код разрешения. Они не проверяют все комбинации CLEO/ASI/proxy hooks. Сначала проверяют чистый клиент каждой ревизии, затем целевую модифицированную сборку: старт, reconnect, чат, диалоги, transport, stop/start зависимых модулей.

Источники: [SampClientProfile](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Interop/Native/SampClientProfile.cs), [SampEnvironment](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Interop/Native/SampEnvironment.cs), [основные offsets](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Interop/Offsets/SampOffsets.cs), [observer offsets](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Interop/Offsets/SampObservationOffsets.cs), [R1 tests](https://github.com/AllahPower/SF-Arizona/blob/main/tests/SF.Network.Tests/SampR1ProfileTests.cs), [R5 layouts](https://github.com/AllahPower/SF-Arizona/blob/main/tests/SF.Network.Tests/SampR5LayoutTests.cs).

English: profiles are selected by verified PE and version-marker fingerprints, never by a fallback revision. Object layouts and calling conventions can differ as well as RVAs. Client metadata is thread-safe; individual unavailable native features throw SFSampFeatureUnavailableException. R1 Connect-attempt observation remains intentionally unavailable.
