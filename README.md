# ATLAS 370

An interactive 3D atlas of the public evidence on Malaysia Airlines flight MH370: the flight path and radar, the Inmarsat satellite arcs, the debris finds, the search areas and the main theories, on a globe, a regional map and a flight view of the aircraft.

Developed by Alili Mohamed Bahaeddine.

> Developed for illustration, research and educational purposes only. Built entirely from public data; results are speculative.

## Download and run (Windows)

1. Download `ATLAS370-win64.zip` from the [latest release](../../releases/latest).
2. Unzip it anywhere.
3. Run `ATLAS370/ATLAS370.exe`.

Windows may show a SmartScreen warning because the program is not signed: choose **More info → Run anyway**.

**Needs:** Windows 10 or 11 (64-bit) and a graphics card with DirectX 11 or 12; recent integrated graphics are enough. About 2.7 GB of disk space, and 1.2 GB more for the ocean data of the drift simulation.

## Using it

- It opens as a normal window. Resize it or maximise it; **F11** or **Alt+Enter** switch to full screen, and the **Graphics** page has the same choice.
- On a laptop or an older PC, the **Graphics** page (the gauge icon on the left) sets the picture quality. **Auto** finds what the computer can keep smooth; clouds, sea, city, shadows and a frame limit can also be set one by one.
- **Space** plays and pauses the timeline; the arrow keys step through the events.
- Everything in the archive can be browsed, and the simulations (flight paths, descent, sinking and seabed, debris drift) run built in: open **Run a simulation**, pick one, press **Start**. Nothing else to install.
- The drift simulation needs the ocean current data (BRAN2020, 1.2 GB). The first time, the app offers to download it with one click (from this repository's releases, `ATLAS370-ocean-currents-BRAN2020.zip`); it is kept on the computer after that.
- Results are saved under `%LOCALAPPDATA%\ATLAS370\runs`.

## Contents of this repository

The program itself is in the [releases](../../releases) (it is too large for the repository).

- `CREDITS.md` — the software, photos and sources used, with their licences.
- `LICENSES/` — the licence texts of the third-party parts (`LICENSES/python/` for the simulation engine's Python packages).

This project is not connected with, or endorsed by, Malaysia Airlines. Its name and logo are trademarks of their owner and appear only because the real aircraft carried them.

The data are taken from public reports and releases (ATSB, Geoscience Australia, CSIRO, DST Group, the Malaysian investigation, Inmarsat's published log and others). See `CREDITS.md`.
