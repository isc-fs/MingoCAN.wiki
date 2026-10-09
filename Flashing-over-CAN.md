# Flashing over CAN

The **Flash** view builds your firmware and writes it to a board over the CAN bus, with no cables to move. Use it every time you want new application code on the ECU, AMS or uDV.

![The Flash view, set up to flash the AMS](images/flash.png)
*The Flash view: build profile, build directory, target board and bus settings, then the two flash buttons.*

## Before you start

Check these once before your first flash:

1. **An adapter is selected.** If the view shows *No adapter selected*, click **Choose adapter →** and pick one. See [Adapters](Adapters).
2. **The board already has the CAN bootloader.** Flash talks to the bootloader. A brand-new board has nothing listening on the bus and needs [Burn Bootloader](Burn-Bootloader) over SWD first. You only do that once per board.
3. **The build settings point at your firmware.** Set the build command and built firmware path once per firmware repo in **Settings → Firmware build**, or let the repo's committed VS Code settings supply them (see [Where the build settings come from](#where-the-build-settings-come-from)).
4. **The car is on stands.** Flashing a running board sends a reboot trigger that resets it, and on the AMS that opens the HV relays first. See [Safety](Safety).

> [!WARNING]
> The default build command (`cmake --build build --config {profile}`) and firmware path (`build/{profile}/firmware.elf`) are placeholders. They are wrong for most projects. If Flash fails straight away with a build error, this is almost always why.

## How to build and flash a board

