# build305 dev board

A small ESP32-C6 dev board that every hacker at **build305** (Miami, April 10-11, 2027) takes home.
About 150 boards, fabrication and assembly sponsored by PCBWay.

## Features

- ESP32-C6-WROOM-1-N8 (Wi-Fi 6, BLE 5, 802.15.4)
- Native USB-C (flash and serial over USB, no bridge chip)
- AP2112K-3.3 LDO with USBLC6 ESD protection
- EN (reset) and BOOT buttons
- WS2812B RGB LED on IO8, power LED
- Qwiic / STEMMA QT connector (JST-SH 4-pin, I2C)
- Two 13-pin 2.54 mm headers, 0.9" apart (breadboard friendly), every pin labeled on both sides
- Back silkscreen: build305 wordmark, QR to the docs, PCBWay logo

## Board

- 2 layers, 85 x 38.1 mm, all parts on top
- Blue solder mask, white silkscreen
- Antenna end overhangs nothing: keep metal and GND away from the module's antenna area
- Boot pins are starred on the silkscreen: IO8*, IO9*, IO15*

## Pinout

Top row (left to right): GND, IO9, IO18, IO19, IO20, IO21, IO22, IO23, IO15, TX, RX, IO3, IO2
Bottom row (left to right): 5V, GND, 3V3, EN, IO4, IO5, IO6, IO7, IO0, IO1, IO8, IO10, IO11

(Orientation: USB-C on the right edge, module on the left.)

## Files

- `devboard.kicad_sch`, `devboard.kicad_pcb`, `devboard.kicad_pro`: KiCad 10 project (drawn in Kelvin)
- `libs/`: custom footprints and symbols
- `bom.csv`: bill of materials with MPNs
- `docs/`: PCBWay logo assets

## Fabrication

Final DRC and exports are done in KiCad 10: Gerbers + drill, BOM, CPL, schematic PDF.
Order notes: 2 layers, 1.6 mm, blue mask, white silk, turnkey assembly by MPN.

## Status

Schematic and routing done, DRC clean, back silkscreen placed.
Open: RGB LED part (WS2812B needs ~3.5 V data at 5 V supply), header MPN and who solders them, final 3D check, exports.

## License

TBD
