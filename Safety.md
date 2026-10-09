# Safety

Most of MingoCAN only listens. This page lists everything that doesn't: what writes to a board, what resets it, what transmits on the bus, and what physically moves the car. Read it before you use MingoCAN on a car, and come back to it whenever you're about to press a button you haven't pressed before.

The sidebar is split on purpose. Everything under **Program** writes firmware. Nothing under **Observe** writes firmware, but a few buttons there still transmit or change board state. They're all listed below.

## Rules of thumb

1. **On stands for anything that writes.** Flashing, burning a bootloader, provisioning, clearing DTCs, resetting a board and calibrating steering all belong on stands, not on a live car.
2. **Opening a view is safe; pressing its buttons may not be.** Opening **Board health**, **Bus monitor** or **Telemetry** only listens. Their **Refresh**, **Read DTCs**, **Clear DTCs**, arm, **⚡ Activate telemetry** and **Calibrate steering…** buttons transmit. **Data logs** is the exception: it talks to the board as soon as you open it (read-only).
3. **The reboot-to-bootloader trigger is a real event.** Flash sends it by default. On the AMS it opens the HV relays before resetting, and any board reset on a car is a real state change.
4. **Read before you erase.** Read DTCs before clearing them. Know what's on a board before you erase its chip.
5. **On the CLI, `--yes` removes the only guard.** Use it in scripts, never at the car.
6. **Live car? Listen only.** In the app, open Telemetry without arming. On the CLI, use `can-flasher … pit-diag listen`, which never sends a frame.

## Quick checklist

| Action | Where | What it does | Asks first? | Car state |
|---|---|---|---|---|
| Flash firmware | **Flash** | Rewrites the application; reboots a running board into the bootloader | No | On stands |
| Burn bootloader | **Burn bootloader** | Erases the whole chip, then writes the bootloader | No | On stands, board on the probe |
| Erase chip | **Burn bootloader → Erase chip** | Wipes everything, including node ID and stored calibration | Yes | On stands |
| Provision node ID | **Burn bootloader → Provision node-id**, post-flash prompt, CLI `provision` | Sets the board's CAN address | CLI and post-flash: yes | On stands |
| Clear DTCs | **Board health → Clear DTCs** | Deletes stored fault codes | Yes | On stands |
| Reset a board | CLI `diagnose reset` | Resets immediately | **No** | On stands |
| NVM write / format | CLI `config nvm` | Changes or erases stored settings | Format: yes | On stands |
| Write protection | CLI `config ob apply-wrp` | Locks flash sectors, resets the board | No | Bench only |
| Arm telemetry | **Telemetry** (Enable … telemetry), **Bus monitor** (⚡ Activate telemetry), CLI `pit-diag enable` / `stream` | Makes boards stream extra frames, adding bus load | Telemetry: yes. Bus monitor and CLI: **no** | On stands |
| Calibrate steering | **Telemetry → uDV → Calibrate steering…** | **Moves the steering** and saves the result on the uDV | Yes | **Car elevated** |
| Pull logs | **Data logs** | Read-only queries to the board (no delete) | No | Read-only, but transmits |

## Firmware flash

**Flash** view · `can-flasher flash`

Writes new application firmware. The bootloader sits in a protected sector that an application flash can't touch, and an image whose linker script tries to is refused. If a flash is interrupted, the board stays in its bootloader rather than running half-written firmware; flash again to fix it.

To flash a board that's running its app, MingoCAN first sends the reboot-to-bootloader trigger (see below), so treat every flash as a board reset.

## The reboot-to-bootloader trigger

**Flash → Advanced options → Reboot a running board into the bootloader** (on by default) · CLI `--enter-bootloader`, `send-raw 0x002 …`

A CAN message on ID `0x002` that tells a running board to reset into its bootloader. The message is different for each board, so only the board you picked as **Target board** reacts.

- **On the AMS it opens the HV relays first**, then resets.
- **The ECU refuses it while the car is in drive.** The ECU tab in [Telemetry](Telemetry) then shows `reboot-to-BL refused (in drive)`. Leave drive or power-cycle. Don't try to force it.
- Any board resetting on a car is a real state change. **This is why flashing belongs on stands.**

## Bootloader burn and chip erase (SWD)

**Burn bootloader** view · `can-flasher swd-flash`

Burning the bootloader **erases the whole chip first**, then writes the bootloader. **Erase chip** does only the erase. Either way the board loses:

- its application,
- its node ID,
- any stored pedal calibration on an ECU.