1. In the sidebar, click **Flash** (under **Program**).
2. Under **Build profile**, pick **Release** or **Debug**.
3. In **Build directory**, type the path to your firmware repo or click **Browse…**. This is the folder the build command runs in, usually the project root.
4. Under **Target board**, click the board you're flashing: **ECU 0x1**, **AMS 0x2** or **uDV 0x3**. Use **Custom** only for a board on a non-standard node ID.
5. Check **Bitrate (bps)** (normally `500000`) and **Frame timeout (ms)** (normally `500`).
6. Click **Build & Flash**.
7. Watch the progress line and the log. When it finishes you'll see a green **Done.** banner.
8. If a dialog asks whether to commission the board, click **Skip** for a routine reflash. See [The "Commission board" prompt](#the-commission-board-prompt).

With the default options the board is already running the new firmware when the banner appears.

## How to reflash without rebuilding

If the firmware file on disk is already the one you want (for example, you built it in your editor):

1. Set **Target board** as above.
2. Click **Flash (skip build)**.

MingoCAN skips the build step and flashes the existing file. Sectors that haven't changed are skipped, so a reflash after a small change is much faster than a first flash.

## What you'll see

![Flash in progress, 73% through](images/flash-progress.png)
*While flashing: the current step, an overall percentage, a progress bar, and the live log.*

- **The status line** shows what's happening right now, for example `writing sector 3: 37%`, with the overall percentage on the right.
- **The progress bar** counts only the sectors that need writing. Skipped sectors don't count.
- **The log** shows the build output followed by every flash step (`[plan]`, `[erase]`, `[write]`, `[verify]`, `[commit]`, `[done]`). It's the same output the CLI prints. Click **Copy log** to paste it into a chat or issue.

![A finished flash with the success banners](images/flash-done.png)
*Finished: the green tick, the **Done.** summary (sectors written and skipped, time, CRC, size) and, if you accepted it, the provisioning result.*

If something goes wrong, the status line turns red with a cross and a red banner shows the error. See [When it fails](#when-it-fails).

### What happens during a flash

| Step | What it does |
|---|---|
| Build | Runs your build command, with `{profile}` replaced by `Release` or `Debug` |
| Load | Reads the `.elf` or `.hex` and works out which flash sectors it covers |
| Connect | Opens a bootloader session with the target board |
| Diff | Asks the board for each sector's CRC and skips sectors that already match |
| Erase + write | Rewrites only the sectors that changed |
| Verify | Reads back each written sector's CRC |
| Commit | Checks the whole image so the bootloader marks the app as valid |
| Jump | Starts the new application |

## The form, field by field

| Field | What it does |
|---|---|
| **Build profile** | **Release** or **Debug**. Replaces `{profile}` in both the build command and the firmware path, so one click switches the whole build. |
| **Build directory** | Where the build command runs. If left empty, it runs in the firmware file's folder. |
| **Target board** | Which board to flash. This decides the node ID MingoCAN talks to *and* which reboot-to-bootloader message it sends. The ECU and AMS each listen for a different message, so if the role doesn't match the board, the board ignores the trigger and the connect times out. |
| **Bitrate (bps)** | The CAN bus speed. Must match the car (normally `500000`). |
| **Frame timeout (ms)** | How long to wait for each reply from the board. |

> [!NOTE]
> **Target board**, **Bitrate** and **Frame timeout** are the same values as **Settings → Bus parameters**. Changing them here changes them there too, and [Board Health](Board-Health) uses the same target board.

### Advanced options

Click **Advanced options** to open them. Leave them alone unless you have a reason; five of the six are on by default.

| Option | Default | What it does |
|---|---|---|
| **Skip unchanged sectors** | on | Only rewrites sectors whose contents changed. Much faster reflashes. |
| **Verify each sector after writing** | on | Reads each sector's CRC back and compares it. |
| **Confirm the whole image at the end** | on | Final whole-image CRC check, so the bootloader marks the new app as valid. |
| **Start the app after flashing** | on | Boots straight into the new firmware. Turn off to leave the board in its bootloader. |
| **Reboot a running board into the bootloader** | on | If the board is running its app, sends the reboot trigger so you don't need to press reset. |
| **Dry run — no erases or writes** | off | Runs the whole process but sends no erase or write commands. A rehearsal. |

## The "Commission board" prompt

When **Target board** is ECU, AMS or uDV (not **Custom**), a note under the form says you'll be asked about commissioning. After a successful flash a dialog appears: *Commission this board as AMS?* (or ECU / uDV).

- **Commission as …** writes that role's node ID into the bootloader's memory and resets the board.
- **Skip** leaves the node ID as it is. Choose this for a routine reflash.

> [!TIP]
> The reliable way to give a new board its node ID is at bootloader burn time: **Burn bootloader → Provision node-id**. See [Burn Bootloader](Burn-Bootloader). Use the post-flash prompt only if you know you need it.

## Where the build settings come from

Normally Flash uses the **Build command** and **Built firmware path** from **Settings → Firmware build**. Use an **absolute** path for the firmware file; a relative one is not resolved against the build directory.

If the **Build directory** contains a committed `.vscode/settings.json` with `iscFs.buildCommand` and/or `iscFs.firmwareArtifact` (the keys the [VS Code extension](VS-Code-Extension) uses), **the repo's values win** over the app's Settings:

- The log starts with `[info] build config from …`, and **Settings → Firmware build** shows *✓ Using committed config from …*.
- A relative `iscFs.firmwareArtifact` is resolved against the build directory and does **not** get `{profile}` substituted.
- The target board is never taken from the repo. You always pick it in **Target board**.

This means that if a firmware repo has its config committed, you only need to point **Build directory** at it.

### Firmware file formats

| Format | In the app | Notes |
|---|---|---|
| `.elf` | Yes | Load address is in the file |
| `.hex` | Yes | Load address is in the file |
| `.bin` | **No** | CLI only, because a `.bin` has no load address: `can-flasher … flash --address 0x08020000 firmware.bin`. The app rejects a `.bin`. See [Command Line](Command-Line). |

## When it fails

### "Pick an adapter in the Adapters view first."

No adapter is selected. Go to [Adapters](Adapters) and pick one with a channel.

### "Set a firmware artifact path in Settings first."

Fill in **Settings → Firmware build → Built firmware path**, or point **Build directory** at a repo with a committed `iscFs.firmwareArtifact`.

### The build fails before anything reaches the board

Your build command or build directory is wrong. Run the same command in a terminal from the same folder and fix it there first.

### Connect times out

The board didn't answer the bootloader. Work down this list:

1. **Wrong target board.** Check **Target board** matches the board you're connected to. A freshly burned board that was never provisioned answers as **0x1** (the ECU's address), whatever board it really is.
2. **The board is running its app and the reboot option is off.** Turn on **Reboot a running board into the bootloader** under **Advanced options**.
3. **The ECU refused the reboot.** If the car is in drive, the ECU declines the trigger on purpose. The [Telemetry](Telemetry) ECU tab shows `reboot-to-BL refused (in drive)`. Leave drive or power-cycle, then try again.
4. **The board ignores the reboot trigger.** Some firmware doesn't act on it (MingoCAN has no uDV-specific trigger yet, for example). Click **Flash (skip build)**, then, while MingoCAN is still trying to connect (it retries for several seconds), press the board's reset button (NRST) or power-cycle it. The bootloader answers for a short window after reset.
5. **Wiring or bus.** The adapter isn't connected to that board, or is on the wrong bus.
6. **Bitrate.** Check **Bitrate (bps)** against the car.
7. **No bootloader.** The board has never had one. Use [Burn Bootloader](Burn-Bootloader).

> [!TIP]
> From the CLI, `can-flasher … discover` lists every board currently sitting in its bootloader, with its node ID. It's the quickest way to check which address a board answers on. See [Command Line](Command-Line).

### Protection violation

Your firmware's linker script places code in the bootloader's own sector. MingoCAN refuses to write it rather than break the bootloader. Fix the linker script so the application starts at `0x08020000`.

### It flashed, but the app isn't running

- If **Start the app after flashing** was off, the board is waiting in its bootloader. That's fine; flash again with it on, or power-cycle.
- If it was on, the image may not have been marked valid. Flash again with **Confirm the whole image at the end** on.

### A flash was interrupted

The board stays in its bootloader rather than running half-written firmware. Just flash again. Nothing is bricked: the bootloader lives in a protected sector that an application flash never touches.

For the full reference, see [docs/FLASHING.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/FLASHING.md).

## Related

- [Burn Bootloader](Burn-Bootloader)
- [Adapters](Adapters)
- [Settings and Updates](Settings-and-Updates)
- [VS Code Extension](VS-Code-Extension)
- [Command Line](Command-Line)
- [Safety](Safety)
- [Troubleshooting](Troubleshooting)
