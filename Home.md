<div align="center">

# SF-Arizona

*C#-фреймворк, который поднимает всё игровое окружение SA-MP и GTA San Andreas в managed-код - пишите полноценные модификации через модульную систему и готовое API, а не через ручные патчи памяти*

[![.NET](https://img.shields.io/badge/.NET_10-managed_runtime-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Platform](https://img.shields.io/badge/platform-win--x86-blue)](https://github.com/AllahPower/SF-Arizona)
[![SA-MP](https://img.shields.io/badge/SA--MP-0.3.7%20R3--1-orange)](#)
[![SAMPFUNCS](https://img.shields.io/badge/SAMPFUNCS-v5.5.0-green)](https://www.blast.hk/threads/17/)

[Установка](Установка) · [Модули](Написание-модулей) · [Сеть](Сеть) · [Исходники](https://github.com/AllahPower/SF-Arizona)

</div>

---

## О проекте

**SF-Arizona** поднимает игровое окружение SA-MP и GTA San Andreas в высокоуровневый C#-API и превращает разработку модификаций в обычное прикладное программирование. Целевое окружение - **SA-MP 0.3.7 R3-1** поверх **Arizona RP**; в актуальной реализации нативный `SF.asi` загружает `SF.Runtime.dll` через hostfxr. Для запуска требуется **ASP.NET Core Runtime .NET 10 x86**.

Основная идея проста: вместо ASM-хуков и ручных патчей памяти вы пишете **модули** - обычные C#-классы, где реализуете нужную игровую логику. Встроенные модули лежат в `src/SF.Runtime/Modules/BuiltIn/`, внешние плагины используют только `SF.Abstractions`; примеры находятся в `examples/`. Фреймворк берёт на себя всё остальное: хукает RakNet в обе стороны, мапит нативные пулы игроков, транспорта, объектов и прочих сущностей, отдаёт структурированные события и управляет жизненным циклом модулей.

Основная ветка - [`main`](https://github.com/AllahPower/SF-Arizona/tree/main). Старая реализация сохранена в [`legacy/master-outdated`](https://github.com/AllahPower/SF-Arizona/tree/legacy/master-outdated) и больше не поддерживается.

### Что даёт фреймворк

- **Игровое окружение в C#** - players, vehicles, objects, dialogs, chat и остальные сущности SA-MP доступны как типизированные безопасные обёртки прямо из модуля
- **Сетевой слой** - перехват и декодирование всех RPC и пакетов в обе стороны, включая кастомные пакеты Arizona (ID 220/221), с zero-allocation `BitStreamReader`
- **Module-first архитектура** - встроенные и внешние модули используют игровые контракты, сетевые события, чат-команды и управляемый жизненный цикл
- **Инструменты разработчика** - встроенный web-дебаггер трафика, structured logging, телеметрия, in-game дашборд `/sfs`
- **Managed delivery** - архив с нативным загрузчиком, managed-сборками и статическими ассетами; .NET runtime устанавливается отдельно

## Быстрый старт

Внешний плагин реализует `ISFModule` и получает игровой API через `Context.SF`:

```csharp
using SFSharp.Abstractions.Modules;
using SFSharp.Abstractions.Modules.Lifecycle;

[SFModule("hello", "Hello", ExecutionModel = ModuleExecutionModel.MainThread)]
public sealed class HelloModule : ISFModule
{
    private IModuleContext Context => ((ISFModule)this).Context;

    public async Task ExecuteAsync(CancellationToken ct)
    {
        using IDisposable command = Context.RegisterChatCommand(
            "hello", _ => Context.SF.Chat.Add("world"));
        await Task.Delay(Timeout.Infinite, ct);
    }
}
```

Добавьте `module.json` и скопируйте сборку в `<GameDir>/SF/modules/<plugin-folder>/`. Пошаговый пример: [внешние плагины](External-Plugins). Встроенные модули регистрируются в `src/SF.Runtime/Bootstrap/Program.cs`.

Сборка и упаковка: `./scripts/build.ps1`, затем `./scripts/package.ps1`. Результат - ZIP-архив в `artifacts/releases/`, а не одиночный ASI-файл.

## Навигация

<table>
<tr>
<td width="50%" valign="top">

### English

**Getting started**
- [Installation](Installation)
- [External Plugins / Внешние плагины](External-Plugins)
- [Architecture and Namespaces](Architecture-and-Compatibility)
- [Module System Overview](Module-System)
- [Writing Modules](Writing-Modules)
- [Module API Reference](Module-API-Reference)
- [Logging](Logging)

**High-level APIs**
- [Networking (SF.Network)](Networking)
- [Chat (SF.Chat & SF.ArizonaChat)](Chat)
- [Players (SF.Players)](Players)
- [World - Vehicles & Camera](World)
- [Game Pools (SF.Pools)](Game-Pools)
- [UI - Dialogs, Input, TextDraws, Menus](UI)
- [Color API (SFColor)](Color-API)

**Network internals**
- [Packet & RPC System](Packet-System)
- [Raw RPC and packets](Raw-RPC-and-Packets)
- [Working with SFEvents](Working-with-SFEvents)
- [Arizona Custom Packets](Arizona-Custom-Packets)
- [AZVoice](AZVoice)

</td>
<td width="50%" valign="top">

### Русский

**С чего начать**
- [Установка](Установка)
- [Внешние плагины](External-Plugins)
- [Архитектура и пространства имён](Architecture-and-Compatibility)
- [Модульная система](Модульная-система)
- [Написание модулей](Написание-модулей)
- [API модулей](API-модулей)
- [Логирование](Логирование)

**High-level API**
- [Сеть (SF.Network)](Сеть)
- [Чат (SF.Chat и SF.ArizonaChat)](Чат)
- [Игроки (SF.Players)](Игроки)
- [Мир - транспорт и камера](Мир)
- [Игровые пулы (SF.Pools)](Игровые-пулы)
- [UI - диалоги, ввод, textdraw, меню](UI-RU)
- [API цветов (SFColor)](API-цветов)

**Сетевой слой**
- [Пакеты и RPC](Пакеты-и-RPC)
- [Работа с сырыми RPC и пакетами](Работа-с-сырыми-RPC-и-пакетами)
- [Работа с SFEvents](Работа-с-SFEvents)
- [Кастомные пакеты Arizona](Кастомные-пакеты-Arizona)
- [AZVoice](AZVoice-RU)

</td>
</tr>
</table>

## Ключевые возможности

| Область | Что даёт |
|---|---|
| **Модули** | Декларативные `[SFModule]`-классы с lifecycle, telemetry, heartbeat, chat-commands |
| **Сеть** | Двунаправленные хуки на RPC и пакеты, фильтры на hook-потоке, отправка и эмуляция через `SF.Network` |
| **Парсинг** | Каталог парсеров для samp/arizona - готовые типы вместо ручного `BitStreamReader` |
| **Пулы** | Типизированный доступ к players, vehicles, objects, pickups, menus, textdraws, gang zones, labels |
| **UI** | Async-диалоги, keyboard state, textdraw snapshots, menu control |
| **Debug Web** | ASP.NET minimal API на `localhost:7777` для живой инспекции модулей |

## Требования

- GTA San Andreas 1.0 US
- SA-MP 0.3.7 R3-1
- SAMPFUNCS v5.5.0 rel.22
- ASP.NET Core Runtime .NET 10 **x86** (для запуска; x64 недостаточно)
- Стабильный .NET 10 SDK из `global.json`, PowerShell 7 и Visual Studio 2026 C++ tools v145 (для сборки)

> [!NOTE]
> Клиент-версия важна - смещения в `src/SF.Runtime/Interop/Offsets/SampOffsets.cs` привязаны к конкретному билду SA-MP.
