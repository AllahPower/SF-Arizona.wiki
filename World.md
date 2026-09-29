# World (Vehicles & Camera)

> [!NOTE]
> Examples using `SF`, native wrappers and `*Args` target the host Runtime API. External plugins use `Context.SF` and `SF.Abstractions` contracts; method names and types may differ. See [Architecture and Compatibility](Architecture-and-Compatibility) for namespaces and [External Plugins](External-Plugins) for Abstractions-only examples.

## SF.Vehicles

[Source](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Game/Pools/SFVehicles.cs)

```csharp
int count = SF.Vehicles.Count;

if (SF.Vehicles.TryGet(vehicleId, out SFVehicle vehicle))
{
    SF.Chat.Add($"model={vehicle.ModelId} hp={vehicle.Health:F0}");
}

ushort nearestId = SF.Vehicles.GetNearestId();
SFVehicle? nearest = SF.Vehicles.GetNearest();

foreach (SFVehicle v in SF.Vehicles.Enumerate())
{
    // ...
}
```

`SFVehicle` wraps `CVehicle` and exposes model, position, rotation, velocity, health, colors, plate, trailer, occupants, interior and params. `SFVehicleSnapshot` is a lightweight record struct for safe cross-thread reads via `TryGetSnapshot`.

Server-authoritative updates:

```csharp
SF.Vehicles.ChangeInterior(vehicleId, interiorId);
SF.Vehicles.SetParams(vehicleId, isObjective: false, isLocked: true);
```

## SF.Camera

[Source](https://github.com/AllahPower/SF-Arizona/blob/main/src/SF.Runtime/Game/World/SFCamera.cs)

Read-only snapshot of the game camera plus subscriptions to the SA-MP camera RPC stream.

### State

```csharp
if (SF.Camera.IsAvailable)
{
    Vector3 pos    = SF.Camera.Position;
    Vector3 front  = SF.Camera.Front;
    float fov      = SF.Camera.FieldOfView;
    Vector3 lookAt = SF.Camera.GetLookAtPoint(distance: 50f);
}

// Aim-specific state from the local player
byte aimMode      = SF.Camera.AimCameraMode;
Vector3 aimPos    = SF.Camera.AimPosition;
Vector3 aimDir    = SF.Camera.AimDirection;
byte aimZoom      = SF.Camera.AimZoom;
sbyte aspectRatio = SF.Camera.AspectRatio;

SFLocalPlayerCameraTarget target = SF.Camera.Target;   // id + type of aimed target
```

### Server-driven camera events

`SF.Camera` mirrors every server-side camera RPC as both an `IAsyncEnumerable<T>` and an `Action<T>` subscription:

```csharp
using IDisposable sub = SF.Camera.OnSetPosition(rpc =>
    SF.Chat.Add($"camera pos set to {rpc.Position}"));

await foreach (InterpolateCameraRpc rpc in SF.Camera.StreamInterpolate(token))
{
    // triggered every time the server interpolates the camera
}
```

Available streams / subscriptions:

| Event | Stream / Subscribe |
|---|---|
| `SetPlayerCameraPos` | `StreamSetPosition` / `OnSetPosition` |
| `SetPlayerCameraLookAt` | `StreamSetLookAt` / `OnSetLookAt` |
| `InterpolateCamera` | `StreamInterpolate` / `OnInterpolate` |
| `AttachCameraToObject` | `StreamAttachToObject` / `OnAttachToObject` |
| `SetCameraBehindPlayer` | `StreamResetBehindPlayer` / `OnResetBehindPlayer` |
| `ToggleCameraTarget` | `StreamToggleTarget` / `OnToggleTarget` |
| `SetPlayerObjectNoCameraCol` | `StreamDisableObjectCollision` |
| Outgoing `CameraTargetUpdate` | `StreamOutgoingTargetUpdate` |