After **Erase chip** the board is dead on CAN until you burn the bootloader again.

**Guard:** **Erase chip** asks *Erase the entire chip?* and needs **Yes, erase**. **Burn bootloader** doesn't ask.

> [!CAUTION]
> MingoCAN can no longer write a pedal calibration (the feature was removed in v2.12.0). An ECU's stored calibration survives a normal firmware flash, but **not** a chip erase, a bootloader burn, or an NVM format, and there is no way to put it back from MingoCAN.

## Node ID provisioning

- **At bootloader burn, over SWD:** **Burn bootloader → Provision node-id**. Checked before anything is erased: it needs a bootloader `.elf` with seed support (v1.7.0 or later) on an STM32H72x/73x. See [Burn Bootloader](Burn-Bootloader).
- **On a board that's already in use, over CAN:** CLI `can-flasher … provision <role>`, or the *Commission board* prompt after a successful flash. Writes the node ID and resets the board.

A wrong node ID isn't dangerous, but the board then answers on an address you don't expect. Leaving a new board unprovisioned makes it answer as `0x1`, the ECU's address, so it collides with the real ECU on a shared bus.

**Guard:** the CLI asks for confirmation (skippable with `--yes`); the post-flash prompt has a **Skip** button.

## Clearing DTCs

**Board health → Clear DTCs** · `can-flasher diagnose clear-dtc`

Deletes the board's stored fault codes. They're evidence: read them first. See [Board Health](Board-Health).

**Guard:** a confirmation dialog (CLI: skippable with `--yes`).

## Device reset

`can-flasher diagnose reset` (CLI only)

Resets the board **immediately, with no question asked**. Fine on a bench, a real event on a car.

## NVM and option bytes (CLI only)

- **`config nvm write <key> <value>`** writes one stored setting (node ID, CAN bitrate and similar).
- **`config nvm format`** erases **every** stored setting, including the node ID and any stored pedal calibration. It asks first, unless you pass `--yes`.
- **`config ob apply-wrp`** write-protects flash sectors and resets the board. On recent STM32H7 chips the protection can only be removed by a full chip erase, so protecting the wrong sectors can cost you everything on the chip. Leave it to people who know exactly why they need it.

## Arming telemetry

**Telemetry** (**Enable AMS / ECU / uDV / all telemetry**) · **Bus monitor** (**⚡ Activate telemetry**) · CLI `pit-diag enable` / `stream`

Doesn't write anything to storage, but **does transmit**: it tells boards to start streaming their full set of diagnostic frames, which adds real load to the bus.

- **Telemetry** asks *Arm … telemetry stream?* and needs **Yes, arm**.
- **Bus monitor** and the CLI don't ask.
- Disarm with **Disable** / **⏹ Stop telemetry**, or reboot the board. The uDV has no disarm message: once armed it streams until it reboots.

On a live car, don't arm. Watch the frames boards send anyway, or use `pit-diag listen` on the CLI. See [Telemetry](Telemetry).

## Steering calibration (uDV)

**Telemetry → uDV → Calibrate steering…** (appears once the uDV stream is armed)

![The steering calibration confirmation dialog](images/telemetry-udv-calibrate.png)
*The calibration asks "Car elevated?" before anything moves.*

**This moves the car's steering and writes to the uDV.** You turn the wheel fully to each end-stop and back to centre. The uDV then homes the steering motor and sweeps it on its own, and saves the centre, half-range and soft limits in its memory.

Before you click **Yes, calibrate**:

1. **The car is elevated**, with the front wheels off the ground.
2. **Nobody's hands are near the wheel, the steering rack or the wheels** during the automatic sweep.
3. You know where the **Abort** button is. It appears in the dialog while calibration runs.

> [!WARNING]
> Never run steering calibration on a car on the ground. The steering motor moves by itself during the homing and verification sweep.

## Data logs

**Data logs** view · CLI `logs`

Sends read-only queries to the selected board as soon as you open the view and whenever you download. There's no delete, so it can't change what's on the card, but it does put traffic on the bus. See [Data Logs](Data-Logs).

## Full reference

The authoritative list is [docs/SAFETY.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/SAFETY.md) in the repo.

## Related

- [Flashing over CAN](Flashing-over-CAN)
- [Burn Bootloader](Burn-Bootloader)
- [Board Health](Board-Health)
- [Telemetry](Telemetry)
- [Bus Monitor](Bus-Monitor)
- [Data Logs](Data-Logs)
- [Command Line](Command-Line)
