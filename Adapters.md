# Adapters

The **Adapters** view is where you tell MingoCAN which CAN adapter, and which channel on it, to use. It's the first thing the app shows, and every other view works through the adapter you pick here.

![The Adapters view listing a CANable, a PCAN adapter and the virtual bus](images/adapters.png)
*The Adapters view. Each row is one adapter channel; the selected one is highlighted and marked ACTIVE.*

## How to pick an adapter

1. Plug your adapter into the laptop. Install its driver first if it needs one ([Installation](Installation#how-to-set-up-your-can-adapter)).
2. Click **Adapters** at the top of the sidebar.
3. Click **⟳** (top right) to refresh the list. MingoCAN looks for adapters when the view opens and when you click **⟳**, never in the background, so an adapter plugged in after you opened the view won't appear until you refresh.
4. Click the row for your adapter. It's highlighted and marked **ACTIVE**.

That's it. The choice is saved and comes back the next time you open the app. There's no "Connect" button: MingoCAN opens the adapter when an action needs it and releases it straight after.

> [!TIP]
> An adapter with two channels (a Vector VN1610, for example) shows one row per channel. Pick the channel that's wired to the bus you want.

## What each adapter type is

Every row has a colored tag telling you which kind of adapter it is:

| Tag | Adapter | Works on | Channel looks like |
|---|---|---|---|
| `SLCAN` | CANable, CANtact or any SLCAN-compatible USB adapter | macOS, Windows, Linux | `/dev/cu.usbmodem2101`, `COM3`, `/dev/ttyACM0` |
| `PCAN` | PEAK PCAN-USB | macOS, Windows | `PCAN_USBBUS1` |
| `VECTOR` | Vector VN1610 / VN16xx | Windows | `0`, `1` (channel number) |
| `SOCKETCAN` | Any Linux kernel CAN interface, including PEAK adapters on Linux | Linux | `can0`, `vcan0` |
| `VIRTUAL` | **Virtual (in-process loopback)**, no hardware at all | everywhere | (no channel) |

Under each name you'll see the channel and a short detail, such as the USB vendor and product ID for a CANable or `PCAN-Basic (0x51)` for a PEAK adapter.

On Linux, a PEAK adapter shows up as a `SOCKETCAN` interface (`can0`), not as `PCAN`. That's normal; pick the SocketCAN row.

## How to try things without hardware

The **Virtual (in-process loopback)** row is always in the list. It's a simulated bootloader that lives inside the app, with nothing behind it.

1. Click **Virtual (in-process loopback)** in **Adapters**.
2. Go to **Flash**, open **Advanced options**, and tick **Dry run — no erases or writes** if you only want to rehearse.
3. Use the app as normal.

It's useful for learning the app, rehearsing a flash, and testing the tool itself. It isn't connected to any car, so it can't tell you anything about a real board.

## The adapter strip at the top of each view

Once you've picked an adapter, every other view shows a strip across the top:

```
ADAPTER  SLCAN  CANable 2.0  /dev/cu.usbmodem2101  ·  500 kbit/s        [Change]
```

| Part | Meaning |
|---|---|
| Tag (`SLCAN`, `PCAN`…) | The adapter type you picked |
| Name and channel | Which adapter and channel every action will use |
| `500 kbit/s` | The bitrate from **Settings → Bus parameters** |
| **Change** | Jumps back to **Adapters** |

> [!IMPORTANT]
> The strip shows what you **selected**, not a live connection. A filled-in strip doesn't mean a board is powered or answering. MingoCAN doesn't hold the bus open between actions, so other tools on a shared bench can still use the adapter.

If the adapter you picked isn't plugged in any more, the strip turns into a warning: **No adapter detected**, *Connect a CAN adapter, then select it*, with a **Select adapter →** button. MingoCAN checks this when the app starts and each time you come back from the Adapters view.

If you haven't picked an adapter at all, views show a **No adapter selected.** banner with a **Choose adapter →** button instead.

## If your adapter doesn't show up

Work down this list:

1. **Click ⟳.** The list doesn't refresh on its own.
2. **Check the cable and the adapter's LED.** Try a different USB port, and avoid unpowered hubs.
3. **Check the driver is installed** for your OS ([Installation](Installation#how-to-set-up-your-can-adapter)):
   - **PCAN on macOS:** `libPCBUSB.dylib` must be in `/usr/local/lib`. If it is and the adapter still doesn't appear, clear the quarantine flag: `sudo xattr -dr com.apple.quarantine /usr/local/lib/libPCBUSB.dylib`.
   - **PCAN on Windows:** install **PCAN-Basic** from PEAK.
   - **Vector on Windows:** install the **Vector XL Driver Library**. Vector adapters aren't supported on macOS, or on Linux yet.
4. **CANable on Linux:** add yourself to the `dialout` group (`sudo usermod -aG dialout $USER`) and log out and back in.
5. **SocketCAN on Linux:** the interface has to be up before it's listed: `sudo ip link set can0 up type can bitrate 500000`.
6. **Library in an unusual place:** set `PCAN_LIB_PATH` or `VECTOR_LIB_PATH` to the library's full path and restart the app.
7. **Check from the command line**, if you have it installed: `can-flasher adapters`. For each adapter type it says why it found nothing, so a missing PCAN library and an unplugged adapter give different messages.

## If the adapter is listed but nothing answers

The adapter is fine; the problem is between it and the board. Check:

- The board is powered.
- The adapter is wired to the right bus, with termination.
- **Settings → Bus parameters → Bitrate** matches the car (500000 by default).
- The board has a bootloader. A brand-new board needs [Burn bootloader](Burn-Bootloader) first.
- You picked the right board under **Target board**.

More in [Troubleshooting](Troubleshooting).

## Related

- [Installation](Installation): adapter drivers per OS
- [Getting started](Getting-Started)
- [Settings and updates](Settings-and-Updates): bitrate, frame timeout, per-adapter DBC files
- [Bus monitor](Bus-Monitor)
- [Troubleshooting](Troubleshooting)
