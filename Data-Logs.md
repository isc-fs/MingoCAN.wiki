# Data Logs

Boards record car data to a microSD card. The **Data logs** page pulls those files off over CAN, so you can grab the run you just did without opening anything up or removing the card.

It's **read-only**. Files are copied off the card, and nothing on the card is changed or deleted.

![Data logs page with the newest file at the top](images/data-logs.png)
*The newest log sits at the top with one button. Older files are listed below, grouped by whether you already have them.*

> [!IMPORTANT]
> **The last few minutes of a run aren't on the list yet.** The board starts a new file every 5 minutes (or 4 MiB), and the file it's writing *right now* only appears once it's sealed, which happens the next time the board boots. **Power-cycle the car, then click Check again.**

> [!NOTE]
> **It takes minutes, not seconds.** Transfers run at about **10–20 kB/s**: a full 4 MiB file is 3.5 to 7 minutes, and a whole card can take 20–35 minutes. Every button shows an estimate. If the bar is moving slowly, nothing is wrong.

## Before you start

- Pick an adapter **and a channel** on the [Adapters](Adapters) page. Without one, the page shows **No adapter selected** and a **Go to Adapters** button.
- The board must have low voltage on and be **running its application**. Logs are served by the application firmware, not the bootloader. If you just flashed with *Start the app after flashing* turned off, the board has nothing to answer with.
- Stop the [Bus Monitor](Bus-Monitor) if it's running on the same adapter.

## How to download the newest log

1. Open **Data logs** (under **Observe**). The page checks the card straight away. You'll see *Checking the card on AMS 0x02…*.
2. Check **Logs from** is set to the right board: **ECU**, **AMS** (the default) or **UDV**, or **Custom** for any other node ID. This is separate from the node ID on the Adapters page.
3. Pick the file type tab: **LOG files**, **IMU files**, **CEL files** or **ELE files**. Each tab shows how many files are new.
4. Click **Download newest · ~…** (or just press **Enter**, since the button is focused).
5. Wait for the progress panel to finish, and stay on the page.
6. A green banner confirms *Saved … · CRC verified*. Click **Show in folder** to open it.

## How to download several files

- **Everything you don't have yet:** click **Download all N new** in the top card. Files are taken newest first, so stopping halfway still keeps the most recent data.
- **Only some files:**
  1. In **New on the card**, tick the boxes next to the files you want.
     - Tick the box in the header row to select all of them (click again to clear).
     - Tick one file, then **Shift-click** another to select every file between them.
  2. Click **Download selected (N)**.
- **One file:** click **Download** on its row.

## While a file downloads

![Download in progress](images/data-logs-downloading.png)
*The top card turns into a progress panel: percentage, bytes, speed and time left.*

