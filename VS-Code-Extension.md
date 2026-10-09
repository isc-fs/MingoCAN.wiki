# VS Code extension

The **ISC MingoCAN Flasher** extension builds your firmware and flashes it over CAN without leaving VS Code. Use it while you're writing firmware: change the code, press one key, and the board is running the new build. For everything else (telemetry, data logs, burning bootloaders) use the [desktop app](Getting-Started).

The extension runs the same `can-flasher` engine as the app and the [command line](Command-Line), at the same version.

## How to install it

The extension isn't on the VS Code Marketplace. It ships as a `.vsix` file with every release.

1. Open the [latest release](https://github.com/isc-fs/MingoCAN/releases/latest) and download `vscode-stm32-can-<version>.vsix`.
2. In VS Code, open the **Extensions** panel, click the **⋯** menu, and choose **Install from VSIX…**.
3. Pick the file you downloaded.

Or from a terminal:

```console
$ code --install-extension vscode-stm32-can-<version>.vsix
```

You need VS Code 1.85 or later.

> [!NOTE]
> VS Code does not update sideloaded extensions. When a new MingoCAN release comes out, install the new `.vsix` the same way; it replaces the old one.

## Where to find it

Click the **ISC MingoCAN** icon in the activity bar (the left edge of the window). It opens a sidebar with two views:

**Tools** has every action as a button, in three groups:

| Group | Buttons |
|---|---|
| **Flash** | **Build + Flash**, **Flash without build**, **Re-flash last** |
| **Devices** | **Select adapter…**, **Discover devices**, **Refresh device list**. The group also shows your current adapter and node, for example `pcan: PCAN_USBBUS1 → 0x1`. |
| **Diagnostics** | **Doctor: check environment**, **Session health**, **Read DTCs**, **Clear DTCs**, **Live data…** |

**Devices** lists the adapters this computer can see. Your active adapter is expanded to show the boards on the bus:

- Boards in their **bootloader** appear as `Node 0x1` and so on, with firmware version, product, write protection and reset cause. Right-click one and choose **Flash this device…** to flash that board once, without changing your saved node ID.
- Boards running their **application** appear as `ECU 0x1` or `AMS 0x2`, tagged `app` with their firmware version and uptime. The extension finds them by listening to the health frames they broadcast; it never transmits to do this.

The **status bar** at the bottom carries the same shortcuts: your adapter (click to change it), **Build + Flash**, **Tools**, and a health light such as `ECU` that turns into a warning when a board's app reports a problem. Click the light to re-check.

All commands are also in the Command Palette under **ISC MingoCAN:**.

## How to get set up the first time

VS Code's Welcome page also has a **Get flashing with MingoCAN** walkthrough covering the same steps. It's shown until you've picked an adapter.

1. Open your firmware repo as a folder in VS Code. Most commands need a workspace folder.
2. Wait a moment after the extension starts. It downloads a `can-flasher` that matches its own version (see [The CLI it uses](#the-cli-it-uses)).
3. Plug in your adapter. If the extension finds exactly one, it offers **Use …** in a notification. Otherwise click **Select adapter…** in the Tools view, pick your adapter, then choose **Save to workspace settings (recommended)** or **Save to user (global) settings**.
4. Click **Doctor: check environment** (below) and fix anything it flags.
5. Click **Build + Flash**.

> [!TIP]
> No hardware? Pick **Virtual (in-process loopback)** in **Select adapter…**. It flashes a fake board built into the CLI, which is a good way to check your build settings.

## How to check your setup (Doctor)

1. Click **Doctor: check environment** in the Tools view.
2. Read the report in the **ISC MingoCAN** output channel. Each line is `✓` (fine), `⚠` (warning) or `✗` (blocker).
3. If there's a problem, the notification has a button for the first fix, such as **Select adapter…** or **CLI settings…**.

Doctor checks five things: the CLI runs and matches the extension's version, a workspace folder is open, your adapter is selected and plugged in, a node ID is set, and a firmware file exists (or will be produced by the build).

## How to build and flash

1. Click **Build + Flash** in the Tools view or the status bar, or press **Cmd+Alt+F** (macOS) / **Ctrl+Alt+F** (Windows, Linux).
2. The first time, pick the board in **Which board are you flashing?**: **ECU** (`0x1`), **AMS** (`0x2`), **UDV** (`0x3`) or **Other…**. Your answer is saved as `iscFs.nodeId` in the workspace, so you're only asked once.
3. Watch the notification: building, then flashing sector by sector.
4. On success you'll see something like `flashed <product> v<version> @<git hash> ✓ (2 sector(s), 1 skipped, … ms)`.

If the build fails, compiler errors appear in the **Problems** panel and the full output is in the **ISC MingoCAN** output channel. The notification offers **Show Problems** and **Change build command**.

If the firmware file is named after a board (`ecu.elf`, `ams.hex`, `udv.elf`), the extension offers **Provision as …** after the flash, which also writes that board's node ID and resets it. Click **Skip** for a routine reflash.

> [!WARNING]
> If the board is running its application, flashing first sends it a reboot-to-bootloader trigger that resets it (the **AMS opens its HV relays** first). Have the car on stands. See [Safety](Safety).

## How to flash again without rebuilding

| Button | Shortcut (macOS / Windows, Linux) | What it does |
|---|---|---|
| **Flash without build** | Cmd+Alt+Shift+F / Ctrl+Alt+Shift+F | Skips the build and flashes the firmware file your settings point at. |
| **Re-flash last** | Cmd+Alt+R / Ctrl+Alt+R | Repeats your last flash exactly: same file, same board, no build, no questions. |

**Re-flash last** needs one successful **Build + Flash** first. It's remembered per workspace, even after you reload the window.

## How to read fault codes and health

- **Session health** shows the board's bootloader health record.
- **Read DTCs** prints a table of stored fault codes in the output channel.
- **Clear DTCs** asks for confirmation first, then clears them.
- **Live data…** opens a live chart of the bootloader's live-data snapshot. Each adapter gets its own panel, so you can watch two boards side by side.

These talk to the board's **bootloader**, the same as [Board health](Board-Health) in the app.

> [!WARNING]
> Fault codes are evidence. Read them before you clear them.

## The CLI it uses

The extension doesn't speak CAN itself; every action runs `can-flasher --json`. By default (`iscFs.cliAutoDownload` on) it downloads the `can-flasher` from the GitHub release that matches its own version and keeps it in VS Code's extension storage. That way the extension and the CLI can never drift apart.

- The download is available for macOS on Apple Silicon, Linux (x64 and arm64) and Windows x64. On other machines, or offline, it falls back to the `can-flasher` on your `PATH`.
- If the CLI it ends up using is a different version, you get a warning naming both versions.
- To use your own build instead, run **ISC MingoCAN: Use CLI on PATH (ignore managed download)**. This turns off `iscFs.cliAutoDownload`. To point at a specific file, set `iscFs.canFlasherPath` to its full path; a custom path always wins.

Every command the extension runs, with its full output, is logged in **View → Output → ISC MingoCAN**. Look there first when something goes wrong.

## Settings

Open **Settings** and search for **ISC MingoCAN**.

| Setting | Default | What it's for |
|---|---|---|
| `iscFs.buildCommand` | `cmake -B build -S . && cmake --build build` | Runs from the workspace root before flashing. Empty means no build step. |
| `iscFs.firmwareArtifact` | `**/build/**/*.{elf,hex,bin}` | Path or glob to the firmware file, relative to the workspace root. If several files match, you're asked to pick. |
| `iscFs.nodeId` | *(empty)* | Which board to flash: `0x1` ECU, `0x2` AMS, `0x3` uDV. Asked for and saved if empty. |
| `iscFs.interface` | `slcan` | `slcan`, `socketcan`, `pcan`, `vector` or `virtual` |
| `iscFs.channel` | *(empty)* | `/dev/ttyACM0`, `COM3`, `PCAN_USBBUS1`, `can0`, `0` (Vector). Empty for `virtual`. |
| `iscFs.bitrate` | `500000` | CAN bitrate in bit/s |
| `iscFs.timeoutMs` | `500` | Reply timeout per command, in ms |
| `iscFs.jumpAfterFlash` | `true` | Start the application after flashing. Off leaves the board in the bootloader. |
| `iscFs.requireWrp` / `iscFs.applyWrp` | `false` / `false` | Write-protection policy for the bootloader sector |
| `iscFs.profile` | `false` | Print per-stage timings after a flash |
| `iscFs.canFlasherPath` | `can-flasher` | Path to the CLI. Leave it alone to use the managed download. |
| `iscFs.cliAutoDownload` | `true` | Download and use the version-matched CLI |
| `iscFs.liveDataRateHz` | `10` | Live-data panel update rate (1–50) |
| `iscFs.liveDataWindowSeconds` | `60` | Live-data chart width in seconds (5–600) |

A few details worth knowing:

- If your repo has a `CMakePresets.json` and you haven't changed `iscFs.buildCommand`, the extension builds with your presets instead (`cmake --preset … && cmake --build --preset …`).
- If nothing matches the default artifact glob, the extension looks for any `.elf`, `.hex` or `.bin` in the workspace, lets you pick one, and saves it as `iscFs.firmwareArtifact`.
- Use an `.elf` or `.hex` file. A raw `.bin` has no load address, and the extension has no setting to supply one.

## How to share the build setup with your team (and the desktop app)

Put the build settings in the repo's `.vscode/settings.json` and commit it. Everyone who opens the repo, in VS Code **or** the desktop app, then builds it the same way with no setup.

```json
{
  "iscFs.buildCommand": "cmake --preset Release && cmake --build --preset Release",
  "iscFs.firmwareArtifact": "build/Release/AMS.elf",
  "iscFs.nodeId": "0x2"
}
```

*Example values; use your project's real command and output path.*

The desktop app reads `iscFs.buildCommand` and `iscFs.firmwareArtifact` from this file whenever its **Build directory** (on the **Flash** tab) points at the repo. **Settings → Firmware build** then shows **✓ Using committed config from …**:

![The Firmware build section of the desktop app's Settings, showing that it is using the committed config from the repo's .vscode/settings.json](images/settings-dbc-about.png)
*Settings → Firmware build in the desktop app, picking up a repo's committed `.vscode/settings.json`.*

For the app to use it:

- Make `iscFs.firmwareArtifact` a **real path**, not a glob. The app resolves it against the repo folder but doesn't search for files.
- `{profile}` isn't substituted in the committed values, so the **Release/Debug** switch on the app's **Flash** tab doesn't change them.
- The app ignores `iscFs.nodeId`. In the app you always pick the board yourself with **Target board**.

> [!TIP]
> Your adapter (`iscFs.interface`, `iscFs.channel`) is specific to your laptop. If you commit `.vscode/settings.json`, save the adapter to **user (global) settings** instead, so you don't push your serial port to everyone else.

## Related

- [Flashing over CAN](Flashing-over-CAN)
- [Settings and updates](Settings-and-Updates)
- [Command line](Command-Line)
- [Board health](Board-Health)
- [Safety](Safety)
- [Troubleshooting](Troubleshooting)
- Extension README: [editor/vscode/README.md](https://github.com/isc-fs/MingoCAN/blob/dev/editor/vscode/README.md)
