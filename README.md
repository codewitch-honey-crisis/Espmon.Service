# Espmon.Service

The Espmon hardware monitor service. It is now the only process that touches the hardware: it runs HWKit (so DXGI and the other providers always have the rights they need), owns the serial ports, drives the ESP32s, stores screens and devices, and does the flashing. The Espmon application becomes a client of this service over a named pipe.

The ESP32 side is unchanged. The device protocol is generated from `common/interface.h` (the same header the firmware is built from), and the device protocol code in `SessionController` is the same state machine as before.

The solution is self-contained: the firmware sources, the firmware build scripts and the built firmware all live here.

## Layout

```
Espmon.Service.slnx               solution
Espmon.Service.csproj             the service (Worker SDK, AOT, single file)
Program.cs                        host + EspmonService (BackgroundService)
ControllerThread.cs               the single thread that owns all controller state
Controllers/                      PortController, SessionController, DeviceController,
                                  ScreenController (+ values), ProviderController,
                                  ScreenColors, EspSerialSession, default JSON resources
Pipe/                             PipeServer, ClientConnection, RequestHandler, ProtocolMapper
Protocol/                         service_protocol.h  (app <-> service, htcw_buffers)
                                  generate.py         regenerates the *Buffers.cs files
                                                      (also from common/interface.h)
                                  ServiceFrame.cs     framing shared with the client
Espmon.Service.Client/            client library for the application
HWKit/, Espmon.Json/              copied from the Espmon repository
common/                           interface.h (device protocol) and fonts, shared with the firmware
espmon-esp32/                     ESP32 firmware sources and build_all.ps1
build-esp32.ps1                   rebuilds the firmware when its sources change
firmware/                         firmware build output: boards.zip, boards.json,
                                  FirmwareBuildTimestamp.cs, plus esptool.exe
```

## Building

- Visual Studio 2026 (or the .NET 10 SDK), with `python` on the PATH. `Protocol/generate.py` runs before each build. The generated files are checked in, so `-p:SkipProtocolGeneration=true` builds without python.
- Built firmware lives in `firmware/`. `build-esp32.ps1` and `espmon-esp32/build_all.ps1` write it there:

  | File | Used by the service as |
  |---|---|
  | `boards.zip`, `boards.json` | embedded resources, for flashing (`Espmon.Service.Firmware.boards.zip` / `.json`) |
  | `FirmwareBuildTimestamp.cs` | compiled in; connected devices are checked against it |
  | `esptool.exe` | copied next to the exe; runs the flash |

- Before each build, the project runs `build-esp32.ps1`, as PortDispatcher used to. It rebuilds the firmware only when `espmon-esp32` or `common` changed, and that rebuild needs ESP-IDF. Pass `-p:SkipFirmwareBuild=true` to use what's already in the folder, or `-p:FirmwareDir=<path>` to embed firmware from somewhere else. If the files are missing, the build fails and says so. The checked-in `firmware/` contents match the current firmware build, so the service builds without ESP-IDF as long as you don't touch `espmon-esp32` or `common`.

The data folder (providers.json, `*.screen.json`, `*.device.json`) is the exe's folder unless `espmon.service.config.json` next to the exe says otherwise: `{ "app_path": "C:\\path" }`. This is the same as before.

## How it fits together

- **ControllerThread.** One dedicated thread owns every controller. Serial frames, the 100 ms refresh timer and every pipe request are posted to it, so the controllers need no locks. It is also the `SynchronizationContext` for the async flash/reset code.
- **Controllers.** The abstract/virtual layers (`ControllerBase`, `PortController` vs `LocalPortController`, `SessionController` vs `LocalSessionController`/`ViewSessionController`, `ProviderController` vs `LocalProviderController`) are gone. Each controller is one concrete class. Change notification by `INotifyPropertyChanged` hooks has been replaced: every change goes through a `PortController` method that validates it, checks its revision, saves it, bumps its revision and raises one event. `ViewSessionController` is replaced by `CmdScreenEvaluate`.
- **PipeServer.** Accepts any number of clients on `\\.\pipe\Espmon.Service` (any signed-in local user; remote access is denied). Each client has its own outgoing queue, so a slow client can't stall the controller thread. A client that stops reading is dropped after 4096 queued frames.
- **PortDispatcher** is gone. Its contents now live in this project.

## Protocol

Every message is a 10-byte `frame_header_t` (command, flags, request id, length) followed by an htcw_buffers struct. `service_protocol.h` documents each command next to its request and response types.

- **Requests** carry a client-chosen non-zero request id. The response frames carry the same command and id. Lists are chunked, and every frame except the last has `FrameFlagMore` set. Every response starts with a `status_t`, so you can read the status before you know the full response type.
- **Events** have request id 0. They are sent only for the groups a client subscribed to (`CmdSubscribe`): sessions, session data, screens, devices, providers and flash progress.
- **JSON** is used only where it was already used. Screens and devices travel as the same JSON as their `.screen.json` and `.device.json` files. Everything else is binary.

