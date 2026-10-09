# MingoCAN

MingoCAN is the team's pit-lane tool for the CAN side of the car. It flashes firmware onto a board over CAN, burns the bootloader onto brand-new boards, shows you why a board is unhappy, lets you watch live data from the AMS, ECU and uDV, and pulls the data logs off a board's microSD card without opening anything up. It works with all of the team's cars.

**[Download the latest release](https://github.com/isc-fs/MingoCAN/releases/latest)** · [Installation](Installation) · [Getting started](Getting-Started)

![The MingoCAN desktop app showing the Telemetry cockpit](images/telemetry-cockpit.png)
*The desktop app's Telemetry view, with the AMS, ECU and uDV side by side. Values are sample data.*

## What it is

Every release ships three tools together, at the same version number:

| Tool | What it's for | Page |
|---|---|---|
| **ISC MingoCAN** (desktop app) | The main tool, for macOS, Windows and Linux. Everything on this wiki, with buttons. | [Installation](Installation) |
| **`can-flasher`** (command line) | Scripts, CI and headless bench machines. The app runs the same engine inside it. | [Command line](Command-Line) |
| **ISC MingoCAN Flasher** (VS Code extension) | Build and flash from your editor while you write firmware. | [VS Code extension](VS-Code-Extension) |

> [!NOTE]
> The command-line program is still called `can-flasher`, not `mingocan`. That's on purpose: renaming it would break every script that already uses it.

## I want to…

| I want to… | Go to |
|---|---|
| Install MingoCAN and get my adapter working | [Installation](Installation), then [Adapters](Adapters) |
| Do everything once, start to finish, as a new team member | [Getting started](Getting-Started) |
| Put new firmware on a board | [Flashing over CAN](Flashing-over-CAN) |
| Set up a brand-new board (burn the bootloader, give it a node ID) | [Burn bootloader](Burn-Bootloader) |
| See why a board is unhappy (fault codes, session health) | [Board health](Board-Health) |
| See every frame on the bus, decoded with a DBC | [Bus monitor](Bus-Monitor) |
| Watch live AMS / ECU / uDV data | [Telemetry](Telemetry) |
| Get the data logs off a board | [Data logs](Data-Logs) |
| Change the bitrate, build command, DBC file, or update the app | [Settings and updates](Settings-and-Updates) |
| Script it, or work from a terminal | [Command line](Command-Line) |
| Flash from VS Code | [VS Code extension](VS-Code-Extension) |
| Fix something that isn't working | [Troubleshooting](Troubleshooting) |
| Know what can change a board or move the car | [Safety](Safety) |

## Finding your way around the app

The app has a sidebar on the left, split into **Program** and **Observe**. The split is deliberate: it tells you which views write to the car.

```
Adapters              Pick the CAN adapter & channel   (start here)

PROGRAM               writes to the car
  Flash               Build & flash firmware over CAN
  Burn bootloader     First-boot bootloader via SWD

OBSERVE               mostly listens
  Board health        DTCs & session health
  Bus monitor         Live CAN frames & DBC signals
  Telemetry           Live AMS / ECU / uDV telemetry
  Data logs           Pull microSD car-data logs over CAN

Settings              Defaults, build config, DBC & updates
```

- **Adapters** comes first. Nothing else works until you've picked an adapter here.
- **Program** views put firmware on a board.
- **Observe** views never flash firmware. A few of their buttons do transmit on the bus, though, and two of them change the board. [Safety](Safety) lists every one.
- **Settings** holds the things you set once: bus bitrate, build command, DBC files, and the update check.

The running version is shown under **ISC MingoCAN** at the top of the sidebar.

## The boards

Boards are addressed by a node ID. The app lets you pick them by role:

| Board | Node ID | What it is |
|---|---|---|
| **ECU** | `0x1` | Vehicle control unit |
| **AMS** | `0x2` | Accumulator management system |
| **uDV** | `0x3` | Driverless supervisor |

> [!IMPORTANT]
> A board with a freshly burned bootloader answers as **`0x1`**, the ECU's address, until you give it its own node ID. On a shared bus it collides with the real ECU. Set the node ID when you burn the bootloader; see [Burn bootloader](Burn-Bootloader).

## Safety first

Most of MingoCAN only listens, but some actions write to a board, reset it, or move the car:

- To flash a board that is running its application, MingoCAN sends it a reboot-to-bootloader trigger that resets it — and the **AMS opens its HV relays** first.
- The uDV's **Calibrate steering…** moves the steering motor on its own.
- **Clear DTCs** wipes the stored fault codes, which are your evidence.

Put the car on stands for anything that writes. Read [Safety](Safety) before you use MingoCAN on a live car.

## More reference

This wiki covers the everyday tasks. For the full detail, see the docs in the repository:

- [docs/DESKTOP.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/DESKTOP.md): the app, view by view
- [docs/FLASHING.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/FLASHING.md): flashing, end to end
- [docs/SAFETY.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/SAFETY.md): everything that writes to a board
- [docs/CLI.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/CLI.md): every `can-flasher` command and flag

## Related

- [Installation](Installation)
- [Getting started](Getting-Started)
- [Adapters](Adapters)
- [Safety](Safety)
- [Troubleshooting](Troubleshooting)
