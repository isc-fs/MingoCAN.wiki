# Getting started

Your first session with MingoCAN, start to finish: install it, connect an adapter, put the bootloader and firmware on a board, check that it's healthy, and watch it live. Each step is short and links to the full page if you need more.

If the board already has a bootloader (any board that has been on a car before), skip step 5.

> [!WARNING]
> Do this on the bench, or with the car **on stands**. Flashing a running board resets it (the AMS opens its HV relays first), and arming telemetry adds load to the bus. See [Safety](Safety).

## What you need

- A laptop with MingoCAN installed ([Installation](Installation)).
- A CAN adapter: a CANable, a PEAK PCAN-USB, or a Vector VN16xx, with its driver installed.
- A board to work on (ECU, AMS or uDV), powered, with its CAN bus wired to your adapter.
- **Only for a brand-new board:** an ST-LINK probe and the board's SWD connector.
- **Only to flash your own build:** the firmware repository on your laptop, with its toolchain working.

## 1. Install MingoCAN

Download the installer for your OS from the [latest release](https://github.com/isc-fs/MingoCAN/releases/latest), install it, and get past the first-launch warning (right-click → **Open** on macOS, **More info** → **Run anyway** on Windows). Then install your adapter's driver.

Details: [Installation](Installation).

## 2. Plug in your adapter

1. Plug the adapter into your laptop.
2. Connect it to the board's CAN bus.
3. Power the board.

MingoCAN uses **500 kbit/s** by default, the team's usual CAN bitrate. If your bus runs at a different speed, change it in **Settings → Bus parameters**.

## 3. Pick your adapter

![The Adapters view with a CANable, a PCAN adapter and the virtual bus](images/adapters.png)
*The Adapters view. Click a row to select it; the selected row is marked ACTIVE.*

1. Open MingoCAN. It starts on **Adapters**.
2. Find your adapter in the list. It's tagged with its type, for example `SLCAN` for a CANable or `PCAN` for a PEAK adapter.
3. Click it. The row is marked **ACTIVE**, and the choice is remembered next time you open the app.
4. If it isn't listed, click **⟳** at the top right. The list doesn't notice new adapters on its own.

From now on, a strip at the top of every view shows the adapter you picked, its channel and the bitrate. It shows your *choice*, not a live connection: MingoCAN only opens the adapter while it's doing something.

Details: [Adapters](Adapters).

> [!TIP]
> No hardware yet? Pick **Virtual (in-process loopback)**. It's a fake bootloader inside the app, good for clicking through the views and rehearsing a flash. It isn't connected to any car.

## 4. Tell MingoCAN how to build your firmware

Skip this if you're only going to flash a firmware file someone gave you; you still need to set **Built firmware path**.

1. Open **Settings** (bottom of the sidebar) and scroll to **Firmware build**.
2. Set **Build working directory** to your firmware repository.
3. If the panel shows **✓ Using committed config from …/.vscode/settings.json**, the repository already defines its build command and firmware path. You're done.
4. Otherwise, fill in **Build command** and **Built firmware path** (use an absolute path). The defaults are placeholders and are wrong for most projects.

Details: [Settings and updates](Settings-and-Updates#firmware-build).

## 5. New board only: burn the bootloader

A board that has never been programmed has nothing listening on CAN. You give it the team's CAN bootloader once, over SWD, and set its node ID at the same time.

![Burn bootloader after a successful burn, provisioned as AMS](images/burn-bootloader-done.png)
*A finished burn: the bootloader is on the chip and the board has been given the AMS node ID.*

1. Connect the ST-LINK to the board's SWD header and to your laptop.
2. Open **Program → Burn bootloader**. Under **Probe**, your ST-LINK should appear. If not, click **⟳**.
3. Under **Firmware**, leave the tag box at **(latest)** and click **Fetch**. MingoCAN downloads the latest bootloader and fills in **Artifact**.
4. Under **Options**, set **Provision node-id** to the board's role: ECU, AMS or uDV.
5. Click **Burn bootloader** and wait for the green message. Don't unplug the probe while it runs.
6. Unplug the ST-LINK. From now on this board is flashed over CAN.

> [!WARNING]
> Don't leave **Provision node-id** on **Don't provision**. An unprovisioned board answers as `0x1`, the ECU's address, and collides with the real ECU on a shared bus.

Details: [Burn bootloader](Burn-Bootloader).

## 6. Flash the application over CAN

![The Flash view with Release selected and AMS as the target board](images/flash.png)
*The Flash view. Pick the profile, the build directory and the target board, then click Build & Flash.*

1. Open **Program → Flash**.
2. Under **Build profile**, pick **Release** (or **Debug** if you're debugging).
3. Check **Build directory** points at your firmware repository. Click **Browse…** to change it.
4. Under **Target board**, pick the board you're flashing: **ECU**, **AMS** or **uDV**.
5. Click **Build & Flash**. MingoCAN builds the firmware, then flashes it. To flash what's already built without rebuilding, click **Flash (skip build)** instead.
6. When it finishes, a dialog asks whether to **Commission** the board as the role you picked. If you already set the node ID in step 5, or this is a routine reflash, click **Skip**.

![The Flash view after a successful flash](images/flash-done.png)
*A successful flash: how many sectors were written or skipped, how long it took, and the image CRC.*

With the default options, the board is already running the new firmware when the green **Done.** message appears.

> [!NOTE]
> If the board was running its application, MingoCAN reboots it into the bootloader first (**Reboot a running board into the bootloader** under **Advanced options**, on by default). On the ECU this is refused while the car is in drive.

If it fails, see [Flashing over CAN](Flashing-over-CAN) and [Troubleshooting](Troubleshooting).

## 7. Check the board in Board health

![Board health showing the session health record and two stored DTCs](images/board-health.png)
*Board health: the bootloader's session record on top, stored fault codes (DTCs) below.*

1. Open **Observe → Board health**. The board it asks is the **Default target board** from Settings, which the Flash view's **Target board** also sets.
2. Click **Refresh** in **Session health**. Check **Valid app** says `yes`.
3. Click **Read DTCs** in **Diagnostic Trouble Codes** to see any stored fault codes.

Nothing is fetched until you click. Leave **Clear DTCs** alone for now: fault codes are evidence, and clearing them can't be undone.

> [!NOTE]
> Board health talks to the board's bootloader. If the board is busy running its application it may not answer here; use Telemetry (next step) to watch a running board.

Details: [Board health](Board-Health).

## 8. Watch it live in Telemetry

![The Telemetry cockpit showing the AMS, ECU and uDV](images/telemetry-cockpit.png)
*The All cockpit, armed. Each board also has its own tab with more detail.*

1. Open **Observe → Telemetry**.
2. Pick a tab: **All** for the three boards side by side, or **AMS**, **ECU** or **uDV** for one board in detail.
3. Before you arm anything, you only see the health frame each board broadcasts by itself. This is safe on a live car; MingoCAN doesn't transmit.
4. To see everything (cell voltages, temperatures, state machine, inverter faults), click **Enable … telemetry** (**Enable all telemetry** on the **All** tab), then **Yes, arm**. This transmits; do it on stands.
5. Click **Disable** when you're done.

Details: [Telemetry](Telemetry).

## What next

- Pull the board's microSD logs: [Data logs](Data-Logs).
- See every frame on the bus, decoded by a DBC: [Bus monitor](Bus-Monitor).
- Flash from your editor instead: [VS Code extension](VS-Code-Extension).

## Related

- [Installation](Installation)
- [Adapters](Adapters)
- [Burn bootloader](Burn-Bootloader)
- [Flashing over CAN](Flashing-over-CAN)
- [Board health](Board-Health)
- [Telemetry](Telemetry)
- [Safety](Safety)
