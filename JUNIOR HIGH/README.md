# JUNIOR HIGH

A demo for a stock 128K IBM PCjr, from a 128K cartridge at D000h. It loops (about 2:53).

Files: `JUNIORHI.BIN` (raw 128K, D000h), `JUNIORHI.jrc` (the same with a 512-byte cartridge header)
and `JUNIORHI_short.jrc` (last 512 unused bytes cut off, so the file is exactly 131072 bytes).

## Parts

| Time | Part | How it works |
|------|------|--------------|
| 0:00 | Intro text | 160x200x16 |
| 0:13 | Title picture | 320x200x16, moving floor grid and stars by palette |
| 0:26 | Tunnel | still image, palette animation only |
| 0:45 | Rotozoomer | generated code per angle in ROM, 256x256 texture in RAM, 160x100 line-doubled mode, about 12 fps |
| 1:11 | Plasma | 160x100 line-doubled mode, `lodsw / add ax,dx / stosw`, about 15 fps |
| 1:30 | Filled vectors | geometry precalculated, scanline filled in real time (painter's order), about 14 fps |
| 1:55 | Copper bars and sine scroller | 160x100; bars 60 Hz from the timer interrupt (hblank polling), scroller 30 Hz, 8 pixels per update |

Music: three tone channels and noise on the SN76489, 150 bpm, played from the frame interrupt.

## Build
`python3 build.py` (needs nasm and Pillow). `gen.py` makes art, tables, code and geometry,
`music.py` the soundtrack, `demo.asm` is the program.

## Test status
The first version's .BIN ran on a real PCjr; its .jrc was not accepted by a BackBit Pro. This
version has only been run in the emulator harness (MartyPC core, stand-in BIOS), now with CPU wait
states enabled (the first version's figures were measured without them) and with video wait states
on the first 128K. That model is still not calibrated against real hardware.

Things to check on hardware:
1. Does the BackBit accept either .jrc?
2. 160x100 parts (rotozoomer, plasma, finale): stable picture, correct switch from and to 200 lines.
3. Raster bars: steady and present in every frame.
4. Smoothness of the scroller and the 3D part.
5. Sound level and the SN76489 multiplexer setting (port 61h).

Credits: raster bar poll loop and the cartridge takeover sequence follow Scali's INTROjr rework
(https://github.com/Scalibq/INTROjr).

The harness (source package, `harness/`) needs MartyPC at the commit in `martypc-commit.txt` with
`martypc-pcjr-waits.patch` applied; adjust the paths in `Cargo.toml`.
