# Players (SF.Players)

> [!NOTE]
> Examples using `SF`, native wrappers and `*Args` target the host Runtime API. External plugins use `Context.SF` and `SF.Abstractions` contracts; method names and types may differ. See [Architecture and Compatibility](Architecture-and-Compatibility) for namespaces and [External Plugins](External-Plugins) for Abstractions-only examples.

[Source](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Game/Players/SFPlayers.cs)

`SF.Players` is the typed façade over SA-MP's player pool. It exposes the local player, remote players, and snapshots of the pool state.

## Pool basics

```csharp
ushort local = SF.Players.LocalPlayerId;
string? name  = SF.Players.LocalPlayerName;
int score     = SF.Players.LocalPlayerScore;
int ping      = SF.Players.LocalPlayerPing;
int connected = SF.Players.GetConnectedCount(includeNpcPlayers: false);

foreach (SFPlayerSnapshot p in SF.Players.EnumeratePlayers())
{
    if (!p.IsConnected || p.IsNpc) continue;
    SF.Chat.Add($"{p.Id} {p.Name} ping={p.Ping}");
}
```

`SFPlayerSnapshot` is a `readonly record struct` with `Id`, `Name`, `Score`, `Ping`, `IsConnected`, `IsNpc`.

## Remote players

```csharp
if (SF.Players.TryGetRemote(playerId, out SFRemotePlayer remote))
{
    SF.Chat.Add($"{remote.Id} dist={remote.DistanceToLocalPlayer:F1} state={remote.State}");
    Vector3? pos = remote.Position;
    SFVehicle? veh = remote.Vehicle;
}
```

`SFRemotePlayer` exposes the reverse-engineered `CRemotePlayer` surface: state, seat, reported health/armour, marker/target state, `SpecialAction`, `HasJetpack`, color, ped and vehicle attachment, and more. `Native` returns the raw pointer when you need to reach into the native struct yourself.

## Local player

```csharp
SFLocalPlayer me = SF.Players.Local;

if (me.IsConnected)
{
    SF.Chat.Add($"weapon={me.CurrentWeapon} action={me.SpecialAction} team={me.Team}");
    SF.Chat.Add($"vehicle={me.CurrentVehicleId} interior={me.CurrentInterior}");
}

me.RequestSpawn();
me.SendChat("/me teleports");
me.SetColor(0xFFFF00FF);
```

Local-specific fields include `CurrentWeapon`, `SpecialAction`, `AimedPlayerId`, `AimedActorId`, `CurrentVehicle`, `LastVehicleId`, `Team`, `HasSpawnInfo`, `IsPassengerDriveBy`, `CurrentInterior`, `IsInRcMode`, plus grouped structs `CameraTarget`, `Head`, `Surfing`, and weapon slot helpers (`GetWeaponAmmo`, `GetWeaponId`).

## Aim helpers

```csharp
ushort? aimedId = SF.Players.GetAimedPlayerId();
SFRemotePlayer? aimed = SF.Players.GetAimedPlayer();
```

Returned from the local player's aim data - useful for HUD-style modules.

## Common pattern: enumerate + act

```csharp
foreach (SFRemotePlayer other in SF.Players
    .EnumeratePlayers(includeNpcPlayers: false)
    .Where(p => p.Id != SF.Players.LocalPlayerId)
    .Select(p => SF.Players.GetRemote(p.Id)))
{
    if (!other.IsConnected) continue;
    // ... your logic
}
```

Note that `SFPlayer`/`SFRemotePlayer` are lightweight wrappers over the pool - they re-read native state on every access, so properties always reflect the latest frame.