| Area | Commands |
|---|---|
| connection | `CmdHello`, `CmdSubscribe` |
| HWKit | `CmdHardwareEvaluate` (any query: a path, a `'regex'`, `avg(...)`, ...) returns path/value/unit entries plus the base unit |
| providers | `CmdProviderList`, `CmdProviderSetStarted` |
| screens | `CmdScreenList/Get/Create/Update/Rename/Delete`, `CmdScreenEvaluate` (what a device would show; also takes unsaved JSON for editor previews) |
| devices | `CmdDeviceList/Get/Update/Rename/Delete` |
| sessions | `CmdSessionList/Refresh/Connect/Disconnect/SetScreen`, `CmdSessionFlash`, `CmdSessionReset`, `CmdFirmwareList` |
| events | `EventSessionChanged/Removed`, `EventSessionClear/Screen/Data` (exactly what each device is sent), `EventFlashProgress`, `EventScreenChanged/Removed`, `EventDeviceChanged/Removed`, `EventProviderChanged` |

### Concurrency (two people editing the same screen)

Screens, devices and providers each have a revision. Every change takes a new value from one service-wide counter. The counter is seeded from the clock, so a revision is never reused, not even across restarts. Each `Update`, `Rename`, `Delete` and `SetStarted` request carries the revision the client last saw:

- If it matches, the change is applied and broadcast to everyone, including the sender.
- If it doesn't match, nothing changes. The client gets `ResultConflict` with the current state (`EspmonConflictException.Current` in the client library), so it can show the other person's change, merge, or retry.
- `0` means "overwrite unconditionally". Use it only for deliberate overwrites.

Two writers racing from the same revision: exactly one wins. A device's `screen_index` is runtime state (it changes when someone presses the button on the device), so it is not revisioned. `CmdDeviceUpdate` ignores it; use `CmdSessionSetScreen` instead. Cascades are broadcast too: renaming or deleting a screen changes every device that lists it.

## Using it from the application

Reference `Espmon.Service.Client` (and keep HWKit if you still parse expressions locally in the query editor):

```csharp
await using var service = await EspmonServiceClient.ConnectAsync("Espmon");   // on the UI thread: events arrive there too
await service.SubscribeAsync(ServiceEvents.EventsAll);
service.SessionData += e => preview.Update(e.SerialNumber, e.Data);            // what the device is showing

var (unit, entries) = await service.EvaluateAsync("'^/coretemp/cpu/[0-9]+/core/[0-9]+/load$'");

var screen = await service.GetScreenAsync("CPU");
try
{
    screen = await service.UpdateScreenAsync("CPU", editedJson, screen.Revision);
}
catch (EspmonConflictException ex) when (ex.Current is ScreenResponse current)
{
    // someone else saved first: current.Screen has their version
}
```

Mapping from the old in-process API:

| Before | Now |
|---|---|
| `AppStart` / `AppEnd` (stop and restart the service around the app) | gone: connect and stay connected |
| `PortController.Evaluate(expr)` | `EvaluateAsync(expr.ToString())` |
| `ProviderController.Paths`, `Start()`/`Stop()` | `GetProviderPathsAsync(id)`, `SetProviderStartedAsync(id, on, revision)` |
| `Screens.Add/Remove`, setting screen properties | `CreateScreenAsync` / `DeleteScreenAsync` / `UpdateScreenAsync` (JSON) / `RenameScreenAsync` |
| `ImportScreens` / `ExportScreens` / `ExportScreen` | `ScreenTransfer.ImportAsync` / `ExportAllAsync` / `ExportAsync` (run in the app, which can read the user's files) |
| `Device.Screens`, `Device.Name`, `Devices.Remove` | `UpdateDeviceAsync` (JSON) / `RenameDeviceAsync` / `DeleteDeviceAsync` |
| `session.Connect()/Disconnect()`, `session.ScreenIndex = n` | `ConnectSessionAsync` / `DisconnectSessionAsync` / `SetSessionScreenAsync` |
| `session.FlashAsync(entry, progress)` / `ResetAsync` | `FlashAsync(serial, slug)` / `ResetAsync(serial)` + `FlashProgress` event |
| `FirmwareEntry.GetFirmwareEntries()` | `GetFirmwareAsync()` |
| `ViewSession` screen preview | `EvaluateScreenAsync(name)` or `EvaluateScreenAsync("", unsavedJson)`, polled at the screen's interval |
| `SessionStatusChanged`, `ScreenChanged/Cleared/Data` | `SessionChanged`, `SessionCleared/SessionScreen/SessionData` events |

Sessions are keyed by USB serial number. Device and screen names are case-insensitive, like the files that back them.

## Behaviour changes worth knowing

- A board that doesn't answer ident now stays in `RequiresFlash` (as it did in the app) instead of being disconnected and retried. That way the app can offer to flash it.
- Flashing or resetting is never cancelled because the requesting client disconnects. A session that is flashing is not removed if its port briefly disappears.
- File writes go to a temp file and are then swapped into place.
- Imported single screens drop a trailing `.screen` from the file name as well as `.json`.
- A screen preview built from unsaved JSON starts with empty history, so `past(...)` style functions have no data yet.
