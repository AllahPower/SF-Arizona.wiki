Главный аргумент модуля - `IModuleContext`. Он принадлежит одному запуску, а не всему времени жизни DLL. Для доступа из `SFModuleBase` используются защищённые `Context` и `Log`.

## Сервисы контекста

| Член | Назначение |
|---|---|
| `Descriptor` | Метаданные текущего модуля |
| `SF` | Общий фасад хоста; GTA и SA-MP разнесены по свойствам |
| `CancellationToken` | Отмена при stop, shutdown или завершении owned run |
| `Log` | Logger с категорией модуля |
| `Assets`, `UserData`, `Config` | Файлы и типизированная конфигурация |
| `Telemetry` | Потокобезопасные показатели текущего запуска |

`SF.Modules` - read-only каталог snapshot-ов. Он не предоставляет модулю административное право загружать произвольные сборки или останавливать соседние плагины.

## Регистрации и работа

`RegisterChatCommand(name, Action<string?>)` регистрирует команду без `/` в имени. Аргумент callback - остаток строки; для пустого остатка возможен `null`. Регистрация привязана к запуску автоматически.

`RegisterAsyncChatCommand(name, Func<string?, CancellationToken, Task>)` учитывает время жизни обработчика и не допускает параллельных вызовов одной регистрации. Не заменяйте его `async void`.

`RegisterDisposable(resource)` передаёт ресурс контексту. Очистка идёт в обратном порядке регистрации на игровом потоке после завершения owned work. Если подписываетесь напрямую через `SF.Samp.Actions`, `SF.Samp.Events`, `SF.Gta.Clock` или другой фасад, зарегистрируйте полученный IDisposable самостоятельно.

`RunBackground(Func<CancellationToken, Task>)` запускает отслеживаемый worker. Перегрузка `Func<Task>` тоже есть, но токен нужно использовать самостоятельно. Detached `Task.Run`, Timer и async void не становятся owned work автоматически.

`InvokeOnMainThreadAsync(Action)` и вариант `Func<T>` выполняют только делегат на игровом потоке. Они учитывают токен модуля и дополнительный токен вызова. Продолжение вызывающего кода не переключается туда неявно.

## Телеметрия

```csharp
Context.Heartbeat("tracking");
Context.SetStatusText("waiting for players");
Context.IncrementCounter("sync.onfoot");
Context.SetDetail("tracked.players", "12");
using (Context.TrackLoop("sample"))
{
    // Короткий синхронный участок, время которого нужно измерить.
}
```

`Heartbeat` сообщает о живом запуске; `ReportActivity` меняет активность без обновления heartbeat. `SetDetail` с пустым значением удаляет поле. `GetSnapshot` возвращает копию текущего состояния. Эти операции thread-safe. Сами по себе они не доказывают, что native callback действительно пришёл или сетевой пакет отправлен.

Не используйте heartbeat на каждой инструкции и не логируйте каждый пакет в обычном режиме. Для горячего пути достаточно счётчиков и периодического агрегированного вывода.

## Где искать конкретный контракт

Сигнатуры находятся в [IModuleContext](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Modules/IModuleContext.cs), [IModuleTelemetry](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Modules/IModuleTelemetry.cs), [ISFMainThread](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/ISFMainThread.cs). Семантику выполнения реализует [ModuleContext](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Modules/Hosting/ModuleContext.cs). Дополнительно: [потоки](Потоки-и-время-жизни), [хранилище](Хранилище-модулей), [события](Работа-с-SFEvents).
