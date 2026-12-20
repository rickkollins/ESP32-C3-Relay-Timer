# PClub Door Timer — 7-day Wi-Fi timer for an ESP32-C3 2-relay module

Firmware that turns an ESP32-C3 dual-relay board into a weekly timer switch
for the **Front Door** and **Back Door**. Each relay has its own 7-day
schedule with up to 50 on/off periods per day. The board serves its own
phone-friendly web app, **PClub Door Timer**, so any iPhone or Android phone
can set it up in a browser. There is no app to install.

<p>
<img src="docs/home.png" width="180"> <img src="docs/sched.png" width="180">
<img src="docs/week.png" width="180"> <img src="docs/overview.png" width="180"> <img src="docs/settings.png" width="180">
</p>

## Features

- **Two relays — Front Door and Back Door — with independent 7-day
  schedules.** Each day can have up to **50 on/off periods** per relay; add
  them one at a time as needed. A period whose off time is earlier than its on
  time runs overnight (e.g. 22:00 → 06:00).
- **Home:** live state of each relay, a 24-hour timeline for today with a
  "now" marker, the next switching time, and an Auto / Always on / Always off
  override.
- **Schedule:** pick a relay and a day, then **Add period** (it fills the
  next free gap) and edit times with the phone's time picker. **Repeat…** fills
  a day with a pattern such as "on 5 min every 30 min, 08:00–20:00". Copy a day to weekdays / weekend / all days (and optionally to the
  other relay). Changes are saved to the board only when you tap **Save**.
- **Week:** an at-a-glance 7-day chart per relay; tap a day to edit it.
- **Overview:** the saved schedule day by day. **Calendar** draws the whole
  week as a grid with hours down the side and each door in its own color and
  lane, with a red line at the current time. **Day by day** lists every on/off
  period for each door, including overnight carry-overs from the day before,
  outlines the periods that are on right now, and totals the on-time. Tap a
  day to edit it.
- **Settings:** relay names, time zone, clock sync from your phone, home Wi-Fi
  (with network scan), hotspot password.
- Everything is stored in flash and survives power cuts (the schedule in
  LittleFS, one small file per relay per day; settings in NVS).

## Why Wi-Fi rather than Bluetooth

iPhones can't talk to Bluetooth devices from a web page (Safari has no Web
Bluetooth), so a Bluetooth version would need a native app. Wi-Fi works from
any phone's browser, and the board makes its own hotspot so you don't need a
router.

## Flash the ready-made firmware (easiest)

No Arduino IDE needed. GitHub builds the firmware on every change and
publishes it as the **latest** release of this repository:
https://github.com/rickkollins/ESP32-C3-Relay-Timer/releases/tag/latest

| File | Flash at | Use it for |
|------|----------|------------|
| `RelayTimer-esp32c3-full.bin` | `0x0` | A new board, or starting clean. **Erases** the saved schedule and settings. |
| `RelayTimer-esp32c3-app.bin` | `0x10000` | Updating a board that already runs the timer. Keeps the schedule and settings. |

Never flash `app.bin` at `0x0`: it overwrites the startup code and the board
won't start or show its hotspot (flash the full image to recover).

### First install

1. Download **RelayTimer-esp32c3-full.bin** from the latest release.
2. Plug the board into a computer by USB.
3. In Chrome or Edge, open https://espressif.github.io/esptool-js/ and click
   **Connect** (1), then pick the board's port. If it isn't listed, hold
   **BOOT**, tap **RESET**, release **BOOT**, and try again.

   <img src="docs/flash-connect.png" width="500">

4. Once it says **Connected to device: ESP32-C3**, click **Erase Flash** (2)
   and wait for it to finish.
5. Set **Flash Address** to `0x0` (3), click **Choose File** and pick
   `RelayTimer-esp32c3-full.bin` (4), then click **Program** (5). Use **only
   this one row**: don't click Add File, because an extra row makes the
   second write fail.

   <img src="docs/flash-program.png" width="500">

6. When it says the hash is verified, **unplug the board and plug it back
   in**. Pressing RESET alone can leave it waiting in download mode.
