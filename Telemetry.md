# Telemetry

The Telemetry page is a live dashboard of what the AMS, ECU and uDV are doing right now: FSM states, relays, cell voltages and temperatures, pedals, inverter, steering and the autonomous system. Use it in the pits or on the bench when you need to see inside a board while it runs.

![Telemetry cockpit with all three boards](images/telemetry-cockpit.png)
*The **All** cockpit, armed: AMS, ECU and uDV stacked on one page.*

> [!WARNING]
> **Arming transmits.** Boards only send their full telemetry once you *arm* them, and arming means sending a frame to the car. The stream then adds real load to the bus. Arm on stands or on the bench, not on a car that's driving. If you only need to know whether a board's application is alive, use the CLI's `pit-diag listen`, which never sends a frame. See [Safety](Safety).

## Before you start

- Pick an adapter **and a channel** on the [Adapters](Adapters) page. Without one you'll see **No adapter selected** with a **Choose adapter →** button.
- The board you want to watch must be **running its application**. A board sitting in its bootloader doesn't stream telemetry.
- Close the [Bus Monitor](Bus-Monitor) (click **Stop**) if it's running on the same adapter.

## The tabs

| Tab | Shows |
|---|---|
| **All** | The cockpit. Arms all three boards at once and shows them stacked: AMS states (no cell grids), ECU and uDV in full. Best for *watching*. |
| **AMS** | AMS states plus the full cell-voltage and cell-temperature grids. |
| **ECU** | Every ECU card, including **Firmware health** (not shown in the cockpit). |
| **uDV** | Every uDV card, plus **Calibrate steering…**. |

The cockpit is for watching. The board tabs show more and are for diagnosing.

## How to arm (enable) telemetry

1. Choose a tab: **All**, **AMS**, **ECU** or **uDV**.
2. Click **Enable … telemetry** (for example **Enable AMS telemetry**, or **Enable all telemetry** on the cockpit).
3. The app asks you to confirm, for example *Arm AMS telemetry stream?* Click **Yes, arm** (or **Cancel**).
4. The button shows **Arming…**, then the toolbar shows a green **armed** dot and a **frames / scan** counter.
5. Cards fill in as frames arrive. Until then the page shows *Armed — waiting for the first frames from the …*

Until you arm, the page shows no data.

If arming fails, a red **Arm failed:** banner explains why (for example no adapter, or the adapter is busy).

## How to disarm (disable)

1. Click **Disable** (the red button that replaced **Enable**).

That sends the disarm frame to the AMS and ECU. A board also clears its armed state when it reboots.

Two more things disarm automatically:

- **Switching tabs** while armed disarms the current stream first. Arm again on the new tab.
- **Leaving the Telemetry page** while armed disarms on the way out.

> [!NOTE]
> **The uDV has no disarm frame.** **Disable** on the uDV (or the cockpit) stops the app listening, but the uDV keeps streaming until it reboots. Power-cycle the uDV if you need its stream off.

## The firmware version chip

On the **AMS**, **ECU** and **uDV** tabs, a chip at the top right shows the firmware actually running on the board, for example `ECU v1.2.0 · <git hash>`. The AMS chip also shows the board's node ID, and the uDV chip shows its git hash only. Compare it with the build you flashed to check that the flash took. The cockpit doesn't show the chip.

## What each board shows

### AMS

![AMS tab with cell voltage and temperature grids](images/telemetry-ams-cells.png)
*AMS tab: pack spread, then one tile per cell voltage (mV) and per cell temperature (°C).*

| Card | What it tells you |
|---|---|
| **FSM extended status** | AMS **State** and **Mode**, LEDs for **TSMS**, **DASH_CHG** and **AMS_OK**, and the **PEC errors** count. A latched fault shows a red **latched** line with the reason. |
| **HV relays & current** | **AIR−**, **AIR+**, **Precharge** and **AMS_OK**, plus **Pack voltage**, **Pack current**, **State of charge**, **Accu current** and **DC-DC current**. Relay bits are what the firmware *drives*, not proof a contactor physically closed. Current is + for discharge, − for charge. |
| **Pack spread** | Max − min cell voltage in mV, with min and max. A healthy pack is under about 30 mV under load. |
| **Cell voltages** | 5 modules × 19 cells = 95 tiles in mV. Green is normal (yellow-green low, deep green full). Red is out of range (below 3.0 V or above 4.2 V). Grey means no reading yet. |
| **Cell temperatures** | 5 modules × 40 sensors = 200 tiles in °C, green to red. Anything over 60 °C blinks. |

A red **Crash on previous boot** banner means the AMS recorded a crash (stack overflow or memory failure) on the boot *before* this one. A **Schema drift suspected** warning means the AMS sent a different number of frames than this version of MingoCAN expects. Update MingoCAN or tell the software team.

**DASH_CHG** is a momentary button. Reading 0 during Run/Charge after it's released is normal.

### ECU

![ECU tab](images/telemetry-ecu.png)
*ECU tab: vehicle FSM, pedals, brake, inverter, fault layers and torque derates.*

