Managed `BitStreamWriter` и `BitStreamReader` находятся в `SFSharp.Protocol.BitStream`, сборка `SF.Protocol`. Они работают с wire-битами RakNet, а не с адресами игры. Наличие слова managed не означает отсутствие unsafe: reader хранит указатель и требует соблюдения времени жизни буфера.

## Построение RPC

Следующий фрагмент выполняется на игровом потоке и отправляет команду через стандартный RPC:

```csharp
using SFSharp.Abstractions.Network.Protocol;
using SFSharp.Protocol.BitStream;

var writer = new BitStreamWriter();
writer.WriteStringUInt32Length("/help");
bool submitted = Context.SF.Samp.Network.SendRpc(
    (int)SampRpcId.ServerCommand, writer.AsSpan(), writer.BitLength);
```

Для packet в начале writer нужно записать ID; для SendRpc ID передаётся отдельно. `BitLength` - число использованных бит, `ByteLength` - округлённое число байт. `AsSpan` не делает копию, `ToArray` делает. Новая запись может увеличить backing buffer и сделать прежний span неактуальным.

Writer - ref struct с собственным byte[] и расширением capacity. Некоторые операции также создают промежуточные массивы. Его нельзя объявлять полностью allocation-free recorder или разделять между потоками. Создавайте writer для конкретного сообщения и не переносите ref struct/span через await.

## Чтение с битовым окном

В unsafe-методе можно разобрать RPC, сохранив pin на всё время работы reader:

```csharp
fixed (byte* data = frame.Data.Span)
{
    var reader = new BitStreamReader(data, frame.DataBitOffset, frame.DataBitLength);
    // Чтение только полей известного вам wire-формата.
}
```

Для такого кода требуется AllowUnsafeBlocks. Конструктор reader от ReadOnlySpan не закрепляет managed-массив на всё время жизни reader автоматически. Не используйте его на перемещаемой GC памяти без внешнего pin. Span от stackalloc остаётся допустимым только в пределах своего stack lifetime.

У входящего packet нет RPC DataBitOffset. Для timestamp-варианта используйте PacketData/PacketDataBitLength либо исходный frame и явный offset, но не оба сдвига сразу.

## Кодировка

Строковые методы с UInt8/UInt16/UInt32 length используют Windows-1251. Length prefix относится к закодированным байтам, а не UTF-16 Length. Выбирайте метод по протоколу, проверяйте допустимый максимум до записи; узкий prefix не делает длинную строку корректной автоматически.

UTF-8 payload стороннего CEF-протокола нужно кодировать явно через Encoding.UTF8, а затем записывать нужные протоколу длину и bytes. Произвольная замена CP1251 на UTF-8 в стандартном SA-MP формате приведёт к неверному русскому тексту. Строка с RakNet Huffman compression также не равна обычной length-prefixed строке.

## Проверка своих форматов

Сначала зафиксируйте независимый hex fixture и точную длину в битах, затем проверьте writer output и обратное чтение. Round-trip reader/writer сам по себе может скрыть одинаковую ошибку с обеих сторон. Разделяйте incoming и outgoing sync layouts.

Источники: [writer](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Protocol/BitStream/BitStreamWriter.cs), [reader](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Protocol/BitStream/BitStreamReader.cs), [Samp reader](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Protocol/BitStream/SampBitStreamReader.cs), [contract tests](https://github.com/AllahPower/SF-Arizona/tree/main/tests/SF.Network.Contracts.Tests).

English: bitstreams belong to SF.Protocol, preserve valid bit windows, use Windows-1251 in the standard string helpers and require explicit UTF-8 for protocols that specify it. The reader is pointer-backed; pin managed storage for its whole lifetime. Ref structs cannot survive await, and the writer is not allocation-free.
