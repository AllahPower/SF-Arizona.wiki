Arizona packet layouts, enums, CEF, linked chat и native adapters вынесены из SF-Arizona в отдельный ArizonaSDK. Установка ядра сама по себе не устанавливает эти возможности. Статического SF.Arizona и Arizona enum в core Abstractions больше нет.

## Почему разделено

Ядро обслуживает стандартный SA-MP и отдаёт raw сообщения неизвестных numeric IDs. Клиентская модификация сама определяет sub-ID layout, текстовую кодировку, модели и точки дополнительного native capture. Такой код не должен попадать в стандартные RakNet enum или GTA world API.

Для конкретного расширения нужны его комплект библиотек и manifest-зависимости. Не копируйте исходники ArizonaSDK в ядро или в свой plugin. Если SDK недоступен публично, по этой wiki нельзя обещать его установку из публичного NuGet. Руководствуйтесь поставкой самого расширения.

## Что остаётся доступным в core

Пакет с неизвестным ID можно наблюдать через Samp.Packets, отправить/эмулировать через Samp.Network и сохранить как raw bytes. Но core не знает, какая длина у sub-ID, где начинается строка и означает ли одно и то же число одинаковый формат в обоих направлениях.

Для структурированного отображения extension регистрирует decoder и metadata. Для отдельной native-границы - observation source с явным именем. DebugWeb выводит соответствующие категории из этих регистраций. Без расширения raw кадр не обязан иметь CEF-вкладку или декодированный payload.

## Разбор CEF и linked chat

CEF-команда, browser event и linked-chat segment - разные форматы. Массив сегментов нужно раскрывать по реальным runtime types/fields, а не показывать только record.ToString с именем массива. DebugWeb поддерживает такое дерево и исходный hex независимо от успеха parser.

Не исправляйте mojibake глобальной заменой кодировки в BitStreamWriter. Стандартные SA-MP строки используют CP1251; конкретный CEF формат может требовать UTF-8. Длина относится к wire bytes, а не string.Length. Неверный length-prefix может повредить дальнейший parse независимо от кодировки.

Входящий packet hook core стоит до outer-wrapper consumption. Но приватный callback внутри стороннего ASI всё равно может требовать отдельный source. Нельзя обещать захват чужих исходящих private packets, которых сервер этому клиенту не пересылает.

См. [расширения сети](Расширения-сети), [DebugWeb](DebugWeb), [BitStream](BitStream). Публичные точки интеграции: [ISFPacketParsers](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Network/ISFPacketParsers.cs), [observation API](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Network/SFPacketObservation.cs). Прежние пути src/SF.Runtime/Diagnostics/DebugWeb и встроенные Arizona parsers не являются актуальным справочником.
