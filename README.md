# STL AutoPrint

A Rinkhals app for the Anycubic Kobra 3 V2 printer (and other Kobra
printers with Rinkhals): it detects **.stl** files on the printer or a
USB flash drive and automatically generates **.gcode** from them, which
appears in the list of files to print (Moonraker/Mainsail, the printer
screen).

## How it works

- Every 5 seconds, the app scans Moonraker's `gcodes` directory and the
  USB drive (`/mnt/udisk`).
- For each new or changed `.stl` file, a simple Python slicer generates
  a `.gcode` file with the same base name in the `gcodes` directory.
- The model is centered on the 255×255 mm bed and placed on the bed.
  0.2 mm layers, outlines from triangle intersections, linear infill
  every 2.5 mm alternating X/Y, 0.4 mm nozzle, 1.75 mm filament.
- Start: ACE Pro slot selection, bed and nozzle heating, homing,
  purge line.

## Settings and end g-code

Settings page: `http://PRINTER-IP:7131/`

- ACE Pro slot (1–4, default 3),
- bed and nozzle temperatures,
- layer height,
- **end g-code** — your own G-code appended at the end of every
  generated file, e.g. an M300 buzzer melody after the print finishes.
  Oskar's M300 melody is entered by default.

Settings are saved in `settings.json` in the app directory.
After the settings are changed, the STL files are re-sliced from scratch.

Endpoints: `GET /` (page), `GET/POST /settings`, `GET /status`.

## Installation (.swu)

Rinkhals must be installed.

1. Download the .swu file for your model:
   - `app-stl-autoprint-k2p-k3.swu` — Kobra 2 Pro / 3 / 3 V2
   - `app-stl-autoprint-ks1.swu` — Kobra S1
   - `app-stl-autoprint-k3m.swu` — Kobra 3 Max
2. Copy it to a FAT32 USB flash drive as `aGVscF9zb3Nf/update.swu`.
3. Insert the flash drive into the powered-on printer and wait for the beep.
4. Enable the **STL AutoPrint** app in Manage apps.

## Limitations of the simple slicer

This is not a replacement for Anycubic Slicer Next / Orca. The slicer is
deliberately simple because it runs on the printer's weak processor:

- no supports — models with overhangs will come out poorly,
- one outline (wall), linear infill every 2.5 mm,
- no brim/raft, no bridging,
- one color/filament (the selected ACE slot),
- large models with many triangles take longer to slice.

For serious prints, still slice in a slicer on your computer.
STL AutoPrint is for quick, simple models straight from a USB flash drive.
