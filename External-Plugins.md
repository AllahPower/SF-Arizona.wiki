Плагин - каталог `SF/modules/<folder>/` с `manifest.json`, входной DLL и собственными зависимостями. Один плагин может содержать несколько модулей. Plugin ID, module ID и имя каталога - разные значения.

## Manifest

```json
{
  "id": "my.tools",
  "displayName": "My Tools",
  "version": "1.0.0",
  "assembly": "MyTools.dll",
  "enabledOnStart": true,
  "dependencies": {
    "sf": { "min": "5.0.0", "max": "5.x", "target": "5.0.0" }
  }
}
```

Числа в примере показывают синтаксис. При выпуске своего плагина укажите сборку API, с которой действительно проверяли его работу, и поддерживаемый диапазон. Версия wiki не привязана к этому примеру.

`id`, SemVer `version` и `assembly` обязательны. ID имеет формат `[A-Za-z0-9][A-Za-z0-9._-]{0,127}`; `sf` зарезервирован для хоста. `assembly` - относительный путь внутри папки плагина. `displayName`, `description`, `author`, `website` задают метаданные. `module.json` и `minHostVersion` не заменяют нынешний формат зависимостей.

`enabledOnStart` задаёт начальный выбор для модулей плагина поверх `[SFModule(DefaultEnabled)]`. Сохранённое пользователем значение Autostart из `/sfs` имеет больший приоритет. Загрузка DLL и запуск каждого модуля - отдельные этапы.

## Диапазоны и порядок

`min` и `max` включают границу. `max` принимает точную версию или wildcard major/minor (`5.x`, `5.2.x`). `target` сообщает проверенную версию и должен попадать в диапазон. Поддерживаемая версия, отличная от target, даёт предупреждение; неподдерживаемая блокирует загрузку. Циклические зависимости и отсутствующие обязательные плагины также блокируют её.

Хост сравнивается по числовому ядру версии: preview того же релиза не создаёт отдельный API. У других плагинов учитывается полный SemVer, включая prerelease. Если границы `sf` не заданы, хост выводит их из ссылки DLL на `SF.Abstractions`: min и target - версия ссылки, max - её major. Лучше объявлять условия явно.

Зависимости manifest задаются по plugin ID и упорядочивают плагины. `[SFModule(Dependencies = ...)]` задаёт зависимости по module ID. Одно не заменяет другое. Нельзя выгрузить поставщика, пока загружены зависимые плагины.

## Разрешение сборок

Загрузчик сначала предоставляет фиксированные контракты хоста. Затем проверяет общие API самого плагина и его прямых зависимостей, затем частные DLL в папке плагина. Если нужная DLL экспортируется чужим плагином, но зависимость не объявлена, загрузка завершается с объяснением. Библиотеки из `SF/` используются как зависимости хоста, а не как общая свалка add-on DLL.

Внешний проект ссылается на готовые DLL с `Private="false"`; см. [полный пример проекта](Написание-модулей). Не раздавайте свои копии контрактов. Прямая ссылка на Runtime не поддерживается.

## Плагин-библиотека

Чтобы несколько плагинов использовали одни типы API, поставщик перечисляет их simple assembly names:

```json
{
  "id": "example.api",
  "version": "1.0.0",
  "assembly": "Example.Api.Plugin.dll",
  "sharedAssemblies": ["Example.Api"]
}
```

`Example.Api.dll` лежит рядом с manifest и остаётся resident в Default ALC. Входную DLL плагина и host contracts в этот список включать нельзя. Зависимости экспортируемого API также должны быть доступны через объявленные экспорты или библиотеки хоста, иначе Default ALC не найдёт их в частной папке.

Потребитель объявляет `example.api` в `dependencies` и ссылается на `Example.Api.dll` без копирования. Видимость не транзитивна: если плагин сам использует типы SFUI, он сам объявляет `sf.ui`, даже если другой его поставщик уже зависит от SFUI.

У имени сборки может быть только один экспортёр. Копия той же API DLL в `SF/` создаёт конфликт. Заменённая resident DLL не начинает использоваться после `plugin-reload`; для этого нужен выход из игры.

## Управление

```text
/sfs plugins
/sfs plugin-load my-tools
/sfs start my-tools
/sfs stop my-tools
/sfs plugin-unload my.tools
/sfs plugin-reload my.tools
```

Для `plugin-load` указывайте каталог плагина. Для start/stop используется module ID из атрибута; для выгрузки - plugin ID из manifest. В примере они намеренно различаются.

Остановка отменяет запуск модуля. Выгрузка дополнительно удаляет регистрации и ожидает сборки collectible ALC. Если остаются задачи, callbacks, timers или внешние ссылки на типы плагина, DLL не освобождается. Не добивайтесь выгрузки принудительным освобождением native-памяти под живыми callbacks.

Источники: [PluginManifest](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Modules/PluginLoading/PluginManifest.cs), [PluginLoader](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Modules/PluginLoading/PluginLoader.cs), [SharedAssemblyRegistry](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Modules/PluginLoading/SharedAssemblyRegistry.cs), [тесты зависимостей](https://github.com/AllahPower/SF-Arizona/blob/main/tests/SF.Network.Tests/PluginVersioningTests.cs).

## English notes

Deploy a complete folder with `manifest.json`, not `module.json`. Keep plugin IDs, module IDs and folder names distinct. `dependencies` orders plugins and validates inclusive version bounds; module dependencies belong to the attribute. The host shares its contracts, and API exporters use `sharedAssemblies` with explicit direct dependencies. Shared APIs remain resident until exit even when the exporting implementation unloads. See [Writing modules](Writing-Modules) for DLL references and [Module system](Module-System) for stop/unload behavior.
