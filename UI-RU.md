# UI (диалоги, ввод, TextDraw, меню)

> [!NOTE]
> Примеры с `SF`, нативными обёртками и `*Args` используют host API Runtime. Для внешнего плагина используйте `Context.SF` и контракты `SF.Abstractions`; методы и типы могут отличаться. Актуальные namespace и границы API: [архитектура и совместимость](Architecture-and-Compatibility). Примеры без зависимости от Runtime: [внешние плагины](External-Plugins).

## SF.Dialog

[Исходник](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Ui/SFDialog.cs)

Async-обёртка над диалоговой системой SA-MP. Каждый метод возвращает `Task`, который завершается, когда игрок нажимает кнопку или диалог закрывают.

```csharp
SFDialogButton button = await SF.Dialog.ShowMessage("Title", "Body text");

(SFDialogButton button, string? text) = await SF.Dialog.ShowInput("Enter name", "Type your name:");

(SFDialogButton button, int selectedIndex) = await SF.Dialog.ShowList(
    "Pick one",
    new[] { "Alpha\t10", "Beta\t20", "Gamma\t30" },
    header: "Name\tValue");
```

`SF.Dialog.Show(DialogStyle, title, text, okButton, cancelButton)` - общий метод для password / tablist-стилей. Подписи кнопок по умолчанию берутся из `OkCaption` / `CancelCaption` (статические поля, удобно для локализации).

Диалоги сериализованы - новый ждёт закрытия предыдущего, поэтому их можно `await`-ить последовательно без ручной координации.

## SF.Keyboard

[Исходник](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Ui/SFKeyboard.cs)

```csharp
if (SF.Keyboard.IsKeyDown(VK.F5))
{
    // удерживается - срабатывает каждый кадр
}

if (SF.Keyboard.IsKeyPressed(VK.F5))
{
    // фронт - срабатывает один раз на нажатие
}
```

Энам `VK` повторяет Win32 virtual key codes.

## TextDraw

`SF.Pools.TextDraws` перечисляет активные textdraw-ы SA-MP, `SFTextDraw` раскрывает типизированный `CTextDrawData`: позиция, стиль, модель, zoom, selectability, текст, плюс `TryGetSnapshot` для кросс-потокового чтения.

```csharp
foreach (SFTextDraw td in SF.Pools.TextDraws.Enumerate())
{
    if (td.TryGetSnapshot(out SFTextDrawSnapshot snapshot))
    {
        SF.Chat.Add($"{snapshot.Id} '{snapshot.Text}' @ ({snapshot.X}, {snapshot.Y})");
    }
}
```

`SetText` перезаписывает нативный текст, `Draw` форсит перерисовку.

## Menu

`SF.Pools.Menus` даёт доступ к пулу меню; `SFMenu` оборачивает отдельное меню: title/header/items, `ActiveRow`, `Show` и `Hide`.

```csharp
if (SF.Pools.Menus.TryGet(menuId, out SFMenu menu))
{
    menu.SetColumnTitle(0, "Items");
    menu.AddItem(0, 0, "First");
    menu.Show();
}
```
