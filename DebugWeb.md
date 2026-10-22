DebugWeb - отдельный plugin из examples/DebugWeb. Он получает данные через Abstractions/Protocol, не устанавливает свои native offsets и не ссылается на Runtime. World view в его состав не входит.

## Сборка и запуск

```powershell
./scripts/package-debug-web.ps1
# После общей сборки build.ps1:
./scripts/package-debug-web.ps1 -NoBuild
```

Для frontend нужен Node.js 24.12+. Выпускаемый wwwroot уже содержит локальные assets; при игре не запускаются Node, npm или CDN-загрузки. Полный build.ps1 собирает DebugWeb вместе с остальными examples. Обычная сборка основной Visual Studio solution не включает отдельное решение DebugWeb и сама по себе не требует Node.

Готовая папка находится в `artifacts/examples/Release/debug-web/`. Отдельный архив распаковывается рядом с gta_sa.exe и устанавливает `SF/modules/debug-web/`, включая manifest и wwwroot. Старый `SF/debug-web` больше не используется. Контракты хоста в папку плагина не копируют.

Module ID - `debug-web`, plugin ID - `example.debug-web`. Запустите `/sfs start debug-web`, откройте `http://localhost:7777`, затем включите Capture. Новый запуск всегда начинает с выключенным Capture, даже если сам модуль стартует автоматически. По умолчанию Autostart плагина выключен.

Server принимает loopback hosts и отвергает посторонние browser origins для HTTP/WebSocket. Это локальный отладчик, не публичная панель для публикации в интернет.

## Три независимых ограничения

Capture settings решают, что захватывается. Retention решает, что остаётся в памяти. Browser view filters решают, какие retained rows показаны сейчас. Сброс view filter не возвращает уже удалённую историю и не исправляет capture allowlist.

Таблица виртуализирована: DOM содержит видимое окно, а не все retained rows. Браузер применяет batches не чаще десяти раз в секунду. Follow закрепляет вид у новых записей; ручная прокрутка назад выключает Follow. При выключенном Follow положение retained rows сохраняется, пока сам просматриваемый участок не удалён retention.

Pause View останавливает отображение, не capture. Resume перечитывает текущую retained history. Рост visible counter при неподвижном списке сначала проверяйте по Pause/Follow/scroll position и фильтрам, затем по счетчикам потерь. Не называйте это delivery loss только на основании экранной таблицы.

## Routes и фильтры

Routes принимает packet ID, packet/sub-ID либо RPC route:

```text
207
220/17
rpc:93
220, !220/17
```

Числа 220/17 здесь показывают синтаксис маршрута, не наличие Arizona decoder в ядре. Запятая объединяет альтернативы; `!` исключает, и исключение имеет приоритет. Packet routes используют effective ID timestamp envelope. Only selected route сбрасывает мешающие search/direction/type view filters; Hide selected route добавляет исключение. Некорректный expression показывает ошибку.

Направления IN/OUT, packet/RPC, поиск и extension groups тоже относятся к view. Эти настройки сохраняются в browser localStorage. Capture allowlists сохраняются в конфиге модуля отдельно. Пустой allowlist разрешает все ID; sub-ID allowlist исключает entries без подходящего sub-ID. Изменение порта применяется после restart модуля.

## Structure, JSON, Raw

Structure раскрывает реальные fields/properties и элементы массивов, сохраняя runtime types. Для циклов, ограничения глубины и ошибки чтения свойства есть явные markers. JSON строится по тому же дереву с `$type`, а не по record.ToString().

Raw показывает offsets, hex, ASCII/UTF-8/Windows-1251 и payload bit-window. Последний неполный байт сохраняется целиком; valid bits указываются отдельно. Входящий RPC может содержать header и невыравненный payload, outgoing RPC - только payload. Viewer не дописывает отсутствующий wire header.

Если decoder не справился, исходные bytes всё равно доступны. Дополнительные категории и CEF-представления появляются из extension metadata. Без расширения не должно быть вымышленной структуры нестандартного протокола.

## Retention и экспорт

По умолчанию хранится до 10 000 entries и 32 MiB raw bytes, срабатывает первое достигнутое ограничение. Старые entries удаляются. Выбранная строка, удалённая до запроса details, возвращает HTTP 410 с объяснением.

Captured, retained, raw bytes, history evictions и delivery drops - разные показатели. Медленный WebSocket-клиент ограничен timeout, а bounded broadcast queue может терять delivery entries под нагрузкой. Retained history и доставка в браузер не одно и то же. Очередь pending браузера также не бесконечна.

Download .bin сохраняет исходный буфер выбранной записи. Export сохраняет snapshot retained history в schema-versioned JSON, включая Base64 bytes, valid-bit и payload-bit поля. Это не непрерывный recorder с начала сессии и не импорт dataset. Перед передачей capture удалите private/auth данные.

## Разработка

```powershell
dotnet test --project tests/SF.DebugWeb.Tests/SF.DebugWeb.Tests.csproj -c Release
cd examples/DebugWeb/frontend
npm ci
npm test
npx playwright install chromium --only-shell
npm run test:e2e
npm run dev
```

Vite proxy направляет API/WebSocket к работающему локальному plugin server. Browser tests используют mock backend и не доказывают native capture в игре. Отдельно проверьте live traffic, capture filters, stop/start и unload.

Источники: [проект](https://github.com/AllahPower/SF-Arizona/tree/main/examples/DebugWeb), [capture и retention](https://github.com/AllahPower/SF-Arizona/tree/main/examples/DebugWeb/Capture), [server](https://github.com/AllahPower/SF-Arizona/blob/main/examples/DebugWeb/Transport/DebugWebServer.cs), [frontend](https://github.com/AllahPower/SF-Arizona/tree/main/examples/DebugWeb/frontend), [tests](https://github.com/AllahPower/SF-Arizona/tree/main/tests/SF.DebugWeb.Tests).

English: DebugWeb is an optional bounded live inspector, not a durable recorder. Capture, retention, WebSocket delivery and virtualized browser rendering have distinct controls and counters. Pause View does not stop capture. Raw data preserves valid bits; extensions supply custom structures. Build requires Node, runtime does not.