The top card shows the file name, **file X of Y**, a progress bar, the speed in kB/s and the time left (in total, when there's a queue). It also lists which files are next.

- **Stop after this file** finishes the current file, saves it, then stops the queue. It only appears when more files are queued.
- **Cancel now** stops right away. The current file is **not** saved.
- **Stay on this page.** If you try to switch pages, MingoCAN asks first (**Stay** or **Leave and cancel**). Leaving cancels the download, and the file isn't saved.
- *waiting for AMS to answer…* means no data has arrived for a few seconds. A busy bus can do this. The transfer resumes on its own from where it stopped.

If a download fails or is cancelled, nothing is saved. Click the button again and it restarts from the beginning of that file.

## Where files are saved

The **Saving to** line shows exactly where the next file will go. By default that's:

```
Documents/MingoCAN Logs/<AMS|ECU|UDV>/<YYYY-MM-DD>/
```

There's no save dialog. Files go straight there.

- The date is the **download** date, not the date of the run (the card has no clock).
- **one folder per day**: untick it to put files straight into the board folder, with no date folders.
- **Open folder** opens the board folder in your file browser.
- **Change…** picks a different main folder. MingoCAN remembers it, and the board and date folders are still created inside it. **Use default** goes back to `Documents/MingoCAN Logs`.

If you download a file you already have, the new copy is saved alongside it (for example `LOG0003_2.CSV`). Nothing is overwritten.

## What's in each file type

Every 5-minute window gets one file of each type, sharing a number (`nnnn`):

| Tab | File | What's in it |
|---|---|---|
| **LOG files** | `LOGnnnn.CSV` | AMS state, cell voltages and temperatures |
| **IMU files** | `IMUnnnn.BIN` | IMU raw readings, 100 Hz |
| **CEL files** | `CELnnnn.BIN` | Every cell-voltage read and current sample, 5 Hz |
| **ELE files** | `ELEnnnn.BIN` | Pack current (mean / min / max per window) and DC-bus voltage, 100 Hz |

All files from one window share the same `tick_ms` clock, so you can line them up with `LOGnnnn.CSV`.

Older cards have `IMUnnnn.CSV` instead, and no CEL or ELE files.

### .BIN files are decoded to .csv automatically

![A CEL file saved and decoded](images/data-logs-decoded.png)
*A `.BIN` file arrives with a matching `.csv` beside it. The banner shows how many records were decoded.*

The `.BIN` files are binary. As soon as one is saved, MingoCAN decodes it to a `.csv` next to it, so `CEL0047.BIN` comes with `CEL0047.csv`. Open the `.csv` in a spreadsheet or Python. **Show in folder** points at the `.csv`.

The `.BIN` is kept too, because it's the CRC-checked original. If a `.BIN` can't be decoded, the download still succeeds and a yellow banner tells you the `.csv` is missing. You can decode it later with the CLI's `logs decode` (see [Command Line](Command-Line)). A file cut short by a power-off only loses its last partial record.

## Already-downloaded files fold away

Nothing can be deleted from the card, so each laptop keeps its own list of what it has downloaded. Every check sorts the card into groups:

![The file groups](images/data-logs-groups.png)
*New on the card, Already downloaded and Hidden. Missing on disk appears in amber when it applies.*

| Group | What's in it | Actions |
|---|---|---|
| **New on the card** | Not downloaded on this laptop yet. Open. | **Download**, **Hide**, **Hide all** (asks first), checkboxes |
| **Missing on disk** | Downloaded before, but the copy has been moved, deleted or changed size. Always open, in amber. | **Download again**, **Forget** (treat it as new) |
| **Already downloaded** | A copy is on this laptop at exactly the listed size. Collapsed, click to open. | **Show**, **Download again** |
| **Hidden** | Files you dismissed with **Hide** or **Hide all**. Collapsed. | **Unhide**, **Unhide all** |

Things worth knowing:

- **Hiding never deletes anything**, on the card or on disk. It just tidies the list on this laptop.
- A file only counts as downloaded once its CRC check passed and it was saved, and only while that copy is still there.
- A file you download during this visit stays in **New on the card**, marked **saved ✓** with a **Show** button. It moves to **Already downloaded** on the next check.
- The list is **per laptop**. Another laptop starts with everything as new.
- *This card doesn't match earlier downloads* means the card was probably reformatted or swapped, so everything shows as new.

## Troubleshooting

| What you see | What to do |
|---|---|
| **No answer** in the top card | Check that the low-voltage system is on, **Logs from** is the right board, and the board is running its application (not sitting in the bootloader). Then **Check again**. |
| *No … on the card*, or a run is missing its end | The file being written isn't listed until it's sealed. Power-cycle the car, then **Check again**. |
| *The card changed since it was listed* | The board restarted mid-download. MingoCAN lists the card again. Check the newest file and download again. |
| A download stopped partway | Click the button again. It restarts that file from the beginning. |

## Related

- [Telemetry](Telemetry): watching the car live instead of after the run
- [Adapters](Adapters)
- [Command Line](Command-Line): `logs list`, `logs pull`, `logs decode`
- [Troubleshooting](Troubleshooting)
- Deep reference: [DATA_LOGS.md](https://github.com/isc-fs/MingoCAN/blob/dev/docs/DATA_LOGS.md)
