# Troubleshooting

Something isn't working. Find the symptom below; each one gives the usual cause and the fix, most likely first. Most problems come down to three questions: is the adapter really there, is the board powered and on that bus, and is the board running its **bootloader** or its **application**?

![The Adapters view listing a CANable, a PCAN adapter and the virtual adapter](images/adapters.png)
*Start at **Adapters**. If your adapter isn't in this list, nothing else will work.*

## My adapter isn't detected

**Cause:** the app hasn't looked again since you plugged it in, or the adapter's driver or library is missing.

**Fix:**

1. In **Adapters**, press **⟳**. The list doesn't update on its own; it only checks when the view opens and when you refresh.
2. Check the driver for your adapter:
   - **PCAN on macOS:** install the MacCAN `libPCBUSB` library. If it's installed but still not found, run `sudo xattr -dr com.apple.quarantine /usr/local/lib/libPCBUSB.dylib`.
   - **PCAN on Windows:** install PCAN-Basic from PEAK.
   - **Vector:** install the Vector XL Driver Library. Vector adapters work on Windows only.
   - **CANable on Linux:** run `sudo usermod -aG dialout $USER`, then log out and back in.
3. From a terminal, run `can-flasher adapters`. It says, family by family, whether no adapter is plugged in or the library is missing. Those are different problems.

See [Adapters](Adapters) and [Installation](Installation) for each adapter's setup.

> [!NOTE]
> The status bar shows the adapter you **selected**, not a live connection. MingoCAN opens the adapter for each action and lets go afterwards, so a filled-in status bar doesn't mean a board is answering. If your saved adapter has been unplugged, the bar changes to **No adapter detected**.

## The board doesn't answer, or I get timeouts

**Cause:** in rough order of likelihood:

1. The board is running its **application**, and **Reboot a running board into the bootloader** is turned off.
2. The adapter isn't wired to that board, or it's on a different CAN bus.
3. The bitrate is wrong. Check **Settings → Bus parameters** against the car (usually `500000`).
4. The board has no bootloader yet. A brand-new board has nothing listening on CAN.
5. You picked the wrong board (node ID). The reboot trigger is different for each board, so the wrong node ID also means the reboot never reaches the right one.
6. The board isn't powered. Check the low-voltage system is on.

**Fix:** work down the list. To see which boards are in their bootloader and at what address, run `can-flasher … discover`. For a board with no bootloader, use [Burn bootloader](Burn-Bootloader). Also see [Flashing over CAN](Flashing-over-CAN).

## Is the board in its bootloader or its application?

Different features talk to different firmware, so this decides what will answer.

| Talks to the **bootloader** | Talks to the **application** |
|---|---|
| Flash, `discover`, [Board health](Board-Health) (session health and DTCs), VS Code **Live data…** | [Telemetry](Telemetry), [Data logs](Data-Logs), `pit-diag` |

**How to tell:**

- `can-flasher … discover` (or **Discover devices** in VS Code) lists only boards in their **bootloader**.
- `can-flasher … pit-diag listen`, the health line on the **Telemetry** tabs, or the `app` rows in the VS Code **Devices** view show boards running their **application**. This never transmits.

**It flashed, but the app isn't running.** If **Start the app after flashing** was off, the board is waiting in its bootloader. Flash again with it on, or power-cycle the board. If it was on, flash again with **Confirm the whole image at the end** turned on; that step marks the new app as valid.

**A flash was interrupted.** Just flash again. The board stays in its bootloader rather than run a half-written app, and the bootloader itself is never touched by a flash.

## Flashing can't get the board into the bootloader

**Cause:** to flash a running board, MingoCAN sends it a reboot-to-bootloader trigger. The board's application has to accept it. The ECU **refuses** while the car is in the drive ladder, so it doesn't drop out of drive underneath you. The ECU's **Telemetry** tab then shows `reboot-to-BL refused (in drive)`, which stays until the next boot.

**Fix:**

