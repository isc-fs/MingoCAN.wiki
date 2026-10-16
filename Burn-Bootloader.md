# Burn Bootloader

The **Burn bootloader** view puts the team's CAN bootloader onto a board, either through an ST-LINK debug probe (SWD) or, since 3.2.0, straight over the board's own USB port (DFU) with no probe at all. You do this once per board, when it's new or after its chip has been erased. After that, every firmware update goes over CAN from [Flashing over CAN](Flashing-over-CAN).

![The Burn bootloader view with an ST-LINK attached](images/burn-bootloader.png)
*The Burn bootloader view: **Probe**, **Firmware** and **Options**. The yellow banner warns that the board won't get a node ID.*

## Before you start

Pick a **Connection** at the top of the view:

- **ST-LINK (SWD)**: needs the probe, as below.
- **USB (DFU)**: needs only a USB cable. See [How to burn over USB (no ST-LINK)](#how-to-burn-over-usb-no-st-link).

For **ST-LINK (SWD)**:

- **An ST-LINK probe** wired to the board's SWD header, and the board powered.
- **USB access to the probe.** macOS needs nothing extra. Windows needs the WinUSB driver installed once with Zadig; Linux needs the ST-LINK udev rule. See [Installation](Installation).
- **No CAN adapter is needed** for this view. Everything goes over SWD.

> [!WARNING]
> Burning the bootloader **erases the whole chip first**: the old bootloader, the application and the bootloader's stored settings (node ID and any stored pedal calibration). Only burn a board you mean to start from scratch.

## How to burn the bootloader on a new board

1. In the sidebar, click **Burn bootloader** (under **Program**).
2. Check the **Probe** card. With one ST-LINK plugged in you'll see it with a green dot and its serial number. If you plugged it in after opening the view, click the **⟳** button at the top right.
3. In the **Firmware** card, leave the tag box showing *(latest)* and click **Fetch**. MingoCAN downloads `CAN_BL.elf` from the latest bootloader release and fills in **Artifact** for you.
4. In **Options**, leave **Verify after write** and **Reset target after flash** ticked.
5. Under **Provision node-id**, pick the board's role: **ECU — node 0x1**, **AMS — node 0x2** or **uDV — node 0x3**.
6. Click **Burn bootloader**. Don't unplug the probe while the progress bar runs.
7. Wait for the green banner: *Bootloader burned … and provisioned as AMS (node 0x2) over SWD.*

The board is now ready to flash over CAN.

![A finished burn, provisioned as AMS](images/burn-bootloader-done.png)
*After a burn: the fetched release (here v1.7.0), the chosen role, and the success banner with the chip's fingerprint.*

## How to burn over USB (no ST-LINK)

New in 3.2.0. The STM32's own ROM bootloader takes the image over the board's USB port (DFU mode), so you don't need a probe.

1. In **Burn bootloader**, set **Connection** to **USB (DFU)**.
2. Put the board in DFU mode: hold **BOOT0** high (jumper or button), connect the board's **USB** to the laptop, then reset or power-cycle the board.
3. Click **⟳**. The **Board in DFU mode** card shows *STM32 ROM bootloader …* with its serial and *1024 KiB at 0x08000000*.
4. In **Firmware**, click **Fetch** (latest bootloader), and pick the board's role under **Provision node-id**.
5. Leave **Verify after write** and **Start the bootloader when done** ticked, then click **Burn bootloader**. Don't unplug the USB cable while it runs.
6. Wait for the green banner: *… provisioned as AMS (node 0x2) over USB DFU.*
7. **Set BOOT0 back low**, or the next reset puts the board back into DFU.

![Burn bootloader with USB (DFU) selected and a board found](images/burn-bootloader-dfu.png)
*The USB (DFU) connection: the steps to enter DFU mode, and the board the app found.*

![A finished USB burn, provisioned as AMS](images/burn-bootloader-dfu-done.png)
*After a USB burn: verified by reading the flash back over USB, node ID set, and a reminder to put BOOT0 back.*

> [!NOTE]
> - **Windows:** with the board in DFU mode, run [Zadig](https://zadig.akeo.ie/) once, pick **STM32 BOOTLOADER**, choose **WinUSB** and click **Replace Driver**.
> - **Linux:** add the DFU udev rule from [Installation](Installation#how-to-set-up-usb-dfu-only-for-new-boards).
> - **macOS:** needs nothing.
>
> A USB burn always erases the whole chip, which is why there's no **Erase chip** button in USB mode.

## How to use a specific bootloader file or release

- **A specific release:** type its tag (for example `v1.7.0`) in the box next to **Fetch**, then click **Fetch**. Downloads are cached, so fetching the same tag again doesn't need the internet.
- **A local file:** type the path in **Artifact** or click **Browse…**. Use the bootloader `.elf`.

> [!NOTE]
> The view accepts `.elf`, `.hex` and `.bin`, but provisioning a node ID only works with an `.elf`. Stick to the `.elf` that **Fetch** gives you unless you have a reason not to.

## Provision node-id

Provisioning sets the board's CAN node ID in the same SWD burn, so the board answers on the right address from its first boot. No CAN adapter and no second step needed.

| Choice | Result |
|---|---|
| **ECU — node 0x1** | Board answers as `0x1` |
| **AMS — node 0x2** | Board answers as `0x2` |
| **uDV — node 0x3** | Board answers as `0x3` |
| **Don't provision** | Board answers as `0x1`, the stock bootloader's default |

> [!WARNING]
> **"Don't provision" makes the board answer as `0x1`, which is the ECU's address.** On a shared bus it will collide with the real ECU until it gets its own ID. The yellow *This board won't be provisioned* banner is there to remind you. Pick the role unless the board really is an ECU.

Provisioning has some requirements. MingoCAN checks all of them **before** it erases anything, so a refusal never costs you an erased chip:

- **Bootloader v1.7.0 or later**, built with seed support. An older bootloader is refused, because it would silently ignore the node ID.
- **An `.elf` file.** A `.hex` or `.bin` can't be checked for seed support, so it's refused.
- **An STM32H72x/73x with 1 MB of flash** (such as the STM32H733). Other parts are refused.
- **A full chip erase**, which the app always does.

If **Reset target after flash** is off, the board takes its node ID the next time it boots.

To change the node ID of a board that already has a bootloader and is in use, use the CLI's `provision` command over CAN instead. See [Command Line](Command-Line).

## What you'll see

While burning, a progress bar shows the current step (**Erasing flash**, **Writing flash**, **Verifying flash**) and a percentage.

When it succeeds, the green banner includes a fingerprint of what's now on the chip:

| Field | Meaning |
|---|---|
| **Size** | Size of the bootloader image written |
| **CRC32** | Checksum of the image. Note it in your bench log to compare boards. |
| **Verify** | `✓ probe-rs read-back compare` means the flash was read back and matched byte for byte |
| **VTref** | The target voltage the probe measured (about 3.3 V on a healthy board) |

If it fails, a red **Burn failed:** banner shows the reason.

## Erase chip

**Erase chip** wipes the entire flash of the board on the probe: bootloader, application and stored settings (node ID and stored pedal calibration).

1. Click **Erase chip**.
2. A banner asks *Erase the entire chip?*. Click **Yes, erase** to go ahead, or **Cancel**.
3. Wait for *✓ Chip erased.* Don't unplug the probe while it runs.

> [!CAUTION]
> After **Erase chip** the board is dead on CAN until you burn the bootloader again. A stored pedal calibration **cannot be put back** with MingoCAN. You normally don't need Erase chip at all: **Burn bootloader** already erases the chip on its own.

## Troubleshooting

- **"No debug probes found."** Plug in the ST-LINK and click **⟳**. On Windows, run Zadig once (WinUSB driver); on Linux, install the udev rule. See [Installation](Installation).
- **Several probes attached.** Pick the right one in the **Serial** list.
- **Fetch failed.** Check your internet connection, and that the tag you typed exists on the [bootloader releases page](https://github.com/isc-fs/stm32-can-bootloader/releases).
- **Provisioning refused.** Read the reason in the red banner. Usually it's an old bootloader or a non-`.elf` file. Click **Fetch** with a blank tag to get the latest `.elf`.

For more detail, see [docs/FLASHING.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/FLASHING.md#commissioning-a-new-board) and [docs/SAFETY.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/SAFETY.md).

## Related

- [Flashing over CAN](Flashing-over-CAN)
- [Installation](Installation)
- [Command Line](Command-Line)
- [Safety](Safety)
- [Troubleshooting](Troubleshooting)
