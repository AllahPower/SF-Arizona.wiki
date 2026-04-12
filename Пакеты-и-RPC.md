# Система пакетов и RPC

## Что выбрать

Во фреймворке есть два рабочих слоя:

- Raw API через `SF.Rpc`, `SF.Packets`, `SF.Arizona`
- Typed API через `SF.Events`

Raw API подходит, когда нужно читать битовый поток вручную, ловить ещё не описанные пакеты или работать на уровне transport details.

`SF.Events` подходит, когда для пакета или RPC уже есть parser и тебе нужен готовый тип без ручного `BitStreamReader`.

## Архитектура

```text
Incoming RPC:  samp.dll -> IncomingRpcPacketHook -> main-thread dispatcher -> RpcHandlerManager
Outgoing RPC:  samp.dll -> OutgoingRpcPacketHook -> main-thread dispatcher -> OutgoingRpcManager
Incoming Pkt:  RakClient::Receive -> IncomingPacketHook -> main-thread dispatcher -> IncomingPacketManager
Outgoing Pkt:  RakClient::Send -> OutgoingPacketHook -> main-thread dispatcher -> OutgoingPacketManager

AZVoice incoming voice:    AZVoice.asi -> IncomingAZVoicePacketHook -> main-thread dispatcher -> IncomingAZVoiceDataManager
AZVoice incoming control:  AZVoice.asi -> IncomingAZVoiceRpcHook -> main-thread dispatcher -> IncomingAZVoiceControlManager
AZVoice outgoing voice:    RakClient::Send -> OutgoingPacketHook -> main-thread dispatcher -> OutgoingPacketManager
```

Все сетевые события сначала попадают в очередь и затем вызываются на основном потоке.

Фильтры (`SF.Rpc.RegisterIncomingFilter`, `SF.Packets.RegisterOutgoingFilter`, …) выполняются синхронно на hook-потоке и отменяют кадр до попадания в очередь dispatcher-а.

Отправка и внедрение синтетического трафика живут на [`SF.Network`](Сеть) - поверх `CRakClientInterface::Send`/`RPC` и связки `AllocPacket` + `WriteLock`/`WriteUnlock` для rakhook-стиля.

## Разделы

- [Сеть (SF.Network)](Сеть)
- [Работа с сырыми RPC и пакетами](Работа-с-сырыми-RPC-и-пакетами)
- [Работа с SFEvents](Работа-с-SFEvents)
- [Кастомные пакеты Arizona](Кастомные-пакеты-Arizona)
- [AZVoice](AZVoice-RU)

## Основные enum и парсеры

Enum и parser catalog лежат здесь:

- `src/Interop/RakNet/Packets/Enum/EPacketId.cs`
- `src/Interop/RakNet/Rpc/ERpcId.cs`
- `src/Interop/RakNet/Arizona/Enum/EArizona.cs`
- `src/Interop/RakNet/Arizona/Enum/EArizonaEx.cs`
- `src/Interop/RakNet/Arizona/Enum/EAZVoice.cs`
- `src/Interop/RakNet/Rpc/Parsing/RpcParserCatalog.cs`
- `src/Interop/RakNet/Packets/Parsing/PacketParserCatalog.cs`

## Полезные исходники

- `src/SF/Networking/SFRpc.cs`
- `src/SF/Networking/SFRpcParsers.cs`
- `src/SF/Networking/SFPacketParsers.cs`
- `src/SF/Events/SFEvents.cs`
- `src/SF/Events/SFEvents.ParsedRpc.cs`
- `src/SF/Events/SFEvents.ParsedPackets.cs`
- `src/Modules/Core/ModuleContextEventExtensions.cs`
