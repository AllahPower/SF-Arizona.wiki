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

- `src/SF.Abstractions/Interop/RakNet/Packets/Enum/EPacketId.cs`
- `src/SF.Abstractions/Interop/RakNet/Packets/Enum/ERpcId.cs`
- `src/SF.Abstractions/Interop/RakNet/Arizona/Enum/EArizona.cs`
- `src/SF.Abstractions/Interop/RakNet/Arizona/Enum/EArizonaEx.cs`
- `src/SF.Abstractions/Interop/RakNet/Arizona/Enum/EAZVoice.cs`
- `src/SF.Runtime/Networking/RakNet/Rpc/Parsing/RpcParserCatalog.cs`
- `src/SF.Runtime/Networking/RakNet/Packets/Catalog/PacketParserCatalog.cs`

## Полезные исходники

- `src/SF.Runtime/Networking/SFRpc.cs`
- `src/SF.Runtime/Networking/SFRpcParsers.cs`
- `src/SF.Runtime/Networking/SFPacketParsers.cs`
- `src/SF.Runtime/Events/SFEvents.cs`
- `src/SF.Runtime/Events/SFEvents.ParsedRpc.cs`
- `src/SF.Runtime/Events/SFEvents.ParsedPackets.cs`
- `src/SF.Runtime/Modules/Hosting/ModuleContextEventExtensions.cs`
