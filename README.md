# Laser Pult for FluidNC — control your laser from a phone

A free web remote control ("pult") for diode laser engravers/cutters running **FluidNC** firmware.
The pult lives **on the laser board itself** (ESP32 flash), so any phone or tablet in the same Wi-Fi network
opens it in a browser — nothing to install on a computer. There is also a small Android app that opens
the pult full screen.

Jobs run **from the board's microSD card**: a Wi-Fi drop or a sleeping phone does not spoil the cut, and the
motion is smoother than streaming over a USB cable from a laptop.

<p>
  <img src="photos/pult-cutting-1.jpg" width="48%" alt="Pult on a phone while the laser cuts from the SD card">
  <img src="photos/pult-cutting-2.jpg" width="48%" alt="Pult on a phone while the laser cuts from the SD card">
</p>

*The pult during a cut: the drawing with LightBurn layers (only the green layer is being cut), the red cross is the laser head.*

<p><img src="photos/pult-english.jpg" width="98%" alt="The pult in English: field, control and measuring panels"></p>

The interface is in **English** (`1-board-pult/`). The same pult in Russian is in `1-board-pult-russian/`; the two photos above show the Russian one.

## What it can do

- Field view of the whole work area with the drawing, zoom with two fingers, live laser head position.
- Files on the SD card: newest on top, preview, **▶ Start**, progress and remaining time, "lock file" so a stray tap does not open another one.
- Before starting (the original file is never changed, a copy `/pult/<name>_pult.gcode` is written):
  - turn LightBurn layers on/off and change their order, per-layer speed and power;
  - rotate (90° / 15°), make copies in a grid, move the drawing with a finger;
  - anchor points (9 points of the drawing box), **"Laser to point"**, **"Drawing to laser"**, **frame** with a weak beam;
  - **align** contours: to the table (corners/centre with a margin) or to each other (edges, centres), with undo;
  - where the head goes after the cut (as in file / table centre / stay / your own point);
  - **start from a place**: a slider over the cut length, or "where it stopped" after a STOP.
- During the cut: STOP / Pause / Resume, live speed and power correction, what is already cut is shown in orange.
- 🔔 Signal when the cut is finished: the laser buzzer and/or the phone (sound + vibration) — while the pult is open.
- Jog arrows (0.1 / 1 / 10 / 50 mm) that do not leave the table, homing, "release motors" to move the head by hand.
- Laser "mark" (weak beam to see where the head is), measurements with the beam (save as SVG/DXF).
- Panels can be reordered, hidden, coloured; layout is remembered on the phone.

## What you need

- A laser with an **ESP32 board** that can run FluidNC. Tested on **MKS DLC32 v2.1**, FluidNC **v4.0.3 esp32-wifi**.
- A **microSD card** in the board (FAT32).
- A phone (Android app or any browser; iPhone — Safari).
- Optional: LightBurn (to prepare files and position over Wi-Fi or USB).

---

## Step 1. Flash FluidNC

> Your board's original firmware will be replaced. Save the vendor firmware/tool first if you may want to go back
> (for MKS DLC32 — MKS Laser Tool and the stock .bin from the MKS GitHub).

1. Connect the board to a computer with USB.
2. Open **https://installer.fluidnc.com** in Chrome or Edge.
3. Choose FluidNC, your COM port, version (tested **v4.0.3**), **wifi** variant, **Fresh install**, with **WebUI**.
4. Wait until it finishes and the board restarts.

## Step 2. Config file (pins, size, speed)

1. Take `2-firmware/config.yaml` (MKS DLC32 v2.1 example) and change for your machine:
   `max_travel_mm` (working area), `steps_per_mm`, axis directions. Notes are at the top of the file.
2. Connect to the board (Step 3), open the FluidNC WebUI, upload `config.yaml` to the **flash** (not SD), restart.
3. After power on the board is in **Alarm** — that is normal. Press **🏠 Homing** in the pult.

## Step 3. Wi-Fi

After flashing, the board creates its own Wi-Fi access point **FluidNC** (password `12345678`), address
**http://192.168.0.1**. To put the laser into your home/workshop Wi-Fi, open the WebUI terminal (or the pult
terminal) and send:

```
$Sta/SSID=YourWiFiName
$Sta/Password=YourWiFiPassword
$WiFi/Mode=STA>AP
$Hostname=laser
$Bye
```

`$Bye` restarts the board. Now it is in your network as **http://laser.local** (if your phone resolves `.local`)
or by its IP (look in your router; it is a good idea to reserve a fixed IP for the board in the router).
If your Wi-Fi is not available, the board falls back to its own access point `FluidNC`.

## Step 4. Put the pult on the board

Files are in `1-board-pult/` (English) or `1-board-pult-russian/` (Russian) — take one of them. Upload to the board **flash** (WebUI → flash files), names exactly as here:

| File | What |
|---|---|
| `404.htm.gz` | the pult itself (yes, this name: FluidNC shows it as a page) |
| `pult.json`, `pult-icon.png` | icon and name for "Add to Home screen" |

The flash is small (~192 KB). If there is no space, delete language files of the WebUI.
Upload from a computer by command line (replace the IP; first delete the old `404.htm.gz` if any):

