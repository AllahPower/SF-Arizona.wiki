`IModuleContext` belongs to one active module run. `SFModuleBase` exposes it as protected Context and supplies the run-scoped Log. The host's concrete ModuleContext is not a plugin dependency.

## Context members

Descriptor carries metadata, SF provides game services, CancellationToken signals stop, Log supplies module-scoped logging, and Assets/UserData/Config supply storage. Telemetry is thread-safe. `SF.Modules` is a read-only snapshot catalog, not an administration API.

Use `RegisterChatCommand` for synchronous commands and `RegisterAsyncChatCommand` for tracked asynchronous handlers. Names exclude `/`. Async handlers receive cancellation, allow at most one active invocation per registration and are drained before resources are released.

`RegisterDisposable` transfers resource ownership to the run. Direct event registrations must be passed to it. Resources are disposed in reverse order on the game thread after owned work finishes. `RunBackground(token => ...)` tracks worker work and faults; detached tasks are not automatically tracked.

`InvokeOnMainThreadAsync` runs only its delegate on the game thread. It does not move the caller's continuation. Native work after `ConfigureAwait(false)` still needs explicit dispatch.

## Telemetry

Heartbeat records liveness and optional activity; ReportActivity only changes activity. SetStatusText supplies a short dashboard status. IncrementCounter maintains named counts, SetDetail maintains named values, TrackLoop measures a scoped iteration, and GetSnapshot returns the current copied state. None of these confirms server acceptance or actual network delivery.

Use counters and sampled summaries on packet hot paths rather than a file-log line per packet. Keep counter names stable across runs.

Source: [IModuleContext](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Modules/IModuleContext.cs), [telemetry](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Modules/IModuleTelemetry.cs), [runtime implementation](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Modules/Hosting/ModuleContext.cs). See [ownership and threading](Потоки-и-время-жизни).
