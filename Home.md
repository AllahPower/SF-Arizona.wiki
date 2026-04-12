<div align="center">

# SF-Arizona

*C#-фреймворк, который поднимает всё игровое окружение SA-MP и GTA San Andreas в managed-код - пишите полноценные модификации через модульную систему и готовое API, а не через ручные патчи памяти*

[![.NET](https://img.shields.io/badge/.NET_10-NativeAOT-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Platform](https://img.shields.io/badge/platform-win--x86-blue)](https://github.com/AllahPower/SF-Arizona)
[![SA-MP](https://img.shields.io/badge/SA--MP-0.3.7%20R3--1-orange)](#)
[![SAMPFUNCS](https://img.shields.io/badge/SAMPFUNCS-v5.5.0-green)](https://www.blast.hk/threads/17/)

[Установка](Установка) · [Модули](Написание-модулей) · [Сеть](Сеть) · [Исходники](https://github.com/AllahPower/SF-Arizona)

</div>

---

## О проекте

**SF-Arizona** поднимает игровое окружение SA-MP и GTA San Andreas в высокоуровневый C#-API и превращает разработку модификаций в обычное прикладное программирование. Целевое окружение - **SA-MP 0.3.7 R3-1** поверх **Arizona RP**; сборка через NativeAOT даёт единый `SF.asi`, не требующий .NET runtime на машине пользователя.

Основная идея проста: вместо ASM-хуков и ручных патчей памяти вы пишете **модули** - обычные C#-классы в `src/Modules/`, где реализуете нужную игровую логику. Фреймворк берёт на себя всё остальное: хукает RakNet в обе стороны, мапит нативные пулы игроков, транспорта, объектов и прочих сущностей, отдаёт структурированные события и управляет жизненным циклом модулей.

### Что даёт фреймворк

- **Игровое окружение в C#** - players, vehicles, objects, dialogs, chat и остальные сущности SA-MP доступны как типизированные безопасные обёртки прямо из модуля
- **Сетевой слой** - перехват и декодирование всех RPC и пакетов в обе стороны, включая кастомные пакеты Arizona (ID 220/221), с zero-allocation `BitStreamReader`
- **Module-first архитектура** - всё, что пишет пользователь, живёт в `src/Modules/`: модуль - самодостаточный класс с полным доступом к игровому API, сетевым событиям, нативным пулам, чат-командам и фоновым потокам
- **Инструменты разработчика** - встроенный web-дебаггер трафика, structured logging, телеметрия, in-game дашборд `/sfs`
- **Single-file delivery** - один нативный DLL без внешних зависимостей благодаря .NET 10 NativeAOT

## Быстрый старт

```csharp
using SFSharp;

[SFModule("hello", "Hello", Order = 100)]
public sealed class HelloModule : SFModuleBase
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        Context.RegisterChatCommand("hello", _ => SF.Chat.Add("world"));
        await Task.Delay(Timeout.Infinite, ct);
    }
}
```

Зарегистрируйте модуль в `src/Modules/Program.cs` через `container.RegisterModule<HelloModule>()` и соберите `dotnet publish -c Release`. Итог - `SF.asi` рядом с `samp.dll`.

## Навигация

<table>
<tr>
<td width="50%" valign="top">

### English

**Getting started**
- [Installation](Installation)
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
- .NET 10 SDK (для сборки)

> [!NOTE]
> Клиент-версия важна - смещения в `src/Interop/Offsets/SampOffsets.cs` привязаны к конкретному билду SA-MP.
