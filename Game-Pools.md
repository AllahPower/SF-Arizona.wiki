# Game Pools (SF.Pools)

> [!NOTE]
> Examples using `SF`, native wrappers and `*Args` target the host Runtime API. External plugins use `Context.SF` and `SF.Abstractions` contracts; method names and types may differ. See [Architecture and Compatibility](Architecture-and-Compatibility) for namespaces and [External Plugins](External-Plugins) for Abstractions-only examples.

[Source](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Game/Pools/SFGamePools.cs)

`SF.Pools` aggregates every SA-MP object pool exposed by the framework into a single entry point, plus net-game-level helpers. Prefer pool-specific entry points on `SF` itself (`SF.Players`, `SF.Vehicles`) where they exist - `SF.Pools.Actors`, `.Objects`, `.Pickups`, `.Menus`, `.GangZones`, `.Labels`, `.TextDraws` cover the rest.

## Net-game state

```csharp
if (!SF.Pools.IsAvailable) return;

int state     = SF.Pools.State;        // CNetGame state machine value
bool lan      = SF.Pools.IsLanMode;
int poolsUp   = SF.Pools.InitializedPoolCount;
nint rakptr   = SF.Pools.RakClientPointer;
```

Maintenance:

```csharp
SF.Pools.InitializePools();   // lazy pool init (rarely needed from user code)
SF.Pools.UpdatePlayers();
SF.Pools.ResetAll();          // or ResetPlayers / ResetVehicles / ...
```

## Actors

```csharp
foreach (SFActor actor in SF.Pools.Actors.Enumerate())
{
    SF.Chat.Add($"actor {actor.Id} skin={actor.Skin}");
}

ushort id = SF.Pools.Actors.Find(SF.Players.Local.Ped!);
SF.Pools.Actors.Delete(id);
```

## Objects, pickups, menus, gangzones, labels, textdraws

Every pool exposes the same shape:

```csharp
SF.Pools.Objects.Exists(id);
SF.Pools.Objects.TryGet(id, out SFObject obj);
SF.Pools.Objects.Enumerate();
SF.Pools.Objects.EnumerateIds();
```

Pool-specific helpers (examples):

- `SF.Pools.GangZones.Create(id, l, t, r, b, argb)` / `StartFlashing` / `StopFlashing` / `Delete`
- `SF.Pools.Labels.Create(id, text, argb, pos, drawDistance, behindWalls, attachedToPlayer, attachedToVehicle)`
- `SF.Pools.Menus.CurrentMenu` - id of the currently open menu

## Entities

`SFObject`, `SFPickup`, `SFLabel`, `SFGangZone`, `SFActor`, `SFPed`, `SFMenu`, `SFTextDraw` are lightweight wrappers over the native structs. They re-read memory on every property access so values stay current; `Native` / `NativePointer` is available when you need raw interop.
