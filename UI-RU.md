Базовое UI ядра - SA-MP чат, диалоги, чтение textdraw/menu state и клавиатура. D3D9/ImGui предоставляется отдельной SFUI, не встроенным static SF API.

## Диалоги

`Context.SF.Samp.Dialog` предоставляет ShowMessage, ShowInput, ShowList. Вызывайте их на игровом потоке. Результаты - SFDialogButton, SFDialogInputResult и SFDialogListResult; это не Runtime tuple API.

```csharp
Context.RegisterAsyncChatCommand("toolslist", async (_, token) =>
{
    var result = await Context.SF.Samp.Dialog.ShowList(
        "Tools", new[] { "First\t10", "Second\t20" }, "Name\tValue");
    token.ThrowIfCancellationRequested();
    await Context.InvokeOnMainThreadAsync(() =>
        Context.SF.Samp.Chat.Add($"Button: {result.Button}, row: {result.SelectedIndex}"), token);
});
```

Проверяйте Button и диапазон SelectedIndex до обращения к исходному массиву: закрытие не означает выбор строки. Публичный контракт не предоставляет произвольный Show(style), настраиваемые static captions или CancellationToken для Show-методов.

В текущей реализации новый локальный dialog завершает прежний pending request; автоматической очереди независимых окон нет. Ответы на host-owned IDs перехватываются и не отправляются серверу как ответы на чужой dialog. Если сервер или другой мод меняет окно, это влияет на ожидающий запрос. Соблюдайте один UI flow и учитывайте закрытие/замену; отмена tracked-команды не добавляет token в ShowInput автоматически.

## TextDraws и menus

`Samp.Pools.TextDraws` поддерживает Exists, EnumerateIds и TryGetSnapshot. Public snapshot содержит копию данных; его чтение не даёт методы SetText/Draw. Меню предоставляют CurrentMenu, Cancelled, Exists и IDs. Старые инструкции про SFTextDraw/SFMenu Runtime wrappers к внешним плагинам не относятся.

Для selection/hover/click есть `Samp.Actions.TextDraws`. ID 65535 означает отсутствие цели/отмену, а notification не подтверждает ответ сервера.

## Клавиатура

`Context.SF.Keyboard.IsKeyDown(byte)` читает удержание; IsKeyPressed - переход в текущем sample. Например, Escape имеет Win32 VK 0x1B. Это sampled query, не эксклюзивное владение вводом и не отмена игрового hotkey. Чтение thread-safe, отдельные вызовы могут видеть разные samples.

Если окно SFUI захватывает курсор/ввод, используйте правила его input ownership. Не вызывайте private SAMP mouse offsets из модуля параллельно с UI-библиотекой.

Источники: [dialog contract](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Ui/ISFDialog.cs), [dialog runtime](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Ui/SFDialog.cs), [textdraw contract](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Samp/ISFTextDraws.cs), [keyboard](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Ui/ISFKeyboard.cs).
