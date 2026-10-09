# Bus Monitor

The Bus monitor shows every frame on the CAN bus, live. Use it to check what's actually talking on the bus, to read named signal values from a DBC, or to record a capture you can open later.

It only listens. The one exception is **⚡ Activate telemetry**, which sends frames (see [below](#how-to-activate-telemetry-from-the-monitor)).

![Bus monitor showing the Signals tab with DBC-decoded values](images/bus-monitor-signals.png)
*The Signals tab: one row per DBC signal, with its live value, unit and range.*

## Before you start

- Pick an adapter **and a channel** on the [Adapters](Adapters) page. Without one the view shows **No adapter selected** with a **Choose adapter →** button, and **Start** is greyed out.
- For named signals, load a DBC for that adapter (next section). Without a DBC you can still use **By ID** and **Live frames**.

## How to load a DBC

The DBC is remembered **per adapter**: per interface *and* channel. A DBC you pick for one adapter doesn't follow you to another adapter, or to another channel on the same one.

1. Select the adapter you'll monitor with.
2. Open **Settings** and scroll to **DBC files (per-adapter)**.
3. Click **Browse…** and pick your `.dbc` file.
4. Check that the card shows the file path and "N messages · N signals".
5. Go back to **Bus monitor**. The **Signals** tab now lists every signal in the DBC.

To remove the association, click **Clear** in the same card.

> [!TIP]
> Use the DBC that matches the firmware on the car. An out-of-date DBC decodes signals to nonsense without any error.

## How to watch the bus

1. Open **Bus monitor** (under **Observe**).
2. Click **Start**. The status dot turns green and reads `running`, and the **frames** and **unique IDs** counters start climbing.
3. Pick a view with the tabs: **Signals**, **By ID** or **Live frames**. The number on each tab is how many rows it has.
4. Click **Pause** to freeze the visible list while you read it. The monitor keeps receiving in the background. Click **Resume** to carry on.
5. Click **Stop** when you're done. This releases the adapter so other views and tools can use it.

**Clear** empties the tables and resets the counters without stopping the monitor. Clicking **Start** again also starts from empty.

> [!NOTE]
> If the adapter is unplugged while the monitor is running, you'll see **Adapter disconnected**. Re-plug it and click **Start** again.

## How to save a capture to a file

**Save…** writes every received frame to a text file in the standard **candump log** format, one line per frame:

```
(1760000000.123456) PCAN_USBBUS1 1A3#DEADBEEF
```

That's a wall-clock timestamp, the adapter channel, then `ID#DATA` in hex. Tools that read candump logs (for example `canplayer` or Python's `python-can`) can open it.

1. Click **Start** first. **Save…** is only available while the monitor runs.
2. Click **Save…**. A save dialog opens with a name like `can-capture-20261009-143012.log`.
3. Choose where to save and confirm. The button turns into **⏺ Stop saving**, and a **capturing** counter shows how many frames have been written.
4. Click **⏺ Stop saving** to close the file.

The capture records every frame, whatever the filter says and even while the view is paused. Stopping the monitor also closes the file.

## How to activate telemetry from the monitor

Most of the interesting AMS and ECU data (cell voltages, temperatures, FSM state, pedals, inverter) is only sent once you *arm* the board's telemetry stream. You can do that without leaving the monitor:

1. Start the monitor.
2. Click **⚡ Activate telemetry**. MingoCAN sends the arm frame to both the AMS (`0x7F0`) and the ECU (`0x7E0`), so whichever board is on the bus starts streaming.
3. Watch the frame count rise and the telemetry signals fill in on the **Signals** tab.
4. Click **⏹ Stop telemetry** to send the disarm frame.

> [!WARNING]
> **⚡ Activate telemetry transmits.** It sends frames to the car and adds the full telemetry stream to the bus. Do this on stands or on the bench, not on a car that's driving. If you only need to see whether a board is alive, use [Telemetry](Telemetry) without arming, or the CLI's send-silent `pit-diag listen`. See [Safety](Safety).

This button arms the AMS and ECU only. To arm the uDV, use the [Telemetry](Telemetry) page.

## What you'll see

### Signals

The DBC-decoded table and the default view. One row per signal in the loaded DBC, with values that update live while the monitor runs.

| Column | Meaning |
|---|---|
| Message | DBC message name and its CAN ID |
| Signal | Signal name |
| Value | Latest physical value (scaled and offset by the DBC). `—` means no frame for it has arrived yet |
| Unit | Unit from the DBC |
| Range | Min–max from the DBC |

The **Filter** box here matches any part of the signal name, message name or unit (for example `cell`, `PitDiag` or `mV`).

### By ID

![Bus monitor By ID tab](images/bus-monitor-by-id.png)
*By ID: one row per CAN ID, the quickest way to see what's actually on the bus.*

| Column | Meaning |
|---|---|
| ID | CAN identifier |
| Count | Frames seen with this ID since **Start** (or **Clear**) |
| Hz | Current rate, from the most recent frames |
| DLC | Data length of the latest frame |
| Last data | Payload of the latest frame, in hex |
| Last seen | Time of the latest frame, in seconds since **Start** |

Use this view on a bus you don't have a DBC for. A board that's missing, or a message running at the wrong rate, shows up straight away.

### Live frames

The raw stream: time, ID, DLC and data, one row per frame, newest at the bottom.

To keep the app responsive on a busy bus, this view only keeps the newest **5000** rows. Older rows scroll out, and a **trimmed** counter shows how many. Nothing is lost: **Signals**, **By ID** and **Save…** still see every frame. The limit is `busMonitor.maxRows` in `settings.json`, with no control for it in the app. See [DESKTOP.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/DESKTOP.md#where-settings-live).

### Filtering by ID

On **By ID** and **Live frames** the box is **Filter by ID**. Type one or more exact IDs in hex, separated by commas, with or without `0x`: `0x1A, 0x200` or `700,704`. Leave it empty to show everything. The filter only changes what's displayed. Counters and captures still include every frame.

## Gotchas

- **The monitor holds the adapter.** While it's running, PCAN and SLCAN adapters can't be opened by another view or tool. Click **Stop** before you flash or read board health.
- **Stopping the monitor doesn't disarm telemetry.** If you clicked **⚡ Activate telemetry**, click **⏹ Stop telemetry** *before* **Stop**. Otherwise the boards keep streaming until they reboot.

## Related

- [Telemetry](Telemetry): per-board dashboards for the same data
- [Settings and Updates](Settings-and-Updates): where the DBC association lives
- [Adapters](Adapters)
- [Safety](Safety)
- [Command Line](Command-Line): `pit-diag listen` / `stream`
- Deep reference: [DESKTOP.md § Bus monitor](https://github.com/isc-fs/MingoCAN/blob/dev/docs/DESKTOP.md#bus-monitor)
