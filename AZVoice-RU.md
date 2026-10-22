AZVoice не является зависимостью SF-Arizona и не имеет встроенной фасады в нынешнем core API. Интеграция вынесена в отдельное расширение ArizonaSDK. Старые примеры IncomingAZVoiceRpcHook, SF.Arizona.SubscribeIncomingAZVoice и EAZVoice относятся к удалённой из ядра реализации.

## Control и audio

Управление голосовыми streams и собственно аудиоданные - разные потоки. Нельзя вывести тип control message только из общего внешнего packet ID или считать generic Receive подписку полным описанием внутреннего голосового пути ASI.

Если extension перехватывает дополнительную native-границу, он публикует копированное observation с source и bit window. Decoder и metadata принадлежат extension, не стандартному RakNet enum. Не создавайте synthetic packet без указания его происхождения, чтобы зрительно заполнить пропуск в debugger.

## Владение

При stop нужно снять managed-регистрации. До unload native provider обязан остановить и дождаться callbacks. Shared API остаётся resident до выхода из игры, но не должен держать делегаты выгруженного модуля.

Аудиозапись может содержать персональные данные. Обычный packet inspector не должен сохранять всё содержимое голоса в диагностический log по умолчанию. Для dataset/recording требуется отдельный явный режим и правила хранения.

Доступные core-контракты: [sources](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Network/SFPacketObservation.cs), [decoders](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Network/ISFPacketParsers.cs). См. [расширения](Расширения-сети), [плагины](External-Plugins), [потоки](Потоки-и-время-жизни). Конкретные форматы и требования версии native voice ASI проверяются по поставке расширения, а не по прежним core examples.
