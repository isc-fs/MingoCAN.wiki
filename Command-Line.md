# Command line

`can-flasher` is MingoCAN's command-line tool. It does what the desktop app does, from a terminal: flash a board, read its faults, watch telemetry, pull data logs. Use it for scripts, CI, a headless bench machine, or when you want output you can pipe into `jq`. If a person is doing the work at the car, the [desktop app](Getting-Started) is usually easier.

This page is a cookbook: one task per section, with the command and what it prints. For every flag, see [docs/CLI.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/CLI.md).

> [!NOTE]
> The program is still called `can-flasher`, not `mingocan`. Renaming it would break every script that already uses it.

## How to install it

1. Open the [latest release](https://github.com/isc-fs/MingoCAN/releases/latest) and download the archive for your machine, for example `can-flasher-v<version>-aarch64-apple-darwin.tar.gz` (macOS, Apple Silicon), `…-x86_64-unknown-linux-gnu.tar.gz` or `…-x86_64-pc-windows-msvc.zip`.
2. Extract it and put `can-flasher` somewhere on your `PATH`.
3. Check it runs:

```console
$ can-flasher --version
can-flasher 3.1.1
```

Your adapter still needs its driver or library. See [Installation](Installation) and [Adapters](Adapters).

## Global flags

Global flags go **before** the command: `can-flasher [GLOBAL FLAGS] <COMMAND> [ARGS]`.

| Flag | What it does | Default |
|---|---|---|
| `-i, --interface` | Adapter type: `slcan`, `socketcan`, `pcan`, `vector` or `virtual` | `slcan` |
| `-c, --channel` | Which adapter: `/dev/ttyACM0`, `/dev/cu.usbmodemNNN`, `COM3`, `PCAN_USBBUS1`, `can0`, `0` (Vector) | — |
| `-b, --bitrate` | CAN bitrate in bit/s | `500000` |
| `--node-id` | Which board: `0x1` ECU, `0x2` AMS, `0x3` uDV (hex or decimal) | depends on the command |
| `--timeout` | Reply timeout in ms, per command (not per CAN frame) | `500` |
| `--json` | Machine-readable output on stdout | off |
| `--verbose` | Trace-level logging | off |

`--node-id` has no single default. `flash`, `logs list` and `logs pull` refuse to run without it. `verify`, `diagnose` and `config` fall back to `0x3`. `discover`, `pit-diag`, `replay`, `adapters` and `logs decode` don't use it.

> [!TIP]
> Every command works with `--interface virtual`: a fake board that lives inside the program. It's the safe way to try a command before pointing it at a car. The sample output on this page comes from the real tool, mostly run against the virtual board; anything else is marked as illustrative.

In the examples below, `…` stands for your adapter flags, for example `--interface pcan --channel PCAN_USBBUS1`.

## How to list adapters

Shows every CAN adapter this computer can see, family by family.

```console
$ can-flasher adapters
SLCAN serial ports:
  (none detected)

PCAN devices:
  (none detected — PCAN-Basic library may be missing)

Vector XL devices:
  (Vector XL Driver Library is currently Windows-only — Linux support planned)

SocketCAN interfaces:
  (SocketCAN is Linux-only)
```

With a CANable plugged in on Linux, the first section reads `/dev/ttyACM0   CANable 2.0 (USB 1d50:606f)`. "Library may be missing" and "none detected" are different problems: the first means install the driver (see [Adapters](Adapters)).

## How to find the boards on the bus

Broadcasts on the bus and lists every board that is **in its bootloader**.

```console
$ can-flasher --interface virtual discover
Node  Proto  FW Version               Git Hash  Product  WRP  Reset Cause
────  ─────  ───────────────────────  ────────  ───────  ───  ───────────
0x03  0.2    NACK UNSUPPORTED (0xFE)  —         —        ✗    POWER_ON
```

On a real board, **FW Version**, **Git Hash** and **Product** show the installed firmware. A board running its application doesn't answer `discover`. To see those, use `pit-diag listen` (below).

## How to flash a board

Programs a firmware file you already have (it doesn't build anything). ELF and HEX files carry their own address. On the car:

```console
$ can-flasher --interface pcan --channel PCAN_USBBUS1 --node-id 0x1 flash build/firmware.elf
```

It shows the target and the image, asks `Continue? [y/N]`, then prints progress sector by sector. Here is the same thing against the virtual board:

```console
$ can-flasher --interface virtual --node-id 0x3 flash firmware.hex --yes
Sector 1: queued for rewrite
Sector 1: erased
Sector 1:   0% (256/131072 B)
…
Sector 1: 100% (131072/131072 B)
Sector 1: verified (crc=0x44DAE322)
Committing metadata…
Done — erased 1 written 1 skipped 0 in 43 ms
Flashed firmware.hex (crc=0x64AD917E, size=26172 B, version=0x00000000).
  sectors: erased=[1], written=[1], skipped=[]
  duration: 43 ms (engine), 44 ms (wall)
  jumped to app at 0x08020000.
```

Variations:

| You want to… | Add |
|---|---|
| Flash a raw `.bin` (it has no address) | `--address 0x08020000` |
| Skip the confirmation prompt (scripts, CI) | `--yes` |
| Rehearse without erasing or writing anything | `--dry-run` |
| Rewrite every sector, even unchanged ones | `--no-diff` (the default `--diff` skips sectors whose CRC already matches) |
| Leave the board in the bootloader afterwards | `--no-jump` |
| Control how a running board is put into the bootloader | `--enter-bootloader auto` (default), `always` or `never` |

`--enter-bootloader auto` first tries to talk to the bootloader. If the board is running its application instead, the tool sends it a reboot-to-bootloader trigger and keeps retrying for a few seconds. `never` fails instead (exit code 4).

> [!WARNING]
> The reboot-to-bootloader trigger resets the board into its bootloader, and the **AMS opens its HV relays** first. Put the car on stands before you flash. See [Safety](Safety).

A dry run is a good way to check a file before you go to the car:

```console
$ can-flasher --interface virtual --node-id 0x3 flash firmware.hex --dry-run
Sector 1: queued for rewrite
Done — erased 0 written 1 skipped 0 in 0 ms
Dry-ran firmware.hex (crc=0x64AD917E, size=26172 B, version=0x00000000).
  sectors: erased=[], written=[1], skipped=[]
  duration: 0 ms (engine), 0 ms (wall)
```

To check what's on a board without writing anything, use `verify` with the same file. It exits `0` on a match and `2` on a mismatch:

```console
$ can-flasher … --node-id 0x1 verify build/firmware.elf
```

More detail, including what to do when it fails: [Flashing over CAN](Flashing-over-CAN).

## How to burn a bootloader and set the node ID (`swd-flash`)

Puts the bootloader on a brand-new board through an ST-LINK, and gives it its node ID in the same step.

```console
$ can-flasher swd-flash CAN_BL.elf --provision ams
$ can-flasher swd-flash --release --provision 0x2      # fetch the latest bootloader release
```

`--provision` takes a role (`ecu`, `ams`, `udv`) or a node ID `0x1`–`0xE`. It needs a bootloader `.elf` built with seed support. An older bootloader, a `.hex` or a `.bin` is refused before anything touches the chip.

> [!IMPORTANT]
> `swd-flash` only exists in builds made with the `swd` feature (`cargo install --path . --features swd`). The archives on the releases page **don't have it**. Most people should use **Burn bootloader** in the desktop app instead; see [Burn bootloader](Burn-Bootloader).

## How to burn a bootloader over USB, no ST-LINK (`dfu-flash`)

New in 3.2.0. Does the same as `swd-flash`, but over the board's own USB port. Put the board in DFU mode first: hold BOOT0 high, connect USB, then reset it.

```console
$ can-flasher dfu-list                                  # boards waiting in DFU mode
$ can-flasher dfu-flash --release --provision ams       # latest bootloader + node ID
$ can-flasher dfu-flash CAN_BL.elf --serial 2056348B5652
```

It always erases the whole chip, reads the image back over USB to verify it, then starts the bootloader. `--no-leave` keeps the board in DFU instead. Set BOOT0 back low afterwards. Like `swd-flash`, it's only in builds with the `swd` feature.

## How to change the node ID of a running board

For a board that already has its bootloader. You type the role; the tool fills in the number, writes it and resets the board.

```console
$ can-flasher … --node-id 0x1 provision ams
```

`--node-id` is the board's **current** address. A brand-new board answers on `0x1`, which is also the ECU's, so do this with only that board on the bus (or use `--node-id 0xF`, the broadcast address, which reaches a lone board whatever its ID).

## How to check a board's health

Read-only snapshot from the bootloader:

```console
$ can-flasher --interface virtual --node-id 0x3 diagnose health
Device health
─────────────
  Uptime         : 0s (0s)
  Reset cause    : POWER_ON
  Session active : no
  Valid app      : no
  WRP protected  : no
  Flash writes   : 0
  DTC count      : 0
  Last DTC code  : 0x0000
  FDCAN recovery : 0
  Max flash op   : 0 ms
  Raw flags      : 0x00000000
```

## How to read and clear fault codes (DTCs)

```console
$ can-flasher --interface virtual --node-id 0x3 diagnose read-dtc
No DTCs logged.

$ can-flasher --interface virtual --node-id 0x3 diagnose clear-dtc --yes
DTC table cleared.
```

> [!WARNING]
> Stored fault codes are evidence. Read them, and save the output, before you clear them. Without `--yes`, `clear-dtc` asks first.

## How to reset a board

Resets immediately, with no prompt. `--mode` is `hard` (default), `soft`, `bootloader` or `app`.

```console
$ can-flasher --interface virtual --node-id 0x3 diagnose reset
Reset issued — mode: hard (NVIC_SystemReset)
```

## How to see if a board's app is alive (`pit-diag listen`)

Decodes the health frames the ECU (`0x704`) and AMS (`0x6CA`) broadcast on their own. It **never sends a frame**, so it's safe on a live car.

```console
$ can-flasher … pit-diag listen --duration-ms 1500
• all pit-diag passive listen (no arm)…
```

Each decoded frame then prints one line, starting with the time since you started, like `[+  1.024s] health …`. Use `--profile ecu`, `ams` or `udv` to decode only one board. Leave out `--duration-ms` to listen until Ctrl-C.

## How to stream full telemetry (`pit-diag enable` / `stream`)

These **transmit**: they arm a board's diagnostic stream.

```console
$ can-flasher … pit-diag stream --profile ams              # arm, decode, disarm on exit
$ can-flasher … pit-diag stream --profile ecu --duration 10 # stop after 10 s
$ can-flasher … pit-diag enable --profile ams               # just arm
$ can-flasher … pit-diag disable --profile ams              # just disarm
```

If the board doesn't answer, you'll see this:

```console
error: arming ams pit-diag stream: no enable ACK from AMS within 2000ms — is it on the bus, with pit-diag firmware?
```

Note the units: `stream --duration` is in **seconds**, `listen --duration-ms` is in **milliseconds**. The uDV has no disarm frame; once armed, it streams until it reboots. More in [Telemetry](Telemetry).

> [!WARNING]
> Arm a stream only with the car on stands. On a live car, use `listen`.

## How to pull data logs off a board

Logs come from the board's microSD card, over CAN. It's read-only: nothing on the card is changed or deleted. The **application** must be running; a board in its bootloader won't answer.

**List the files.** `--node-id` is required (the logs are on the AMS, `0x2`):

```console
$ can-flasher … --node-id 0x2 logs list
 INDEX  NAME               SIZE   MTIME(mono)
0x0003  LOG0003.CSV     1048576        301234
0x8003  IMU0003.BIN     4194304        301234
0x4003  CEL0003.BIN      812044        301234
0xC003  ELE0003.BIN     2097152        301234

4 file(s). mtime is boot-relative (no RTC) — ordering only, not a date.
```

*Layout from the CLI's source; the file names and sizes are illustrative.*

**Pull one file** by the index exactly as `list` prints it. A `.BIN` file is decoded to a `.csv` next to it automatically:

```console
$ can-flasher … --node-id 0x2 logs pull --index 0x4003 --out ./logs/
  CEL0003.BIN … 100% (812044/812044 B)
  saved ./logs/CEL0003.BIN (812044 B)
  decoded -> CEL0003.csv (1500 records)
```

*Illustrative values.*

**Other options:**

| You want to… | Use |
|---|---|
| Pull every file on the card | `logs pull --all --out ./logs/` |
| Keep the `.BIN` without making a `.csv` | add `--no-decode` |
| Decode `.BIN` files you copied off the card by hand (no adapter needed) | `logs decode ./logs/*.BIN` |

```console
$ can-flasher logs decode ./logs/*.BIN
./logs/CEL0003.BIN: 2 records -> ./logs/CEL0003.csv
./logs/CEL0003.BIN: dropped a partial last record (3 B)
./logs/ELE0003.BIN: 3 records -> ./logs/ELE0003.csv
./logs/ELE0003.BIN: dropped a partial last record (10 B)
./logs/IMU0003.BIN: 2 records -> ./logs/IMU0003.csv
```

*Decoded from small test files. "Dropped a partial last record" is normal for a file cut short by a power-off: every whole record is still in the CSV.*

> [!NOTE]
> Transfers run at about 10–20 kB/s, so a 4 MiB file takes 3.5–7 minutes and `--all` on a full card takes 20–35 minutes. The file the AMS is writing right now only appears after the car is power-cycled. See [Data logs](Data-Logs).

## How to record the bus and play it back

`replay record` saves every frame in Linux `candump -l` format. It transmits nothing.

```console
$ can-flasher … replay record --out session.log --duration-ms 10000
$ can-flasher replay run session.log
(1728460000.000100) can0 0x704  8 byte(s)  01 02 03 04 00 00 00 00
(1728460000.012300) can0 0x6CA  8 byte(s)  11 22 33 44 55 66 77 88
— 2 frame(s) total
```

*Frames are illustrative.* Leave out `--duration-ms` to record until Ctrl-C.

## How to read or write a setting in the board's memory (NVM)

The bootloader keeps a small key-value store. `node-id` is a friendly name for key `0x0001`.

```console
$ can-flasher … --node-id 0x3 config nvm read node-id
$ can-flasher --interface virtual --node-id 0x3 config nvm write node-id 0x03
Wrote 1 byte(s) to NVM key 0x0001.
```

Add `--reset` to `write` so a boot-time key such as the node ID takes effect. For changing the node ID, `provision` (above) is simpler.

> [!CAUTION]
> `config nvm format` erases **every** key, including the node ID, and `config ob apply-wrp` can make sectors clearable only by a full chip erase. Read [Safety](Safety) before using either.

## How to use it in a script

Put `--json` before the command for machine-readable output, and branch on the exit code, not on the error text:

```console
$ can-flasher --json adapters
{
  "slcan": [],
  "socketcan": [],
  "pcan": [],
  "vector": []
}
```

Streaming commands such as `pit-diag stream` print one JSON object per line. The full schemas are in [REQUIREMENTS.md](https://github.com/isc-fs/MingoCAN/blob/dev/REQUIREMENTS.md#output-and-ci-integration).

Commands that change a board (`flash`, `provision`, `diagnose clear-dtc`, `config nvm format`) need `--yes` in a script. Without a terminal, the prompt declines on its own and the command stops.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Flash or write error |
| `2` | Verification mismatch |
| `3` | Protection violation: the image touches the bootloader or metadata sector |
| `4` | Device not found / timeout |
| `7` | Write protection not applied (with `--require-wrp`) |
| `8` | Input file error: bad format, missing `--address` on a `.bin`, file not found |
| `9` | Adapter not found, or its driver/library is missing |
| `99` | Anything else: read the error message |
| `130` | Interrupted (Ctrl-C, or a declined prompt) |

`logs list` and `logs pull` without `--node-id` print a clear message but exit with `99`. See [Troubleshooting](Troubleshooting#the-cli-exits-with-code-99).

## Related

- [Flashing over CAN](Flashing-over-CAN)
- [Burn bootloader](Burn-Bootloader)
- [Telemetry](Telemetry)
- [Data logs](Data-Logs)
- [VS Code extension](VS-Code-Extension)
- [Safety](Safety)
- [Troubleshooting](Troubleshooting)
- Full reference: [docs/CLI.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/CLI.md)