| Card | What it tells you |
|---|---|
| **Vehicle FSM** | The car's state, the inverter state, **manual** or **driverless**, flags (**Power cap**, **T11.8/9**, **RTDS**, **Precharge**, **Start btn**), torque %, torque command and minimum cell voltage. A red **TX dropped** pill means the ECU lost a CAN frame since boot. Take it seriously. |
| **Pedals (APPS)** | Both throttle sensors as % and raw, their difference (**APPS Δ**, ⚠ over 10 %) and raw brake. |
| **Brake** | Brake % and pressure in bar. |
| **Inverter** | What the inverter reports vs. what the ECU commands, the fault code (**active** or **latched**), DC-bus voltage, motor rpm, and board, power-stage and motor temperatures. |
| **Inverter fault layers** | The L1 (power stage) and L2 (machine control) conditions under the fault code. If L1 is live, a red banner says **the fault will not clear over CAN**. Check the hardware (HVIL, connectors) instead of retrying. |
| **Torque derates** | Which derate is capping torque: the **cell** (low-cell) cap and the **pack** (thermal) cap, with the voltages and temperatures they used. |
| **Inverter limiting?** | Requested vs. estimated torque and the motor currents, to tell whether the inverter is the limit. |
| **Power & efficiency** | Shaft, AC and DC power, plus motor and total efficiency (shown at higher power only). |
| **Firmware health** (ECU tab only) | Running tasks, heap, uptime, reset cause, last fault and **pedal cal**. |
| **DV** | The ECU's view of the uDV: R2D request, command stream, AS state and DV torque. **AS emergency** flags an emergency stop from the uDV. |

Fields worth knowing:

- **pedal cal**: `loaded` means a stored pedal calibration is in use. Anything else means compile-time defaults. MingoCAN can't write a calibration.
- **stubs:** (in Firmware health) means a bench build that's faking inputs. **You should never see it on the car.**
- **reboot-to-BL refused (in drive)** means the ECU refused to enter its bootloader because the car was in drive. Leave drive or power-cycle before you [flash](Flashing-over-CAN).
- **(stale)** after the AS state means the ECU hasn't heard from the uDV recently. You're seeing the last known value.

### uDV

![uDV tab](images/telemetry-udv.png)
*uDV tab: steering calibration, live steering angle and EBS pressures.*

| Card | What it tells you |
|---|---|
| **Steering calibration** | The **Calibrate steering…** button and the current calibration phase. |
| **Steering angle** | Live wheel angle (LWS), the steering motor state, and actual vs. target angle. |
| **EBS pressures** | EBS init state and both air-tank pressures in bar (0–10), with a **>1.0** flag for each tank. |
| **Autonomous system** | AS state, ASSI, EBS init, the selected **mission**, and flags (**ASMS**, **TS**, **EBS**, **ASB**, **Brakes**, **R2D**, **Standstill**, **SDC open**). **stubs** other than `none` means a non-race build. |
| **RES / steering** | Remote emergency stop status (**E-stop**, **Go**, …), steering motor, radio quality and RES age. |
| **/dv pipe** | The autonomous pipeline's status, acceleration and steering commands, and how old they are. |
| **Firmware health** | **IWDG keep-alive** (green only when fresh), heap, uptime, stalled task and emergency latch. |
| **CAN health** | Bus-off, error-passive, warning and ACK-error flags, plus error counters. |

## How to calibrate the steering (uDV)

This teaches the uDV the steering's mechanical limits and saves the centre, half-range and motor soft-limit on the board.

> [!WARNING]
> **The steering motor moves on its own** during the homing and verification sweep, and the result is written to the uDV. Lift the car so the front wheels are off the ground, and keep hands clear during the sweep. See [Safety](Safety).

![Steering calibration confirmation](images/telemetry-udv-calibrate.png)
*The "Car elevated?" check before calibration starts.*

1. Put the car on stands with the front wheels off the ground.
2. On the **uDV** tab, arm with **Enable uDV telemetry** → **Yes, arm**. The calibration card only appears once uDV frames are arriving.
3. Click **Calibrate steering…**. A dialog asks **Car elevated?**
4. Click **Yes, calibrate** (or **Cancel**).
5. Follow the prompts in the dialog. A checklist (**End-stop 1**, **End-stop 2**, **Return centre**, **Verify sweep**, **Save**) shows where you are:
   1. Turn the wheel **fully** to one stop and hold about 2 s. The angle has to pass 30°, and the dialog tells you when it has.
   2. Turn **fully** to the other stop and hold about 2 s.
   3. Return the wheel near centre (within ±15°).
   4. Let go. The motor homes and sweeps on its own.
6. Wait for **Calibrated & saved.**, then click **Close**.

To stop partway, click **Abort**. **Close** only hides the dialog. It doesn't stop a calibration in progress. If it shows **Calibration failed.**, the reason is shown next to it. Fix it and start again.

## Related

- [Bus Monitor](Bus-Monitor): raw frames and DBC signals, plus **⚡ Activate telemetry**
- [Board Health](Board-Health)
- [Safety](Safety)
- [Command Line](Command-Line): `pit-diag listen` (send-silent) and `pit-diag stream`
- Deep reference: [TELEMETRY.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/TELEMETRY.md)
