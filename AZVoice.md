AZVoice is optional client-specific integration, now outside the core in ArizonaSDK. SF.Arizona voice subscriptions, EAZVoice and the old Runtime voice hook paths are not current core APIs.

Voice control messages and raw audio are separate streams. One external packet ID does not establish a control layout or prove that generic RakClient capture sees every private ASI callback. An extension can register explicit observation sources, metadata and decoders for additional native boundaries.

Stop/dispose managed registrations and drain native callbacks before unloading their provider. Shared APIs remain resident but must not retain delegates from unloaded implementations. Voice captures can contain personal data; do not enable unrestricted audio logging as ordinary diagnostics.

Use the actual extension distribution for protocol and native-version requirements. The public integration points are [observation sources](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Network/SFPacketObservation.cs) and [decoder registrations](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Abstractions/Network/ISFPacketParsers.cs). See [extension design](Расширения-сети) and [plugin ownership](External-Plugins).
