Ядро состоит из нативного загрузчика и трёх managed-сборок. Внешний модуль работает с публичными контрактами, а не с типами Runtime.

## Границы сборок

| Сборка | Ответственность | Использование модулем |
|---|---|---|
| `SF.Abstractions` | `ISF`, контексты, lifecycle, DTO, сетевые кадры, интерфейсы GTA/SA-MP | Обязательная ссылка |
| `SF.Protocol` | Стандартные модели и парсеры SA-MP, managed bitstreams | По необходимости |
| `SF.Runtime` | Реализация контрактов, диспетчеризация, хранение, загрузка плагинов, native interop | Не ссылаться |
| `SF.Native` | ASI, hostfxr, вход в managed loop | Не ссылаться |

`SF.Protocol` зависит от Abstractions и не обращается к памяти игры. Нативный decoder сжатых строк подключает хост через контракт; это не делает весь parser-проект нативным. `IsAotCompatible` у библиотек не означает NativeAOT-хост: Runtime загружает плагины рефлексией и использует JIT .NET.

Реализации нативных объектов, хуки, ABI и оффсеты находятся в `Runtime/Interop`. SA-MP RVA разрешается относительно `samp.dll`; GTA RVA - относительно `gta_sa.exe`. Полевое смещение объекта не является RVA. Плагину эти адреса не нужны.

## GTA и SA-MP

`ISF.Gta.Entities` адресует сущность через GTA pool handle. `ISF.Samp.Entities` сопоставляет этот handle с серверным ID. Такое разделение позволяет видеть локальные GTA-сущности без SA-MP ID и не переносить знание о сетевых пулах в игровой движок.

`ISF.Samp` также содержит `Chat`, `Dialog`, `Players`, `Vehicles`, `Pools`, `Actions`, `Camera`, `Events`, `Rpc`, `Packets`, `PacketParsers`, `RpcParsers`, `Network`. Прежние `ISF.Chat`, `ISF.Events`, `ISF.Network` и статический прокси `SF` не являются нынешним публичным API. Разделение сервисов не даёт отдельный GTA-only режим запуска хоста.

## Изоляция плагинов

У каждого плагина свой collectible `AssemblyLoadContext`. Контракты `SF.Abstractions`, `SF.Protocol`, `Microsoft.Extensions.Logging.Abstractions`, `System.Text.Json` предоставляются хостом. Копирование этих DLL в модуль не создаёт отдельную поддерживаемую версию API.

Библиотека-дополнение экспортирует общий API через `sharedAssemblies`. Он загружается в Default ALC и остаётся до выхода из игры. Реализация плагина при этом может выгружаться. Обновить resident API без перезапуска нельзя. Видимость экспортов задаётся прямыми зависимостями manifest, не поиском по всем загруженным сборкам.

Между отдельными репозиториями используются готовые DLL или опубликованные пакеты. Подключать исходники Runtime, добавлять linked `.cs` хоста в проект плагина или ссылаться на чужой `.csproj` вместо публичной библиотеки не нужно. Внутренние примеры репозитория могут иметь ProjectReference на собственные Abstractions/Protocol.

## Совместимость

Диапазон `sf` в manifest отвечает за допустимые версии хоста, но не преобразует старые типы. После breaking change модуль пересобирают. Версию плагина, версию хоста и ревизию SA-MP учитывают отдельно. Например, одинаковый плагин может работать с разными профилями SA-MP, но конкретный native observer может быть недоступен в одном из них.

Arizona, CEF, AZVoice и SAMPFUNCS исключены из ядра. Их библиотеки должны подключаться явными зависимостями; по отсутствию этих расширений запуск базового SA-MP не должен ломаться.

## Проверки

Managed-тесты проверяют layouts, состояние lifecycle, ABI на тестовых stubs, ресурсы и парсеры. Они не доказывают совместимость с любым `samp.dll`, корректную отрисовку или отсутствие конфликтов с другим ASI. Для native-изменений нужна проверка в игре на каждой затронутой ревизии.

Источники: [ISF](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/ISF.cs), [Protocol project](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Protocol/SF.Protocol.csproj), [shared assembly policy](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Modules/PluginLoading/PluginSharedAssemblyPolicy.cs), [реестр экспортов](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Modules/PluginLoading/SharedAssemblyRegistry.cs).

## English summary

Use `ISF.Gta` for engine entities, camera, collision and time; use `ISF.Samp` for client pools, networking and server-ID mappings. Reference Abstractions and optionally Protocol, never Runtime. Each plugin has a collectible implementation context; exported shared APIs live in Default ALC until process exit. Client detection selects R1/R3-1/R5-1 profiles without borrowing addresses from another revision. See [plugin dependencies](External-Plugins), [thread ownership](Потоки-и-время-жизни) and [client limitations](SA-MP-клиенты).
