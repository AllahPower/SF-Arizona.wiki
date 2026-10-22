`Context.SF.Samp.Actions` наблюдает нативную логику SA-MP. Используйте его, когда нужно знать, что сделал клиент со своим состоянием, а не только какие bytes пришли. Эти события не заменяют сетевой trace и не дают серверного подтверждения действия.

## Локальные действия

OnSpawnRequested сообщает о возврате из процедуры запроса spawn. OnSpawnCompleted передаёт bool результата native Spawn. OnClassRequested передаёт индекс класса, OnDeathNotified - факт завершения процедуры уведомления. OnInteriorChanged не подавляет повторный interior ID.

OnVehicleEntryNotified и OnVehicleExitNotified отражают вызовы уведомления, а не гарантированную посадку ped или отправку RPC. Например, native-функция может ничего не отправить для отсутствующего vehicle. OnRestarted - завершение ShutdownForRestart, не универсальное событие любого disconnect.

```csharp
Context.RegisterDisposable(Context.SF.Samp.Actions.OnSpawnCompleted(success =>
    Context.SetDetail("spawn.success", success.ToString())));
```

## Группы observer-ов

| Группа | Наблюдения |
|---|---|
| `Session` | Connection-handler completions, tick-observed state, Connect attempts |
| `RemotePlayers` | Native sync input/cache, состояния, entry/exit/Kill routines |
| `Pools` | Before/after init и reset, включая вложенные resets |
| `TextDraws` | Selection mode, hover, click/cancel notification |
| `Pickups` | Create/delete snapshots, collection notification |
| `Spectating` | Фактическое enabled/target состояние после вызова |

Session.OnStateChanged может пропустить краткое состояние между двумя ticks. Initial - первая наблюдаемая копия, не переход с вымышленного previous state. Connection accepted ещё не означает успешный вход в игровой мир.

В R1 Session.OnConnectAttempt недоступен и выбрасывает [специальное исключение](SA-MP-клиенты). Остальные привязки используют отдельные R1/R3-1/R5-1 entries. Никакой перенос чужого адреса между ревизиями не допускается.

## Remote sync

```csharp
using SFSharp.Abstractions.Samp.Events;

Context.RegisterDisposable(Context.SF.Samp.Actions.RemotePlayers.OnSyncProcessed(
    SFSampSyncKind.OnFoot, sync =>
    {
        Context.IncrementCounter("native.onfoot");
        Context.SetDetail("native.player", sync.After.PlayerId.ToString());
    }));
```

Input - полная inline-копия native decoded structure без packet ID и player ID prefix. Stored - копия доступного cache после обработки. Before/After - client bookkeeping и interpolation targets, не итоговая отрисованная позиция ped. StoredDataChanged сообщает об изменении bytes cache, не о принятии сервером. Старый input может пройти через функцию без обновления cache.

| Вид | Native bytes | Offset позиции |
|---|---:|---:|
| OnFoot | 68 | 6 |
| Vehicle | 63 | 24 |
| Passenger | 24 | 12 |
| Aim | 31 | 13, aim position |
| Trailer | 54 | 2 |

Input может быть пустым при null native argument. Проверяйте Length перед чтением. Методы CopyTo, ReadUInt16/UInt32/Single/Vector3 работают по структуре без создания heap byte[]. Это не формат compressed broadcast packet. NativeTimestamp - аргумент Update, а не гарантированный ID_TIMESTAMP; для aim/trailer и неиспользуемого passenger time он отсутствует.

## UI, pickups и reset

Textdraw ID 65535 означает no hover либо cancel notification. Notification не доказывает ответ сервера. Для pickups различайте исходный lookup ID, разрешённый pool slot и server ID: они не обязаны совпадать.

Событие удаления pickup приходит до удаления, пока snapshot читается. Создание - после вызова. При Pools.Before можно инвалидировать свои кэши ID и handles, но нельзя рекурсивно запускать reset того же наблюдаемого пула.

## Потоки и ошибки

Регистрируйте lazy observers с главного потока и передавайте подписки Context.RegisterDisposable. Обычно callbacks синхронны на native-границе. Вызовы native-функции с чужого потока доставляются позже на главном потоке в виде owned snapshots; такой deferred Before уже не является точкой синхронного изменения native-операции.

Исключение подписчика логируется и не должно ломать original или остальных подписчиков. Не блокируйте callback и не сохраняйте предположения о жизни native pointers. Observers видят будущие вызовы после установки подписки, а не воспроизводят историю.

Источники: [ISFSampActions](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Samp/ISFSampActions.cs), [группы и DTO](https://github.com/AllahPower/SF-Arizona/tree/main/src/SF.Abstractions/Samp/Events), [реализации](https://github.com/AllahPower/SF-Arizona/tree/main/src/SF.Runtime/Samp/Events), [native bindings](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Interop/Offsets/SampObservationOffsets.cs), [ABI tests](https://github.com/AllahPower/SF-Arizona/blob/main/tests/SF.Network.Tests/SampObservationAbiTests.cs), [behavior tests](https://github.com/AllahPower/SF-Arizona/blob/main/tests/SF.Network.Tests/SampObservationBehaviorTests.cs).

English: Actions observes client routine boundaries, not authoritative server actions. Hooks install lazily, subscriptions require the game thread, and off-thread calls are delivered as copied snapshots. Remote Input/Stored are decoded native structures without wire prefixes. Their timestamps, state and cache changes must not be treated as server acceptance or final rendered movement.
