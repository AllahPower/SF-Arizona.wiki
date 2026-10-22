SF-Arizona - managed-ядро для модулей GTA San Andreas и SA-MP. Нативный загрузчик `SF.asi` запускает .NET через hostfxr, а модули получают API через `IModuleContext`. Несмотря на название проекта, Arizona RP и SAMPFUNCS для работы ядра не требуются.

Wiki описывает актуальное состояние поддерживаемой ветки [main](https://github.com/AllahPower/SF-Arizona/tree/main). Версия установленного ядра видна в `/sfd` и логах. Для конкретной сборки проверяйте также её исходный commit: страницы wiki обновляются независимо от DLL.

## С чего начать

Для установки готового мода достаточно [инструкции по установке](Установка). Для собственного C#-плагина начните с [создания проекта](Написание-модулей), затем прочитайте про [manifest и зависимости](External-Plugins) и [время жизни модуля](Модульная-система).

Для запуска нужны GTA SA 1.0 US, распознанный клиент SA-MP и ASP.NET Core Runtime .NET 10 x86. Для разработки C#-плагина нужен .NET 10 SDK. C++-инструменты требуются для сборки нативного загрузчика; Node.js - для сборки DebugWeb, но не для запуска готового плагина.

## Как устроен API

`context.SF.Gta` работает с сущностями, камерой, игровым временем и загруженной коллизией GTA. `context.SF.Samp` предоставляет чат, диалоги, серверные пулы, сопоставление ID, сеть и события клиента. `MainThread`, `Keyboard`, `Loading` и `Modules` находятся на корневом `ISF`.

| Задача | Раздел |
|---|---|
| Разобраться в разделении сборок и совместимости | [Архитектура](Architecture-and-Compatibility), [версии SA-MP](SA-MP-клиенты) |
| Сделать команды, управлять запуском и остановкой | [API модулей](API-модулей), [потоки и ресурсы](Потоки-и-время-жизни) |
| Читать игроков и сущности в зоне стрима | [Игроки](Игроки), [пулы](Игровые-пулы), [сущности](Сущности) |
| Получить raycast, проекцию или игровой tick | [Мир](Мир) |
| Наблюдать RPC и пакеты | [Сеть](Сеть), [сырые кадры](Работа-с-сырыми-RPC-и-пакетами), [типизированные события](Работа-с-SFEvents) |
| Отслеживать действия нативного клиента | [События SA-MP](События-SA-MP) |
| Написать парсер, работать с битами и timestamp | [BitStream](BitStream), [RakNet timestamp](RakNet-timestamp), [расширения сети](Расширения-сети) |
| Настроить хранение, диагностику и сборку | [Хранилище](Хранилище-модулей), [DebugWeb](DebugWeb), [сборка и релизы](Сборка-и-релизы), [ошибки](Диагностика) |

## Границы реализации

Ядро содержит профили SA-MP R1, R3-1 и R5-1. Это не означает поддержку произвольного изменённого `samp.dll`: неизвестный fingerprint отвергается. Подписка на неподтверждённый `Session.OnConnectAttempt` в R1 выбрасывает `SFSampFeatureUnavailableException`.

Нативное событие сообщает о работе клиентской функции, а не о решении сервера. Клиентский пул не является полной базой объектов сервера. Локальная запись в GTA-сущность не даёт власти над сетевым состоянием. Эти различия разобраны на страницах соответствующих API.

Создание своих ped, аренда моделей стриминга и задачи/анимации ped пока не представлены публичным API ядра. Отрисовка ImGui относится к отдельной библиотеке SFUI. Arizona-протокол, CEF, AZVoice и интеграция SAMPFUNCS вынесены в расширения; старые обращения `SF.Arizona` не являются частью нынешнего контракта.

## English documentation

[Installation](Installation), [writing modules](Writing-Modules), [module lifecycle](Module-System), [API reference](Module-API-Reference), [networking](Networking), [players](Players), [world](World), [UI](UI), [storage](Module-Storage), [logging](Logging). New cross-cutting reference pages are listed in the sidebar.

Исходные контракты: [ISF](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/ISF.cs), [ISFGta](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Gta/ISFGta.cs), [ISFSamp](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Samp/ISFSamp.cs). Предыдущая реализация хранится в [legacy/master-outdated](https://github.com/AllahPower/SF-Arizona/tree/legacy/master-outdated) и не служит справочником для текущего API.
