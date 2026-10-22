SFColor находится в `SFSharp.Abstractions`. Это value type с основным uint Argb. SFColors содержит готовые цвета; для работы с ними ссылка на Runtime не нужна.

## Представления

```csharp
using SFSharp.Abstractions;

SFColor accent = SFColor.FromHex("26A69A");
SFColor translucent = accent.WithAlpha(128);
string tagged = accent.Apply("Готово");
Context.SF.Samp.Chat.Add(tagged);
```

Argb имеет порядок AARRGGBB, Rgba - RRGGBBAA. FromHex принимает RRGGBB либо AARRGGBB с допустимым внешним оформлением `#`/`{}`. Восьмизначная строка интерпретируется как ARGB, не RGBA. ToString возвращает `#AARRGGBB`.

SampTag возвращает `{RRGGBB}`. Alpha в такой текстовый tag не входит: WithAlpha не делает inline-текст полупрозрачным. Для API, ожидающего uint, implicit conversion использует Argb.

## Смешивание

```csharp
SFColor mixed = SFColors.Red.Blend(SFColors.Blue, 0.25f);
SFColor half = SFColors.Red | SFColors.Blue;
```

Blend ограничивает weight диапазоном 0..1 и интерполирует каналы. Оператор `|` - сокращение для 50/50 blend, а не bitwise OR двух цветов или объединение style flags. Цепочка `a | b | c` смешивается последовательно и не даёт три равные доли.

Если нужен единый цвет строки и отдельный prefix, передайте SFColor в соответствующую перегрузку Chat.Add вместо ручной вставки tags. В тексте, полученном от внешнего источника, учитывайте уже имеющиеся цветовые tags, особенно при парсинге имён и команд.

Источник: [SFColor и SFColors](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/SFColor.cs), [Chat.Add](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Ui/ISFChat.cs).
