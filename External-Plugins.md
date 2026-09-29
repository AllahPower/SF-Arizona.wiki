# External Plugins / Внешние плагины

External plugins are managed .NET 10 assemblies discovered under `<GameDir>/SF/modules/*/module.json`. They reference **only SF.Abstractions**, implement `ISFModule`, and obtain the host API through `Context.SF`.

Внешний плагин использует только `SF.Abstractions`, реализует `ISFModule` и получает API через `Context.SF`. `SFModuleBase` и статический `SF` относятся к встроенному Runtime. Отдельная DLL не требует регистрации в `Bootstrap/Program.cs`.

## Start from an existing sample / Готовый пример

From the repository root:

```powershell
dotnet build examples/CommandEcho/CommandEcho.Example.csproj -c Release
```

The output is `artifacts/examples/Release/command-echo/`. Copy it into:

```text
<GameDir>/SF/modules/command-echo/
  SF.Example.CommandEcho.dll
  module.json
  ... plugin-owned dependencies, if any ...
```

Do not ship an old `SF.Abstractions.dll` over the host copy in `SF/`. The plugin loader shares the host's Abstractions and logging contract assemblies.

Examples available in [examples/](https://github.com/AllahPower/SF-Arizona/tree/main/examples): HelloWorld, CommandEcho, ConfigCounter, AntiAfkToggle and CefEmitor. The deployment archive does not include them.

## Minimal module / Минимальный модуль

```csharp
using Microsoft.Extensions.Logging;
using SFSharp.Abstractions.Modules;
using SFSharp.Abstractions.Modules.Lifecycle;

[SFModule("my-module", "My Module",
    DefaultEnabled = true,
    ExecutionModel = ModuleExecutionModel.MainThread)]
public sealed class MyModule : ISFModule
{
    private IModuleContext Context => ((ISFModule)this).Context;

    public Task OnStartingAsync()
    {
        Context.Log.LogInformation("Module started");
        return Task.CompletedTask;
    }

    public async Task ExecuteAsync(CancellationToken cancellationToken)
    {
        using IDisposable command = Context.RegisterChatCommand("mycmd", args =>
        {
            Context.IncrementCounter("commands.mycmd");
            Context.SF.Chat.Add(args ?? "hello");
        });

        await Task.Delay(Timeout.Infinite, cancellationToken);
    }
}
```

Lifecycle methods on `ISFModule` are public. Context is valid only for the active run; do not cache it after stop. Default interface methods manage the lifecycle and expose context/logging.

Методы жизненного цикла в `ISFModule` - публичные. Контекст действителен только во время запуска модуля; после остановки нельзя сохранять его и продолжать использовать.

## Project reference / Зависимость проекта

Match the repository's sample settings:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <AssemblyName>MyPlugin</AssemblyName>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="PATH-TO-REPOSITORY/src/SF.Abstractions/SF.Abstractions.csproj">
      <Private>false</Private>
    </ProjectReference>
    <None Update="module.json" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>
</Project>
```

Replace `PATH-TO-REPOSITORY` with the actual relative or absolute path. For a project outside this repository, set the output location yourself; the repository centralizes its own outputs through `Directory.Build.props`.

A direct DLL reference to the current host-compatible Abstractions build is also possible. Do not add a Runtime dependency merely to use its static proxy or native wrappers.

## Manifest / Манифест

Save `module.json` next to `MyPlugin.dll`:

```json
{
  "id": "my-plugin",
  "displayName": "My Plugin",
  "assembly": "MyPlugin.dll",
  "enabledOnStart": true
}
```

Plugin id and module id are distinct: use `my-plugin` for plugin commands and `my-module` for module commands. A plugin can contain several attributed module classes. Module types need a parameterless constructor.

Optional manifest metadata includes `version`, `description`, `author`, `website` and `minHostVersion`; consult [PluginManifest](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Modules/PluginLoading/PluginManifest.cs).

## Load, stop and unload / Управление

```text
/sfs plugins
/sfs plugin-load my-plugin
/sfs start my-module
/sfs stop my-module
/sfs plugin-unload my-plugin
/sfs plugin-reload my-plugin
```

Plugins are discovered at startup. `enabledOnStart` controls their module autostart override.

Stopping only cancels a module run. Unloading also unregisters the plugin's modules and requests collectible AssemblyLoadContext collection. Dispose subscriptions/commands, stop timers and background tasks, and do not retain plugin objects in host/static state. Inspect `sf_arz.log` if unloading reports `AssemblyLoadContextStillAlive`.

Остановка модуля и освобождение DLL - разные операции. Для выгрузки нужно убрать внешние ссылки на делегаты, задачи и типы плагина, а не только завершить `ExecuteAsync`.

## Managed bitstream / Отправка RPC

Inside an active main-thread module, build a complete chat-command RPC payload:

```csharp
using SFSharp.Abstractions.Interop.RakNet;
using SFSharp.Abstractions.Interop.RakNet.BitStream;

var writer = new BitStreamWriter();
writer.WriteStringUInt32Length("/help");
bool sent = Context.SF.Network.SendRpc(
    (int)ERpcId.ServerCommand, writer.AsSpan(), writer.BitLength);
```

`ISFNetwork` takes spans and numeric IDs, not the Runtime builder delegate. Do not keep a bitstream or span across `await`. From background code, switch to the main thread **before** constructing/sending it.

For raw packet subscriptions, use copied `IncomingPacketFrame` / `IncomingRpcFrame` from `SFSharp.Abstractions.Network`. Integer IDs select the public frame overloads. Their data is `ReadOnlyMemory<byte>`; preserve bit offsets when parsing RPC frames.

## Assets and config / Ассеты и конфигурация

- Plugin discovery folder: `<GameDir>/SF/modules/<plugin-folder>/`.
- Default `Context.Assets`: `<GameDir>/SF/<moduleId>/`.
- `Context.UserData`: `<MyDocuments>/GTA San Andreas User Files/SF/<moduleId>/`.
- `Context.Config`: `config.json` inside UserData; use source-generated `JsonTypeInfo<T>`.

Discovery and default asset folders are not the same. A plugin can resolve its own files beside its DLL when necessary; do not assume `Context.Assets` points to the manifest folder.

See [Module Storage](Module-Storage), [Хранилище модулей](Хранилище-модулей) and [Architecture and Compatibility](Architecture-and-Compatibility).