```
curl -F "404.htm.gzS=SIZE_IN_BYTES" -F "myfile[]=@404.htm.gz;filename=404.htm.gz" http://192.168.0.1/files
```

Open **http://laser.local/pult** (or `http://<IP>/pult`) on the phone.
`source/pult.html` is the same pult not compressed (to read or change). Opened from a computer as a file, it runs
in **demo mode** (simulated laser) — handy to try everything without a machine.

## Step 5. SD card

FAT32. Create folder **`laser`** and put your G-code there. The pult creates **`zamery`** (measurements) and **`pult`**
(the copies it cuts) by itself.

To put files on the card: the FluidNC **WebUI** (`http://laser.local` → SD card → upload), or take the card out and use a card reader.

## Step 6. Phone

- **Android:** install `3-android/LaserPult-1.0.apk` (allow installing from unknown sources). The app tries
  `laser.local`, `fluidnc.local`, `192.168.0.1`; if your board has another address — type it on the
  "board does not answer" screen (this one app screen is still in Russian: type the address into the field and press the lower button). The pult itself is updated on the board, the app does not need updates.
- **iPhone / other:** open `http://laser.local/pult` in Safari → Share → **Add to Home Screen**.
- The phone must be in the same Wi-Fi as the laser (mobile data off if it interferes).

## Step 7. First settings in the pult

1. Panel **⚙ Settings** (at the bottom): set your **table size X × Y** in mm → **Save**.
2. Menu **⌖** in the middle of the arrows → **🏠 Homing**. The table limits of the arrows work only after homing.

## Step 8. LightBurn over Wi-Fi (optional)

LightBurn can talk to FluidNC over the network (telnet port 23):

1. **Devices → Create Manually → GRBL** → connection **Ethernet/TCP** → address = board IP (or `laser.local`), port **23**.
2. Working area = your table, **origin front-left**, "auto-home on startup" — as you like.
3. Device settings: **S-value max = 1000**.
4. Use the network/USB connection for **framing and positioning**. For long cuts: **File → Save GCode**
   (`.gcode`), put it on the SD card (WebUI or card reader, see Step 5) and start it from the pult.
   One file can hold several LightBurn layers (colours) — in the pult they can be switched on/off.

## Using the pult — buttons

| Panel | Buttons |
|---|---|
| **Field** (time and file name in the title) | 🔍 Zoom to head · 📌 Drawing locked (unlock to drag it with a finger) · 🎯 Pick point (tap the field — the head goes there) · ✖ Remove drawing · ⤢ Whole field |
| **Rotate drawing** | ↺ 90, ↺ 15, 0°, ↻ 15, ↻ 90, slider |
| **Copies** | − / + copies in X and rows in Y, gap |
| **Anchor points and frame** | 9 arrows choose the anchor point · ➜ Laser to point · ⌖ Drawing to laser (the drawing moves so that the chosen point is under the laser) · ⬚ Frame · 🔆 Mark |
| **Align** | **To the table**: 9 arrows, margin in mm · ↶ Undo · **Contours to each other**: 👆 Pick contours, then left/right/top/bottom edge, centers in a column/row, center to center · ↺ Contours - as in file |
| **After the cut the head goes** | As in file / Table center / Stay / 📍 Own point |
| **Control** | ⏹ STOP · ⏸ Pause · ▶ Resume · ▶ Start file · ⏭ Start from place (slider, from the beginning, where it stopped) · 🔔 signal on the laser / 📱 on the phone |
| **Jog** | step 0.1/1/10/50 mm, arrows; **⌖ menu**: 🏠 Homing · ⌖ To machine corner X0 Y0 · 🖐 Release motors (move the head by hand; then do Homing) |
| **Files on the SD card** | 🔄 Refresh · 🔓/🔒 Lock file · tap a file to show it on the field · ▶ Start · cut settings per layer (speed/power, mm/min or mm/s) · kerf offset |
| **Measure** | move with the beam, record points, save SVG/DXF |
| **Aiming beam** | mark power 0.5 / 1 / 3 % — tap: on, tap again: off (auto off after 2 min) |
| **Settings** | table size; support the author |
| **Terminal** | any FluidNC command (`$H`, `$X`, `?` …) |

Top right: 🔒/🔓 — unlock to drag panels; ✏️ — hide buttons, colour panels.

## Safety

A laser burns eyes and starts fires. **Wear laser goggles for your wavelength, never leave a running laser,
keep an extinguisher nearby.** The hardware Reset/E-stop and power switch must stay within reach — the phone
is not an emergency stop. Software is provided **as is, without any warranty** — you use it at your own risk.

## Support the author

The pult is free. If it helped you and you want to say thanks — crypto (optional):

**USDT, network BNB Smart Chain (BEP20) only:** `0x89bBcaf37EB703EFCDD40D4A3a72149448fc4E59`

**USDT or TRX, network Tron (TRC20) only:** `TJSWVH5dhyeEMG6Ub2peatTgCxdf12a8TE`

> ⚠️ Pick the network carefully: send to each address **only from its own network**. A transfer from a different network will be lost forever.

## License

Free to use, copy and change, including for your own commercial work with the laser.
Please keep a link to the original. No warranty. FluidNC is a separate project (GPL-3.0) by its authors.