7. On your phone, look for the Wi-Fi network **RelayTimer-XXXX** (see
   [Set it up from your phone](#set-it-up-from-your-phone)).

From a terminal instead: `pip install esptool`, then
`esptool --chip esp32c3 erase_flash` and
`esptool --chip esp32c3 write_flash 0x0 RelayTimer-esp32c3-full.bin`.

### Updating later

Same steps, but skip **Erase Flash** (2), set the address (3) to
**`0x10000`** and choose **RelayTimer-esp32c3-app.bin** (4)
(`esptool --chip esp32c3 write_flash 0x10000 RelayTimer-esp32c3-app.bin`).
Your schedule, names and Wi-Fi settings are kept. The firmware version is
shown under **Settings → Device**.

## Relay pins

Relay GPIOs vary between ESP32-C3 relay modules, so check the silkscreen or
the seller's pin list, then pick them under **Settings → Hardware** in the app
(default GPIO 5 for relay 1 and GPIO 6 for relay 2). To test, set a relay to **Always on** on the Home tab
and listen for the click. If a relay is on when the app says off, change
**Relay switches on when the pin is** to **LOW**. GPIO 11–17 (flash) and
18/19 (USB) can't be chosen; GPIO 2, 8 and 9 are boot pins, so use them only
if the board wires its relays there.

## Build it yourself (Arduino IDE)

You need Arduino IDE 2.x with the **esp32 by Espressif** boards package (v3.x)
and the **ArduinoJson** library (v7) from the Library Manager.

1. Open `RelayTimer/RelayTimer.ino`.
2. Optionally change `DEFAULT_RELAY_PINS`, `DEFAULT_TZ`, `AP_DEFAULT_PASS`,
   or the period limit `MAX_SLOTS` (50).
3. Plug the board in by USB. **Tools → Board → ESP32C3 Dev Module**, enable
   **USB CDC On Boot** if your board uses native USB, keep a partition scheme
   with a SPIFFS area (the default **4MB with spiffs** does — the schedule is
   stored there), select the port under **Tools → Port**, and upload.

With `arduino-cli` installed, `tools/build.sh` builds the same .bin files
into `dist/`.

The Serial Monitor (115200 baud) prints the hotspot name and password.

## Set it up from your phone

### 1. Join the timer's hotspot

On your phone, join Wi-Fi **RelayTimer-XXXX** (password `relay1234` unless
you changed it). The app usually opens by itself; if not, browse to
**http://192.168.4.1**.

The board has no battery-backed clock, so the app sets its clock from your
phone the first time it connects. The time and CST/CDT appear in the top
right. If it says "Clock not set", tap **Sync**.

### 2. Check the relays (Home)

<img src="docs/home.png" width="240" align="right">

Home shows each door, whether it is on, when it next switches, and a 24-hour
timeline for today with a line at the current time.

- **Auto** follows the schedule.
- **Always on / Always off** hold the relay until you tap **Auto** again.
- The round **power button** switches the door on or off right away. It holds
  that state ("Held on · tap Auto for schedule") until you tap **Auto**.

<br clear="right">

<img src="docs/home-power.png" width="240">

### 3. Build the schedule (Schedule)

<img src="docs/sched.png" width="240" align="right">

1. Pick **Front Door** or **Back Door** at the top, then a day. The number
   under each day is how many periods it has.
2. Tap **Add period**. It fills the next free gap; tap a time to change it
   with the phone's time picker. A period whose off time is earlier than its
   on time runs overnight (e.g. 11:30 PM → 12:00 AM).
3. The trash icon on a period deletes it; the trash icon next to the day
   name clears the whole day.

<br clear="right">

Changes stay on the phone until you tap **Save** in the bar at the bottom
(**Discard** throws them away):

<img src="docs/sched-save.png" width="240">

**Repeat…** fills a day with a pattern, such as on for 5 minutes every 30
minutes from 8:00 AM to 8:00 PM. **Copy** (the icon next to the day name)
copies the day to other days (Weekdays, Weekend or All) and, optionally, to
the other door.

<img src="docs/sched-repeat.png" width="240"> <img src="docs/sched-copy.png" width="240">

### 4. Check the week (Week and Overview)

**Week** charts each door's 7 days with its total on-time. Tap a day to edit
it.

**Overview** shows the saved schedule. **Calendar** draws the week as a grid
with hours down the side, the Front Door in blue on the left of each day and
the Back Door in purple on the right, and a red line at the current time.
**Day by day** lists every period for each door, including overnight
carry-overs from the day before, outlines the ones that are on now, and
totals the on-time.

<img src="docs/week.png" width="240"> <img src="docs/overview.png" width="240"> <img src="docs/overview-days.png" width="240">

### 5. Settings

**Names and hardware.** Change the door names, the relay GPIO pins (default
GPIO 5 and GPIO 6) and whether a relay switches on with a HIGH or LOW pin.
See [Relay pins](#relay-pins).

<img src="docs/settings-hardware.png" width="240">

**Time.** The time zone defaults to **US Central** with daylight saving time
on. Untick **Daylight saving time** to stay on standard time all year.
**Timer clock now** shows whether the board is on CST or CDT. **Use phone's
zone** picks your phone's zone, and **Sync clock from phone** sets the clock.
Tap **Save time zone** after a change.

<img src="docs/settings-time.png" width="240">

**Home Wi-Fi (recommended).** Tap **Scan**, choose your network, enter its
password and tap **Connect**. The timer then keeps exact time from the
internet (and recovers it after a power cut), and you can reach it on your
home network at **http://relaytimer.local** (Android may need the IP shown in
Settings instead). The hotspot stays on either way. You can also change the
hotspot password here.

<img src="docs/settings-wifi.png" width="240"> <img src="docs/settings-scan.png" width="240">

> **Power cuts without home Wi-Fi:** the clock is lost when power drops. Until
> you open the app again (which re-syncs it), relays in **Auto** stay off.
> Joining home Wi-Fi avoids this.

## How the schedule works

- Days use the board's local time in the selected time zone.
- **Daylight saving time** is automatic. For US Central the clock moves to
  CDT at 2:00 AM on the 2nd Sunday of March and back to CST at 2:00 AM on the
  1st Sunday of November, and schedules follow local time. Untick **Daylight
  saving time** under Settings to stay on standard time all year. The app
  shows CST or CDT next to the clock.
- At any minute a relay in **Auto** is on if the minute falls inside any of
  that day's periods, or inside the overnight tail of the previous day's.
- **Always on / Always off** ignore the schedule until you go back to
  **Auto**. The choice is remembered across restarts.

## Editing the web app

The page lives in `web/index.html`. After changing it, regenerate the header
that gets compiled into the firmware:

```sh
python3 tools/embed_html.py
```

To work on the UI without hardware, run a fake timer and open
http://localhost:8000 in a browser (use the phone emulator in dev tools):

```sh
python3 tools/mock_server.py
```

## HTTP API

| Method | Path            | Body / result |
|--------|-----------------|---------------|
| GET    | `/api/state`    | clock, relay names / modes / on-off |
| GET    | `/api/schedule` | `{"maxSlots":50,"relays":[["on-off,on-off,…" ×7 days] ×2]}` — minutes after midnight, day 0 = Sunday |
| POST   | `/api/day?relay=0&day=1` | body `on-off,on-off,…` (text); replaces that relay's day |
| POST   | `/api/relay`    | `{"relay":0,"mode":"auto"\|"on"\|"off"}` |
| POST   | `/api/time`     | `{"epoch":1760000000}` sets the clock |
| GET/POST | `/api/settings` | `names`, `tz`, `ssid`, `pass`, `apPass`, `pins`, `activeHigh` |
| GET    | `/api/scan`     | nearby Wi-Fi networks |

## Troubleshooting

- **No RelayTimer Wi-Fi after flashing:** first unplug the board and plug it
  back in. If it's still missing, the usual cause is `app.bin` written at
  `0x0`: click **Erase Flash**, then program `RelayTimer-esp32c3-full.bin`
  at `0x0` as the only file, and unplug and replug again. A solid red LED is
  normally just power. To see what the board is doing, open
  https://espressif.github.io/esptool-js/, use the **Console** section
  (baud 115200), connect, and press **RESET** on the board. RelayTimer prints
  its version, the reason for the last reset, and whether the hotspot
  started. Repeating boot messages mean it is restarting: "brownout" points
  to a weak USB cable or port. If nothing prints, the flash didn't take:
  click **Erase Flash**, then program `RelayTimer-esp32c3-full.bin` at `0x0`
  again.

- **Hotspot drops every few seconds:** the board is trying to join a home
  network it can't reach (Wi-Fi shares one radio and channel). Fix the name or
  password, or clear the network name in Settings and tap Connect.
- **Relays click the wrong way round:** under **Settings → Hardware**, switch
  the pin level to **LOW** (or back to **HIGH**).
- **Nothing clicks:** the relay GPIOs are probably different on your board;
  change them under **Settings → Hardware**.
- **Nothing switches in Auto:** check the clock in the top-right corner of the
  app. If it says "Clock not set", tap **Sync**.
