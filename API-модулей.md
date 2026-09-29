# Справочник API модулей

> [!NOTE]
> Публичный контракт - `ISFModule` и `IModuleContext` из `SFSharp.Abstractions.Modules`. `SFModuleBase` и `ModuleContext` являются реализациями Runtime. Внешние плагины используют `Context.SF` и `Context.Telemetry`; методы телеметрии на `IModuleContext` сохранены как совместимые обёртки. `TrackLoop` возвращает `IDisposable`.

## SFModuleAttribute

[Исходный код](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Modules/SFModuleAttribute.cs)

```csharp
[SFModule("id", "DisplayName",
    Category = "General",           // Группировка
    Description = "",               // Описание, видно в /sfs info
    DefaultEnabled = true,          // Автозапуск при старте контейнера
    ExecutionModel = ModuleExecutionModel.MainThread,
    RestartPolicy = ModuleRestartPolicy.Manual,
    Order = 0)]                     // Меньше = запускается раньше
```

| Свойство | Тип | По умолчанию | Описание |
|---|---|---|---|
| `Id` | `string` | *обязательно* | Уникальный идентификатор, используется в `/sfs` |
| `DisplayName` | `string` | *обязательно* | Отображаемое имя в дашборде |
| `Category` | `string` | `"General"` | Метка группировки |
| `Description` | `string` | `""` | Подробное описание |
| `DefaultEnabled` | `bool` | `true` | Автозапуск при старте контейнера |
| `ExecutionModel` | `ModuleExecutionModel` | `MainThread` | Модель потоков |
| `RestartPolicy` | `ModuleRestartPolicy` | `Manual` | Политика автоперезапуска |
| `Order` | `int` | `0` | Порядок запуска (по возрастанию) |
| `Dependencies` | `string[]` | `[]` | ID модулей, которые должны работать до запуска |

## SFModuleBase

[Исходный код](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Modules/SFModuleBase.cs)

### Защищенные свойства

| Свойство | Тип | Описание |
|---|---|---|
| `Context` | `IModuleContext` | Контекст выполнения с телеметрией и сервисами |
| `Log` | `ILogger` | Логгер модуля (Microsoft.Extensions.Logging) |

### Абстрактные методы

| Метод | Описание |
|---|---|
| `Task ExecuteAsync(CancellationToken)` | Основная логика. Выполняется до отмены токена или исключения. |

### Виртуальные хуки жизненного цикла

| Метод | Когда вызывается |
|---|---|
| `Task OnStartingAsync()` | Перед `ExecuteAsync` |
| `Task OnCompletedAsync()` | После нормального возврата `ExecuteAsync` |
| `Task OnFaultedAsync(Exception)` | После исключения в `ExecuteAsync` |
| `Task OnStoppingAsync()` | Всегда, при остановке (в `finally`) |
| `Task OnStoppedAsync()` | Всегда, после `OnStoppingAsync` (в `finally`) |
| `ILogger CreateLogger(IModuleContext)` | Переопределите для кастомного логгера |

## ModuleContext

[Исходный код](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Modules/IModuleContext.cs)

### Свойства

| Свойство | Тип | Описание |
|---|---|---|
| `Descriptor` | `ModuleDescriptor` | Неизменяемые метаданные модуля |
| `SF` | `ISF` | Игровой API хоста |
| `Log` | `ILogger` | Логгер модуля |
| `Telemetry` | `IModuleTelemetry` | Потокобезопасный контракт телеметрии |
| `CancellationToken` | `CancellationToken` | Сигнал остановки модуля |
| `Assets` | `IModuleStorage` | Папка ассетов модуля `<GameDir>\SF\<id>\`, см. [Хранилище модулей](Хранилище-модулей) |
| `UserData` | `IModuleStorage` | Пользовательская папка `<Мои документы>\GTA San Andreas User Files\SF\<id>\` |
| `Config` | `IModuleConfig` | Типизированный JSON-конфиг `<UserData>\config.json` |

### Методы телеметрии

| Метод | Сигнатура | Описание |
|---|---|---|
| `Heartbeat` | `void Heartbeat(string? activity = null)` | Записать heartbeat и обновить активность |
| `ReportActivity` | `void ReportActivity(string activity)` | Записать активность без heartbeat |
| `SetStatusText` | `void SetStatusText(string? value)` | Установить статус в дашборде |
| `IncrementCounter` | `void IncrementCounter(string name, long delta = 1)` | Инкрементировать именованный счетчик |
| `SetDetail` | `void SetDetail(string key, string? value)` | Установить/удалить пару ключ-значение |
| `TrackLoop` | `IDisposable TrackLoop(string? activity = null)` | Начать замер итерации цикла |
| `GetSnapshot` | `ModuleRuntimeSnapshot GetSnapshot()` | Получить полный снимок телеметрии |

### Управление ресурсами

| Метод | Сигнатура | Описание |
|---|---|---|
| `RegisterDisposable` | `IDisposable RegisterDisposable(IDisposable)` | Автоосвобождение при остановке модуля |
| `RegisterChatCommand` | `IDisposable RegisterChatCommand(string cmd, Action<string?> cb)` | Регистрация чат-команды с телеметрией |

### Потоки

| Метод | Сигнатура | Описание |
|---|---|---|
| `SwitchToMainThreadAsync` | `Task SwitchToMainThreadAsync()` | Переключить продолжение на основной поток |
| `RunBackground` | `Task RunBackground(Func<Task> work)` | Запустить асинхронную работу в пуле потоков |

## ModuleLoopScope

[Исходный код](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Modules/Lifecycle/ModuleLoopScope.cs)

`readonly struct`, реализующий `IDisposable`. Записывает длительность итерации при вызове `Dispose()`.

```csharp
// Используйте как using БЛОК (не объявление) с yield снаружи:
using (IDisposable _ = Context.TrackLoop("activity"))
{
    // измеряемая работа
}

