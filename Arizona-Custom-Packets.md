Arizona formats, enums, CEF, linked chat and client-specific native adapters were extracted into the separate ArizonaSDK. They are not bundled core services. Old SF.Arizona calls and Arizona enums in Abstractions are obsolete.

The core preserves unknown numeric packet IDs as raw frames. Optional providers register custom decoders, metadata and explicitly named observation sources. DebugWeb builds extension groups from those registrations; without a provider, unknown traffic remains inspectable as raw bytes rather than receiving guessed sub-IDs or structures.

Install the extension's full package and declare its plugin/API dependencies. Do not link its source files into Runtime or your plugin. Availability of an internal SDK does not imply public NuGet availability.

CEF, linked-chat segments and browser messages have different layouts. Use the correct direction, byte length and encoding. Standard bitstream string helpers use CP1251; a protocol requiring UTF-8 needs explicit UTF-8 encoding. Structured inspection expands objects/arrays; raw inspection remains available when parsing fails.

See [network extension API](Расширения-сети), [DebugWeb](DebugWeb), [bitstreams](BitStream), [parser contracts](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Network/ISFPacketParsers.cs) and [observation sources](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Network/SFPacketObservation.cs).
