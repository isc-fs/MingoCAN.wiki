# Board Health

The **Board health** view asks a board's bootloader how it's doing and which fault codes (DTCs) it has stored. Use it when a board resets unexpectedly, a flash keeps failing, or you want to know whether a board has logged a fault.

![The Board health view with a health snapshot and two DTCs](images/board-health.png)
*Board health: the **Session health** card on top, the **Diagnostic Trouble Codes** table below. Values are from a simulated car.*

Nothing in this view runs in the background. Each button sends one request and shows the answer.

## Before you start

- **Pick an adapter** in [Adapters](Adapters). Without one, the view shows *No adapter selected* and a **Choose adapter →** link.
- **Pick the board.** This view has no board picker of its own. It uses the **Target board** from the [Flash view](Flashing-over-CAN) (the same value as **Settings → Bus parameters → Default target board**). Set it to ECU, AMS or uDV there first.
- **The board must be in its bootloader.** These requests go to the bootloader, not the application. A board running its app won't answer, and you'll see a timeout error. One way to leave a board in its bootloader is to flash it with **Start the app after flashing** turned off.

## How to check a board's health

1. In the sidebar, click **Board health** (under **Observe**).
2. In the **Session health** card, click **Refresh**.
3. Read the table. Click **Refresh** again any time for a new snapshot.

## How to read the stored fault codes

1. In the **Diagnostic Trouble Codes** card, click **Read DTCs**.
2. If the board has none, you'll see *No DTCs logged. ✓*. Otherwise each code gets a row.

> [!TIP]
> DTCs are kept in memory that survives resets and watchdog reboots, but **not a power cut**. Read them before you power-cycle the car, or they're gone.

## How to clear the fault codes

> [!WARNING]
> **Clear DTCs** writes to the board and can't be undone. The codes are evidence: read them, write them down or screenshot them, and only then clear them.

1. Click **Read DTCs** and note what's there.
2. Click **Clear DTCs**.
3. A dialog asks *Clear every DTC entry on the device? This cannot be undone.* Click **Clear** to go ahead, or **Cancel**.
4. The table empties. Click **Read DTCs** later to see whether any codes come back.

## Session health fields

| Field | What it means |
|---|---|
| **Uptime** | How long the bootloader has been running since its last boot, in seconds (and as hours/minutes/seconds) |
| **Reset cause** | Why the board last reset (see below) |
| **Session active** | `yes` if a host currently has a bootloader session open with the board |
| **Valid app** | `yes` if a complete, verified application is in flash. `no` means the bootloader won't start an app: flash one. |
| **WRP protected** | `yes` if the bootloader's own flash sector is write-protected. `yes` is the normal, protected state. |
| **Flash writes** | Lifetime count of flash write operations on this board |
| **DTC count** | How many fault codes are stored |
| **Last DTC code** | The most recently logged fault code |
| **Raw flags** | The status bits behind **Session active** (bit 0), **Valid app** (bit 1) and **WRP protected** (bit 4), in hex. `0x00000013` means all three are set. |

### Reset causes

| Value | Meaning |
|---|---|
| `POWER_ON` | Normal power-up |
| `PIN` | The reset pin (NRST) was pulled, for example by the reset button or a debug probe |
| `SOFTWARE` | The firmware reset itself, for example the reboot-to-bootloader trigger before a flash |
| `IWDG` / `WWDG` | A watchdog fired: the firmware hung or stopped servicing the watchdog. Worth investigating. |
| `BROWNOUT` | The supply voltage dipped too low. Check power and wiring. |
| `LOW_POWER` | Reset from a low-power mode |
| `UNKNOWN` | The cause couldn't be decoded |

## The DTC table

| Column | What it means |
|---|---|
| **Code** | The fault code, in hex |
| **Severity** | `INFO`, `WARN`, `ERROR` or `FATAL` |
| **Count** | How many times this code has been logged (stops counting at 255) |
| **First seen** | Bootloader uptime, in seconds, when it was first logged |
| **Last seen** | Bootloader uptime, in seconds, when it was last logged |
| **Context** | Extra detail whose meaning depends on the code (see below) |

The table holds up to 32 codes. When it's full, the oldest code is dropped to make room.

### Common codes

These are the codes the team's bootloader logs itself. They're defined in the bootloader's [`bl_dtc.h`](https://github.com/isc-fs/stm32-can-bootloader/blob/dev/Core/Inc/bl_dtc.h).

| Code | Severity | Meaning | Context |
|---|---|---|---|
| `0x0010` | ERROR | A flash erase or write failed in hardware | Usually the flash address that failed |
| `0x0020` | WARN | A bootloader session timed out: the host went quiet mid-session (cable pulled, app closed, flash interrupted) | — |
| `0x0030` | WARN | A malformed or out-of-order CAN transport message was rejected | Top byte is the reason: `02` bad header, `03` frame out of sequence, `04` overflow, `05` missing first frame, `06` timeout |
| `0x0040` | WARN | The CAN controller went bus-off and recovered by itself. Points at a bus problem: wiring, termination, or a wrong bitrate somewhere | How many recoveries so far |
| `0x0050` | FATAL | The previous boot crashed (CPU fault, error handler, or CAN failed to start) and the board rebooted itself | Fault reason: `1` hard fault, `2` NMI, `3` memory fault, `4` bus fault, `5` usage fault, `6` error handler, `7` CAN init failed |

For example, the `0x0030` row in the screenshot has context `0x03220201`: the top byte `03` means a frame arrived out of sequence.

A single `0x0020` or `0x0030` after an interrupted flash is not a worry. Repeated `0x0040` bus-off codes, any `0x0010`, or any `0x0050` deserve a closer look.

## From the CLI

The same information is available from the command line:

```bash
can-flasher … --node-id 0x2 diagnose health
can-flasher … --node-id 0x2 diagnose read-dtc
can-flasher … --node-id 0x2 diagnose clear-dtc     # asks first; --yes skips the question
```

See [Command Line](Command-Line) and [docs/CLI.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/CLI.md#diagnose--dtcs-logs-live-data-health).

## Related

- [Flashing over CAN](Flashing-over-CAN)
- [Telemetry](Telemetry)
- [Bus Monitor](Bus-Monitor)
- [Safety](Safety)
- [Troubleshooting](Troubleshooting)