await Task.Yield();  // вне scope
```

Отслеживает:
- Количество итераций
- Среднее/максимальное время цикла (мс)
- Duty cycle - отношение синхронной работы к периоду итерации

## ModuleDescriptor

[Исходный код](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Modules/ModuleDescriptor.cs)

Неизменяемая запись, создаваемая из атрибута `[SFModule]` через `ModuleDescriptor.FromType(typeof(T))`.

| Свойство | Тип |
|---|---|
| `Id` | `string` |
| `DisplayName` | `string` |
| `Category` | `string` |
| `Description` | `string` |
| `DefaultEnabled` | `bool` |
| `ExecutionModel` | `ModuleExecutionModel` |
| `RestartPolicy` | `ModuleRestartPolicy` |
| `Order` | `int` |
| `Dependencies` | `IReadOnlyList<string>` |
| `ModuleType` | `Type` |

## ModuleRuntimeSnapshot

[Исходный код](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Modules/Lifecycle/ModuleRuntimeSnapshot.cs)

Неизменяемая sealed record, фиксирующая полное состояние модуля.

| Поле | Тип | Описание |
|---|---|---|
| `Descriptor` | `ModuleDescriptor` | Метаданные модуля |
| `State` | `ModuleLifecycleState` | Текущее состояние |
| `LastStopReason` | `ModuleStopReason` | Причина последней остановки |
| `AutoStartEnabled` | `bool` | Флаг автозапуска |
| `CreatedAt` | `DateTimeOffset?` | Время первого создания |
| `StartedAt` | `DateTimeOffset?` | Время последнего запуска |
| `StoppedAt` | `DateTimeOffset?` | Время последней остановки |
| `LastHeartbeatAt` | `DateTimeOffset?` | Последний heartbeat |
| `LastActivityAt` | `DateTimeOffset?` | Последняя активность |
| `LastActivity` | `string?` | Описание последней активности |
| `StatusText` | `string?` | Пользовательский текст статуса |
| `StartThreadId` | `int?` | Поток запуска модуля |
| `LastThreadId` | `int?` | Последний наблюдаемый поток |
| `StartCount` | `long` | Всего запусков |
| `RestartCount` | `long` | Всего перезапусков |
| `FaultCount` | `long` | Всего сбоев |
| `LoopCount` | `long` | Всего итераций цикла |
| `AverageLoopMilliseconds` | `double` | Среднее время цикла |
| `MaxLoopMilliseconds` | `double` | Максимальное время цикла |
| `EstimatedLoadPercent` | `double` | Duty cycle 0-100% |
| `LastMemoryBytes` | `long` | Память процесса (опрос каждые 2с) |
| `LastExceptionType` | `string?` | Тип последнего исключения |
| `LastExceptionMessage` | `string?` | Сообщение последнего исключения |
| `Counters` | `IReadOnlyDictionary<string, long>` | Пользовательские счетчики |
| `Details` | `IReadOnlyDictionary<string, string>` | Пользовательские детали |
| `OwnedDisposableCount` | `int` | Зарегистрированные disposable |
| `Uptime` | `TimeSpan?` | Вычислено из времени старта/остановки |

## Перечисления

### ModuleExecutionModel
`MainThread` | `BackgroundWorker` | `Hybrid`

### ModuleRestartPolicy
`Manual` | `OnFault`

### ModuleLifecycleState
`Created` | `Starting` | `Running` | `Stopping` | `Stopped` | `Faulted`

### ModuleStopReason
`None` | `Completed` | `UserRequested` | `RestartRequested` | `ContainerShutdown` | `Faulted` | `PluginUnload`
