# Installation

How to install the MingoCAN desktop app, the driver your CAN adapter needs, and, if you want them, the `can-flasher` command line and the VS Code extension. Most people only need the app and one adapter driver.

![The Adapters view right after installing, listing a CANable, a PCAN adapter and the virtual bus](images/adapters.png)
*What you should see after installing: the app opens on Adapters and lists your adapter.*

Everything is on the **[latest release page](https://github.com/isc-fs/MingoCAN/releases/latest)**. The app, the command line and the VS Code extension are released together and share one version number.

## How to install the desktop app

1. Open the [latest release](https://github.com/isc-fs/MingoCAN/releases/latest) and scroll to **Assets**.
2. Download the installer for your computer:

   | Your computer | Download |
   |---|---|
   | Mac with Apple Silicon (M1 or newer) | `ISC.MingoCAN_<version>_aarch64.dmg` |
   | Windows (64-bit) | `ISC.MingoCAN_<version>_x64-setup.exe` |
   | Linux, any distro | `ISC.MingoCAN_<version>_amd64.AppImage` |
   | Linux, Debian / Ubuntu | `ISC.MingoCAN_<version>_amd64.deb` |
   | Linux, Fedora / RHEL | `ISC.MingoCAN-<version>-1.x86_64.rpm` |

3. Install it the usual way for your OS:
   - **macOS:** open the `.dmg` and drag **ISC MingoCAN** into **Applications**.
   - **Windows:** run the `-setup.exe` and follow the installer.
   - **Linux AppImage:** make it executable with `chmod +x ISC.MingoCAN_*.AppImage`, then run it.
   - **Linux `.deb` / `.rpm`:** `sudo apt install ./ISC.MingoCAN_<version>_amd64.deb` or `sudo dnf install ./ISC.MingoCAN-<version>-1.x86_64.rpm`.
4. Launch it. The first time, your OS will probably warn you; see the next section.

> [!NOTE]
> The app already contains the flashing engine. You don't need to install the `can-flasher` command line to use it.

There is no macOS build for Intel Macs; the `.dmg` is Apple Silicon only.

## How to get past the "unidentified developer" warning

The team's builds aren't code-signed (that needs a paid Apple Developer ID and a Windows signing certificate), so the first launch shows a warning. This is expected.

| OS | What you see | What to do |
|---|---|---|
| macOS | *"…can't be opened because it is from an unidentified developer"* | Right-click the app in **Applications**, choose **Open**, then **Open** again. You only do this once per install. |
| Windows | SmartScreen: *"Windows protected your PC"* | Click **More info**, then **Run anyway**. |
| Linux | The AppImage won't start | Run `chmod +x ISC.MingoCAN_*.AppImage`. |

If right-click → **Open** doesn't work on macOS, run this in Terminal:

```bash
xattr -dr com.apple.quarantine "/Applications/ISC MingoCAN.app"
```

> [!TIP]
> On macOS the warning can come back after the app updates itself, because the updated app is quarantined again. Do the same right-click → **Open** step.

## How to set up your CAN adapter

The PCAN and Vector drivers can't be bundled with the app, so you install them yourself. Pick the row for the adapter you have:

| Adapter | macOS | Windows | Linux |
|---|---|---|---|
| **CANable / CANtact (SLCAN)** | Nothing to install | Nothing to install | Add yourself to the `dialout` group (below) |
| **PEAK PCAN-USB** | Install MacCAN `libPCBUSB` (below) | Install PEAK's **PCAN-Basic** | Nothing to install; use SocketCAN |
| **Vector VN1610 / VN16xx** | Not supported | Install the Vector **XL Driver Library** | Not supported yet |
| **SocketCAN** (any kernel CAN interface) | n/a | n/a | Bring the interface up with `ip link` (below) |

### CANable on Linux

```bash
sudo usermod -aG dialout $USER
```

Log out and back in. The adapter shows up as `/dev/ttyACM0` or `/dev/ttyUSB0`. On macOS it's `/dev/cu.usbmodem…` and on Windows `COM3`, `COM4`, and so on.

### PCAN on macOS

1. Download the latest universal build of **libPCBUSB** from the [MacCAN releases](https://github.com/mac-can/PCBUSB-Library/releases) (a file like `macOS_Library_for_PCANUSB_vX.Y.tar.gz`).
2. Extract it and run the included `install.sh` with `sudo`. It puts `libPCBUSB.dylib` in `/usr/local/lib`, which is where MingoCAN looks.
3. If the adapter still doesn't appear, clear the quarantine flag:
   `sudo xattr -dr com.apple.quarantine /usr/local/lib/libPCBUSB.dylib`

### PCAN on Windows

Install **PCAN-Basic** from [PEAK System](https://www.peak-system.com/products/software/development-packages/pcan-basic/). It installs `PCANBasic.dll` where MingoCAN can find it.

### Vector on Windows

Install the [Vector XL Driver Library](https://www.vector.com/int/en/products/products-a-z/software/xl-driver-library/). It installs `vxlapi64.dll` into `C:\Windows\System32`.

### SocketCAN on Linux

```bash
sudo ip link set can0 up type can bitrate 500000
```

PEAK adapters on Linux appear here too (as `can0`, `can1`…), through the kernel's `peak_usb` driver.

> [!TIP]
> If a PCAN or Vector library is installed somewhere unusual, set the environment variable `PCAN_LIB_PATH` or `VECTOR_LIB_PATH` to its full path.

## How to set up an ST-LINK (only for new boards)

You only need this to burn the bootloader onto a brand-new board with **Burn bootloader**. Normal flashing goes over CAN and doesn't use it.

| OS | Setup |
|---|---|
| macOS | Nothing to install. |
| Windows | Run [Zadig](https://zadig.akeo.ie/) once: pick the **ST-Link Debug** interface, set the driver to **WinUSB**, click **Replace Driver**. |
| Linux | `sudo apt-get install libusb-1.0-0`, then install the [ST-LINK udev rule](https://github.com/stlink-org/stlink/blob/master/config/udev/rules.d/49-stlinkv2.rules) into `/etc/udev/rules.d/` and run `sudo udevadm control --reload-rules && sudo udevadm trigger`. |

## How to set up USB DFU (only for new boards)

Since 3.2.0, **Burn bootloader** can also use the board's own USB port instead of an ST-LINK (**Connection → USB (DFU)**). Put the board in DFU mode first: hold BOOT0 high, connect USB, then reset it. It shows up as **STM32 BOOTLOADER** (USB `0483:DF11`).

| OS | Setup |
|---|---|
| macOS | Nothing to install. |
| Windows | With the board in DFU mode, run [Zadig](https://zadig.akeo.ie/) once: pick **STM32 BOOTLOADER**, set the driver to **WinUSB**, click **Replace Driver**. |
| Linux | Add `SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="df11", MODE="0666"` to `/etc/udev/rules.d/50-stm32-dfu.rules`, then run `sudo udevadm control --reload-rules && sudo udevadm trigger`. |

## How to check it worked

1. Plug in your adapter.
2. Open MingoCAN. It opens on **Adapters**.
3. Your adapter should be in the list, tagged with its type (`SLCAN`, `PCAN`, `VECTOR`, `SOCKETCAN`). A **Virtual (in-process loopback)** entry is always there too.
4. If your adapter isn't listed, click the **⟳** button at the top right. The list doesn't refresh on its own when you plug something in.

Still missing? See [Adapters](Adapters#if-your-adapter-doesnt-show-up).

## How to install the command line (optional)

You want this for scripts, CI, or a bench machine without a screen.

1. From the [latest release](https://github.com/isc-fs/MingoCAN/releases/latest), download the archive for your system:

   | System | Download |
   |---|---|
   | macOS, Apple Silicon | `can-flasher-v<version>-aarch64-apple-darwin.tar.gz` |
   | Linux, x86-64 | `can-flasher-v<version>-x86_64-unknown-linux-gnu.tar.gz` |
   | Linux, ARM64 (e.g. a Raspberry Pi) | `can-flasher-v<version>-aarch64-unknown-linux-gnu.tar.gz` |
   | Windows | `can-flasher-v<version>-x86_64-pc-windows-msvc.zip` |

2. Extract it and put `can-flasher` somewhere on your `PATH`.
3. Check it runs: `can-flasher --version`, then `can-flasher adapters` to list your adapters.

The adapter drivers above apply to the command line exactly as they do to the app.

> [!NOTE]
> The release command-line builds can't burn bootloaders (no `swd-flash`). Use the app's **Burn bootloader** view for that, or build the CLI yourself with `cargo install --path . --features swd`.

More in [Command line](Command-Line).

## How to install the VS Code extension (optional)

1. Download `vscode-stm32-can-<version>.vsix` from the [latest release](https://github.com/isc-fs/MingoCAN/releases/latest).
2. In VS Code, open the **Extensions** panel, click the **⋯** menu, choose **Install from VSIX…**, and pick the file.
   Or from a terminal: `code --install-extension vscode-stm32-can-<version>.vsix`
3. Reload VS Code.

The extension downloads a `can-flasher` of its own matching version automatically, so you don't have to install the command line for it. More in [VS Code extension](VS-Code-Extension).

## Staying up to date

| Tool | How it updates |
|---|---|
| Desktop app | Updates itself. A banner appears when a new version is out; click **Install & restart**. See [Settings and updates](Settings-and-Updates#how-updates-work). |
| Command line | Doesn't update itself. Download the new archive and replace the binary. |
| VS Code extension | VS Code doesn't update side-loaded extensions. Install the new `.vsix` the same way; it replaces the old one. |

## Related

- [Getting started](Getting-Started): your first session, start to finish
- [Adapters](Adapters): picking an adapter and fixing detection problems
- [Settings and updates](Settings-and-Updates)
- [Command line](Command-Line)
- [VS Code extension](VS-Code-Extension)
- Full install reference: [docs/INSTALL.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/INSTALL.md)