1. Take the car out of drive, or power-cycle it, then flash again.
2. Don't bother with `--enter-bootloader always`. The ECU made a decision; it didn't miss the message.
3. If the board ignores the trigger completely (some ECU application firmware doesn't act on it), reset it by hand on the bench: power-cycle it or press its reset (NRST) button while the flash is still trying to connect. MingoCAN keeps retrying for several seconds.

> [!WARNING]
> The reboot trigger resets the board, and the **AMS opens its HV relays** first. Have the car on stands. See [Safety](Safety).

## A new board answers as 0x1 and collides with the ECU

**Cause:** a freshly burned stock bootloader answers on node `0x1`, the ECU's address, until it's given its own ID. On a shared bus, two boards answer at once.

**Fix:**

- **Best:** set the node ID when you burn the bootloader. In **Burn bootloader**, set **Provision node-id** to the board's role instead of **Don't provision**. See [Burn bootloader](Burn-Bootloader).
- **Board already burned:** connect it **on its own** (no ECU on the bus) and run `can-flasher … --node-id 0x1 provision ams` (or `udv`, `ecu`). Or flash it from the app with the right **Target board** and accept the offer to give it that role's node ID afterwards.

Confirm with `can-flasher … discover`. See [Command line](Command-Line#how-to-change-the-node-id-of-a-running-board).

## Burn bootloader refuses to start

**Cause:** when you set **Provision node-id**, MingoCAN checks the bootloader image and the chip **before** it touches the board. A refusal means nothing was erased or written. The message says which check failed:

| Message mentions | Cause | Fix |
|---|---|---|
| `it predates seed support` | The bootloader is too old to accept a node ID over SWD. | Use a newer bootloader: **Fetch** with the tag blank for the latest release. |
| `burn the bootloader's .elf to provision` | You picked a `.hex` or `.bin`. MingoCAN can only check an `.elf`. | Pick the bootloader's `.elf`. |
| `only implemented for the STM32H72x/73x` | The CLI's `--chip` names a part other than an H72x/H73x. | Check `--chip`. For other chips, burn without `--provision` and set the node ID with `provision` over CAN afterwards. |
| `--sector-erase` | Provisioning needs a full chip erase. | Drop `--sector-erase` (CLI only). |

See [Burn bootloader](Burn-Bootloader).

## USB (DFU) doesn't find the board

**Cause:** the board isn't in DFU mode, or (on Windows) the WinUSB driver isn't bound to it.

**Fix:**
1. Hold **BOOT0** high *while* the board resets or powers up. Setting it high afterwards does nothing.
2. Use the board's USB port, not the CAN adapter's, and a data cable (some cables only carry power).
3. On Windows, run Zadig once with the board in DFU mode and bind **STM32 BOOTLOADER** to **WinUSB**. On Linux, add the udev rule from [Installation](Installation#how-to-set-up-usb-dfu-only-for-new-boards).
4. If it still doesn't show up, use **ST-LINK (SWD)** instead. That path is unchanged.

## Telemetry shows nothing

**Cause and fix:**

- **The stream isn't armed.** Until you arm it, a tab only shows the health frame the board broadcasts on its own. Click **Enable AMS telemetry** (or ECU, uDV), or **Enable all telemetry** on the **All** cockpit, then **Yes, arm**. Arming transmits, so the car should be on stands.
- **You're looking at the wrong board's tab**, or that board isn't on the bus your adapter is connected to.
- **The board is in its bootloader.** Telemetry comes from the application. See [above](#is-the-board-in-its-bootloader-or-its-application).
- **The bitrate or adapter is wrong.** The same checks as [timeouts](#the-board-doesnt-answer-or-i-get-timeouts) apply.

See [Telemetry](Telemetry).

## Data logs is empty, or the last few minutes are missing

**Cause:** the AMS starts a new file every 5 minutes (or 4 MiB). The file it's writing right now **only appears after the AMS boots again**.

**Fix:** power-cycle the car, then press **Check again**.

If the page says **No answer** instead:

- The board's **application** must be running. Logs come from the application, not the bootloader, so a board you just flashed with **Start the app after flashing** off won't answer.
- Check **Logs from** is set to the right board. It defaults to the AMS.
- Check the low-voltage system is on.

See [Data logs](Data-Logs).

## Downloading logs is very slow

**Cause:** this is normal. Logs come over CAN at about **10–20 kB/s**. A 4 MiB file takes 3.5–7 minutes; a full card takes 20–35 minutes.

**Fix:** plan for it. Download just the files you need, newest first. Stay on the **Data logs** page while it runs: leaving asks first, then cancels. **Stop after this file** ends a batch cleanly. If a download fails or you cancel it, just start it again; it begins from the start of the file.

## A .BIN log didn't get a .csv

**Cause and fix:**

- **MingoCAN is older than 3.1.1.** Decoding `.BIN` files arrived in 3.1.1. [Update](Settings-and-Updates).
- **The file couldn't be decoded.** The download still succeeds and the `.BIN` (the CRC-checked original) is kept; only the `.csv` is missing, with a warning. Keep the `.BIN`; nothing is lost.
- **You pulled it with `--no-decode`** on the CLI, or copied it off the card by hand. Run `can-flasher logs decode <files>`; it needs no adapter.

A note that a partial last record was dropped is normal for a file cut short by a power-off. Every whole record is still in the CSV.

## macOS says the app is from an "unidentified developer"

**Cause:** MingoCAN isn't code-signed. This is expected.

**Fix:** right-click the app, choose **Open**, then **Open** again. You only need to do this once per install. Or run `xattr -dr com.apple.quarantine /Applications/ISC\ MingoCAN.app`.

It can happen again after an auto-update, because macOS treats the updated app as a new download. Do the same thing again.

On **Windows**, SmartScreen says *Windows protected your PC*: click **More info**, then **Run anyway**. On **Linux**, if the AppImage won't start, run `chmod +x ISC.MingoCAN_*.AppImage`. See [Installation](Installation).

## The app doesn't offer an update

**Cause:** the update check is best effort. It shows nothing when you're offline, when the new release hasn't been published to the update server yet, or when you clicked **Later** on the banner (it stays hidden until the app restarts).

**Fix:**

1. Open **Settings → About** and click **Check for updates**. You'll see either **Install & restart** or *You're on the latest version.*
2. If you expected a newer version, check the [releases page](https://github.com/isc-fs/MingoCAN/releases/latest) and install it by hand.
3. On Linux, `.deb` and `.rpm` updates ask for an admin password.

See [Settings and updates](Settings-and-Updates).

## The CLI exits with code 99

**Cause:** 99 means "an error without its own code". The reason is in the error message, so read it. The common ones:

| Message starts with | Fix |
|---|---|
| `logs requires an explicit --node-id` | Add `--node-id 0x2` (the AMS) to `logs list` or `logs pull`. |
| `app CONNECT before LOGFS_LIST: timed out` | The board isn't answering for logs: its application isn't running, or the node ID or adapter is wrong. See [Data logs is empty](#data-logs-is-empty-or-the-last-few-minutes-are-missing). |
| `arming ams pit-diag stream: no enable ACK` | The board isn't on the bus, or isn't running firmware with the diagnostic stream. |
| `key 0x0001 not found in NVM` | That key was never written on this board. |

For the other exit codes, see [Command line](Command-Line#exit-codes).

## VS Code uses the wrong CLI version

**Cause:** the extension prefers a `can-flasher` it downloads at its own version. Offline, on an unsupported machine (such as an Intel Mac), or with a custom `iscFs.canFlasherPath`, it uses another one and warns you if the versions differ.

**Fix:** click **Doctor: check environment** in the ISC MingoCAN sidebar; it shows which CLI is in use and its version. See [VS Code extension](VS-Code-Extension#the-cli-it-uses).

## Still stuck?

- Delete the app's `settings.json` to reset everything to defaults. It's in `~/Library/Application Support/com.iscracingteam.can-studio/` (macOS), `%APPDATA%/com.iscracingteam.can-studio/` (Windows) or `~/.config/com.iscracingteam.can-studio/` (Linux).
- Check the detailed troubleshooting in [docs/FLASHING.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/FLASHING.md#when-it-goes-wrong) and [docs/DATA_LOGS.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/DATA_LOGS.md#troubleshooting).
- [Open an issue](https://github.com/isc-fs/MingoCAN/issues) with the exact error message and what you were doing.

## Related

- [Adapters](Adapters)
- [Flashing over CAN](Flashing-over-CAN)
- [Burn bootloader](Burn-Bootloader)
- [Telemetry](Telemetry)
- [Data logs](Data-Logs)
- [Settings and updates](Settings-and-Updates)
- [Command line](Command-Line)
- [Safety](Safety)
