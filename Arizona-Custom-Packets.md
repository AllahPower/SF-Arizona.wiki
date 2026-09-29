# Arizona Custom Packets

## Overview

Arizona RP uses several custom packet families on top of the standard SA-MP and RakNet traffic.

The most important ones currently documented in the project are:

- `220` -> Arizona220
- `221` -> Arizona221
- `252` -> AZVoice

This page is a short technical summary of the reverse-engineering work already reflected in the codebase.

## Packet 220

`220` is the main Arizona custom transport with `uint8 subId`.

In the project it is represented by:

- `EPacketId.ArizonaCef`
- `EArizona`
- `ArizonaPacket220Models.cs`
- `ArizonaPacket220CefParsers.cs`

### What is already known

Several groups of `220` packets are already confirmed and parsed:

- CEF and browser packets from `vorbisFile.dll`
- core gameplay and UI packets from `core.asi`
- mixed utility packets such as route, vehicle, portal, icon and UI-related updates

### Confirmed transport shape

```text
packet 220 -> u8 subId -> payload
```

### Confirmed source modules

- `vorbisFile.dll`
- `core.asi`

### Notes

Not every `220` packet belongs to the same logical subsystem.

Part of the transport is browser-related, part belongs to core gameplay features, and part is handled by feature-specific listeners inside Arizona modules.

## Packet 221

`221` is the extended Arizona custom transport with `uint16 subId`.

In the project it is represented by:

- `EPacketId.ArizonaCefEx`
- `EArizonaEx`
- `ArizonaPacket221Models.cs`
- `ArizonaPacket221Parsers.cs`

### What is already known

`221` is used by the bot and ped subsystem implemented in `libcef.asi`, which in practice behaves as a `libPED` module.

Reverse-engineering confirmed a large part of the `221` subId table and many of their payload layouts.

Covered groups include:

- world ped add and remove
- bot sync packets
- bot movement and vehicle state
- ped appearance and state
- attached object operations
- animation and combat related packets

### Confirmed transport shape

```text
packet 221 -> u16 subId -> payload
```

### Confirmed source module

- `libcef.asi` as `libPED`

### Notes

A large part of the work on `221` was done from the dispatcher downward:

1. find the outer packet dispatcher
2. find the inner subId routing
3. identify each `ReadFromBitStream` path
4. mirror the payload shape in C# records and parsers

Some fields are still intentionally neutral in code if the wire format is confirmed but gameplay semantics are not proven yet.

## Packet 252

`252` is AZVoice.

It is documented separately on the [AZVoice](AZVoice) page.

## Why this matters

The goal of this work is not only naming packets.

The main goal is to reproduce the real wire format precisely enough that:

- packet parsers do not throw on live traffic
- the web debugger shows the correct packet type
- module authors can subscribe to these packets reliably
- future reverse-engineering can continue from a clean base

## Where to look in the code

Main files:

- `src/SF.Abstractions/Interop/RakNet/Arizona/Enum/EArizona.cs`
- `src/SF.Abstractions/Interop/RakNet/Arizona/Enum/EArizonaEx.cs`
- `src/SF.Runtime/Networking/RakNet/Arizona/ArizonaPacket.cs`
- `src/SF.Runtime/Networking/RakNet/Arizona/Models/ArizonaPacket220Models.cs`
- `src/SF.Runtime/Networking/RakNet/Arizona/Models/ArizonaPacket221Models.cs`
- `src/SF.Runtime/Networking/RakNet/Arizona/Parsing/ArizonaPacket220CefParsers.cs`
- `src/SF.Runtime/Networking/RakNet/Arizona/Parsing/ArizonaPacket221Parsers.cs`
- `src/SF.Runtime/Networking/RakNet/Packets/Catalog/PacketParserCatalog.Arizona.cs`

## Current state of the research

The project already contains a substantial amount of confirmed packet work for `220` and `221`.

At the same time, reverse-engineering is still ongoing.

That means:

- confirmed packet names and shapes should be preferred over guesses
- unknown fields may remain neutral until proven
- packet comments should reflect confidence, not assumptions
