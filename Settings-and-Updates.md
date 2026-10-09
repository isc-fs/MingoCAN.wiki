# Settings and updates

**Settings** (bottom of the sidebar) holds what you set once and then forget: the bus bitrate, the default board, how your firmware is built, which DBC file goes with which adapter, and the update check. This page goes through every section, where the settings are stored, and how MingoCAN updates itself.

![The top of Settings: Selected adapter, Bus parameters and Firmware build](images/settings.png)
*The top half of Settings. Here the default board is AMS and the firmware repo's committed config is in use.*

There is no **Save** button. Changes are saved automatically a moment after you stop typing.

## The sections

| Section | What's in it |
|---|---|
| [Selected adapter](#selected-adapter) | The adapter you picked in **Adapters** (read-only here) |
| [Bus parameters](#bus-parameters) | Default target board, bitrate, frame timeout |
| [Firmware build](#firmware-build) | Build command, build working directory, built firmware path |
| [DBC files (per-adapter)](#dbc-files-per-adapter) | The `.dbc` file for the current adapter |
| [About](#about) | Versions, update check, repository link, settings file |

## Selected adapter

Shows the adapter and channel you picked in **Adapters**, with its type tag. You can't change it here: click **Change…** to jump to **Adapters**. If nothing is picked, it says *No adapter selected*.

## Bus parameters

Applied to every flash, discover, diagnose, bus monitor, telemetry and data-logs call.

| Field | Default | What it does |
|---|---|---|
| **Default target board** | **UDV 0x3** | The board MingoCAN talks to when a view doesn't ask you. Pick **ECU 0x1**, **AMS 0x2**, **UDV 0x3**, or **Custom** to type any node ID from 0 to 15. |
| **Bitrate (bps)** | `500000` | The CAN bus speed. It must match the car. |
| **Frame timeout (ms)** | `500` | How long to wait for a board's reply to each command (a whole reply, not each CAN frame). |

> [!IMPORTANT]
> Pick the right role for the board. The ECU and the AMS use different reboot-to-bootloader messages, so if the target doesn't match the board, the board won't drop into its bootloader and the flash can't connect.

**Default target board** is the same setting as **Target board** on the Flash view, and **Bitrate (bps)** and **Frame timeout (ms)** are shown there too: change them in either place and both update. **Data logs** keeps its own board choice (AMS by default).

## Firmware build

Tells the **Flash** view how to build your firmware and where to find the result. Set it once per firmware repository.

| Field | Default | What it is |
|---|---|---|
| **Build command** | `cmake --build build --config {profile}` | The command run before flashing |
| **Build working directory** | (empty) | Your firmware repository. The same field as **Build directory** on the Flash view. If empty, the build runs in the firmware file's folder. |
| **Built firmware path** | `build/{profile}/firmware.elf` | The `.elf` or `.hex` file to flash. Use an **absolute** path. |

`{profile}` is replaced by `Release` or `Debug`, depending on the **Build profile** you pick on the Flash view. It works in both the command and the path, so switching Release ↔ Debug switches the whole build.

> [!WARNING]
> The defaults are placeholders, not a recommendation, and they're wrong for most projects. If **Build & Flash** fails straight away with a build error, check these fields first.

### How to set it up for a firmware repository

1. Set **Build working directory** to the repository's folder.
2. Look just under the section's description:
   - If you see **✓ Using committed config from …/.vscode/settings.json**, the repository already defines how to build it. You're done; the values from that file are used when you flash.
   - If not, fill in **Build command** and **Built firmware path** yourself. Test the command in a terminal from the same folder first.

### The committed .vscode config

Team firmware repositories can commit their flashing setup in `.vscode/settings.json`, using the same keys the [VS Code extension](VS-Code-Extension) reads: `iscFs.buildCommand` and `iscFs.firmwareArtifact`. When **Build working directory** points at such a repository:

- Those values are used for flashing **instead of** the **Build command** and **Built firmware path** fields below the notice. Everyone builds the repository the same way, with no setup.
- A relative `iscFs.firmwareArtifact` is resolved against the repository folder.
- The target board is never taken from the repository. It stays your choice on the Flash view.

## DBC files (per-adapter)

![The lower half of Settings: Firmware build, DBC files and About](images/settings-dbc-about.png)
*The lower half of Settings. A DBC is loaded for the current adapter, showing its message and signal counts.*

A `.dbc` file lets the **Bus monitor** turn raw frames into named signals with units (the **Signals** tab). Each adapter-and-channel pair has its own DBC, so a powertrain bus and a body bus can each keep theirs without you re-picking every time you switch.

### How to set a DBC

1. Select the adapter in **Adapters** first. The DBC is tied to it.
2. In **Settings → DBC files (per-adapter)**, click **Browse…** and pick the `.dbc`.
3. The path appears with a count, for example *96 messages · 515 signals*. It loads automatically from now on whenever this adapter is selected.

To remove it, click **Clear**. The small label above the path (for example `SLCAN|/DEV/TTYACM0`, or `VIRTUAL|` in the screenshot) is the adapter-and-channel pair the DBC belongs to.

> [!TIP]
> Switching to a different adapter, or a different channel on the same adapter, switches to that adapter's DBC (or none). If Signals goes empty after you change adapter, that's why.

## About

| Row | What it shows |
|---|---|
| **App** | The installed version, e.g. *ISC MingoCAN v3.1.1* |
| **Bundled `can-flasher`** | The version of the flashing engine inside the app. It always matches the app. |
| **Updates** | **Check for updates**, see below |
| **Repository** | A link to [isc-fs/MingoCAN](https://github.com/isc-fs/MingoCAN) |
| **Settings file** | Where your settings are stored |

The version is also shown under **ISC MingoCAN** at the top of the sidebar.

## Where settings are stored

All of the above (plus a few things other views remember, such as the Bus monitor tab you were on and the Data logs board) lives in one `settings.json` file:

| OS | Folder |
|---|---|
| macOS | `~/Library/Application Support/com.iscracingteam.can-studio/` |
| Windows | `%APPDATA%\com.iscracingteam.can-studio\` |
| Linux | `~/.config/com.iscracingteam.can-studio/` |

> [!TIP]
> If the app is behaving strangely, quit it and delete `settings.json`. Everything goes back to the defaults, and you'll need to pick your adapter and set up the build again.

One setting has no control in the app: how many rows **Bus monitor → Live frames** keeps (5000). To change it, quit the app and edit `all.busMonitor.maxRows` in `settings.json`.

## How updates work

The app checks for a newer release every time it starts, quietly in the background. If you're offline, or the check fails, nothing happens and nothing is blocked.

When a new version is out, a banner appears across the top of the window:

> **Update available — vX.Y.Z** (you have vA.B.C) · What's new · **Install & restart** · **Later**

### How to install an update

1. Finish whatever you're doing. Don't update in the middle of a flash or a log download.
2. Click **Install & restart** in the banner. It shows the download progress, then the app restarts on the new version.
3. Or click **Later** to hide the banner until the next start. **What's new** opens the release notes.

### How to check by hand

1. Open **Settings** and scroll to **About**.
2. Click **Check for updates**.
3. You'll see either *You're on the latest version.* or *vX.Y.Z available.* with an **Install & restart** button.

If an update fails, the banner shows the error with **Retry** and **Dismiss**. You can always download the installer from the [latest release](https://github.com/isc-fs/MingoCAN/releases/latest) and install over the top.

### Things to know

- Every update is signed, and the app checks the signature before installing.
- **macOS:** after an update, macOS may show the "unidentified developer" warning again. Right-click the app → **Open**, as on the first install.
- **Linux `.deb` / `.rpm`:** the update asks for your admin password, because it installs a system package.
- The app only updates itself. The `can-flasher` command line and the VS Code extension don't auto-update; install their new versions from the release page ([Installation](Installation#staying-up-to-date)).

The full mechanism is described in [docs/UPDATES.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/UPDATES.md).

## Related

- [Adapters](Adapters)
- [Flashing over CAN](Flashing-over-CAN): uses the Firmware build settings
- [Bus monitor](Bus-Monitor): uses the DBC files
- [VS Code extension](VS-Code-Extension): shares the committed `.vscode` config
- [Installation](Installation)
- [Troubleshooting](Troubleshooting)
