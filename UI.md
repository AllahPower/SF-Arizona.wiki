# UI (Dialogs, Input, TextDraws, Menus)

> [!NOTE]
> Examples using `SF`, native wrappers and `*Args` target the host Runtime API. External plugins use `Context.SF` and `SF.Abstractions` contracts; method names and types may differ. See [Architecture and Compatibility](Architecture-and-Compatibility) for namespaces and [External Plugins](External-Plugins) for Abstractions-only examples.

## SF.Dialog

[Source](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Ui/SFDialog.cs)

Async-friendly wrapper over SA-MP's dialog system. Every method returns a `Task` that completes when the player clicks a button or the dialog is closed.

```csharp
SFDialogButton button = await SF.Dialog.ShowMessage("Title", "Body text");

(SFDialogButton button, string? text) = await SF.Dialog.ShowInput("Enter name", "Type your name:");

(SFDialogButton button, int selectedIndex) = await SF.Dialog.ShowList(
    "Pick one",
    new[] { "Alpha\t10", "Beta\t20", "Gamma\t30" },
    header: "Name\tValue");
```

`SF.Dialog.Show(DialogStyle, title, text, okButton, cancelButton)` is the generic entry point when you need password or tablist styles. Button captions default to `OkCaption` / `CancelCaption` (settable statics, useful for localization).

Dialogs are serialized - a new dialog waits until the previous one is dismissed, so you can `await` them sequentially without extra coordination.

## SF.Keyboard

[Source](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Ui/SFKeyboard.cs)

```csharp
if (SF.Keyboard.IsKeyDown(VK.F5))
{
    // held - fires every frame you ask
}

if (SF.Keyboard.IsKeyPressed(VK.F5))
{
    // edge - fires once per key press
}
```

`VK` enum mirrors Win32 virtual key codes.

## TextDraws

`SF.Pools.TextDraws` enumerates the active SA-MP textdraws and returns `SFTextDraw` wrappers with a fully typed `CTextDrawData` surface: position, style, model, zoom, selectability, text, and a `TryGetSnapshot` for cross-thread reads.

```csharp
foreach (SFTextDraw td in SF.Pools.TextDraws.Enumerate())
{
    if (td.TryGetSnapshot(out SFTextDrawSnapshot snapshot))
    {
        SF.Chat.Add($"{snapshot.Id} '{snapshot.Text}' @ ({snapshot.X}, {snapshot.Y})");
    }
}
```

Call `SetText` to overwrite the native text buffer, `Draw` to force a redraw.

## Menus

`SF.Pools.Menus` exposes the native menu pool; `SFMenu` wraps one menu with title/header/item accessors, `ActiveRow`, `Show` and `Hide`.

```csharp
if (SF.Pools.Menus.TryGet(menuId, out SFMenu menu))
{
    menu.SetColumnTitle(0, "Items");
    menu.AddItem(0, 0, "First");
    menu.Show();
}
```
