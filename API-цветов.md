# API цветов

[Исходный код](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/SFColor.cs)

## SFColor

`readonly record struct` для цветов текста SA-MP.

### Создание цветов

```csharp
SFColor red = SFColor.FromRgb(255, 0, 0);
SFColor semiTransparent = SFColor.FromArgb(128, 255, 0, 0);
SFColor fromHex = SFColor.FromHex("FF6495ED");     // AARRGGBB
SFColor fromHex2 = SFColor.FromHex("6495ED");      // RRGGBB (полная альфа)
```

### Применение к тексту

```csharp
string colored = SFColors.Green.Apply("Успех!");
// Результат: "{00FF00}Успех!"

SF.Chat.Add(SFColors.Red.Apply("Ошибка: что-то пошло не так"));
```

### Смешивание

```csharp
// Смешивание 50/50 через оператор
SFColor mixed = SFColors.Cyan | SFColors.Blue;

// Смешивание с весом
SFColor warm = SFColors.Red.Blend(SFColors.Yellow, 0.3f);  // 30% желтого

// Изменение альфы
SFColor faded = SFColors.White.WithAlpha(128);
```

### Свойства

| Свойство | Тип | Описание |
|---|---|---|
| `Argb` | `uint` | Сырое значение ARGB (0xAARRGGBB) |
| `Rgba` | `uint` | Значение RGBA (0xRRGGBBAA) |
| `A`, `R`, `G`, `B` | `byte` | Отдельные компоненты |
| `SampTag` | `string` | Формат SA-MP `{RRGGBB}` |

### Методы

| Метод | Возвращает | Описание |
|---|---|---|
| `Apply(string text)` | `string` | Добавить тег `{RRGGBB}` перед текстом |
| `Blend(SFColor, float)` | `SFColor` | Линейная интерполяция |
| `WithAlpha(byte)` | `SFColor` | Новый цвет с изменённой альфой |

## Предустановки SFColors

| Имя | Hex | Описание |
|---|---|---|
| `White` | `#FFFFFF` | Белый |
| `Black` | `#000000` | Чёрный |
| `Gray` | `#808080` | Серый |
| `LightGray` | `#C0C0C0` | Светло-серый |
| `DarkGray` | `#404040` | Тёмно-серый |
| `Red` | `#FF0000` | Красный |
| `Green` | `#00FF00` | Зелёный |
| `Blue` | `#0000FF` | Синий |
| `Yellow` | `#FFFF00` | Жёлтый |
| `Orange` | `#FFA500` | Оранжевый |
| `Cyan` | `#00FFFF` | Голубой |
| `Purple` | `#800080` | Фиолетовый |
| `Mint` | `#98FF98` | Мятный |
| `Ice` | `#D6F5FF` | Ледяной |
| `Rose` | `#FF6B6B` | Розовый |
| `Sand` | `#F4D03F` | Песочный |
| `Slate` | `#708090` | Серо-синий |

## Паттерны использования

### Чат со смешанными цветами

```csharp
SFColor accent = SFColors.Cyan | SFColors.Blue;
SFColor dim = SFColors.Slate;
SF.Chat.Add($"{accent.Apply("Module")} {dim.Apply("|")} {SFColors.Green.Apply("Running")}");
```

### Заголовки диалогов

```csharp
SFColor headerColor = SFColors.Yellow | SFColors.Sand;
await SF.Dialog.ShowList(
    headerColor.Apply("Заголовок"),
    items,
    $"{SFColors.Cyan.Apply("Колонка1")}\t{SFColors.Cyan.Apply("Колонка2")}"
);
```

### Неявное преобразование в uint

```csharp
uint chatColor = SFColors.Green;  // неявное преобразование в uint (ARGB)
```
