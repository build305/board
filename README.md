# build305 dev board 

small, beginner friendly dev board that every hacker at build305 will receive & take home

![front render](image.png)
![back render](image-1.png)

## features 
- esp32-c6-wroom-1-n8 (wi-fi 6 capable, ble 5, 802.15.4)
- native usbc — flash and serial over usb with no bridge chip (phew)
- ap2112k-3.3 LDO and USBLC6-2SC6 ESD protection 
- EN (reset) and boot buttons 
- WS2812B RGB LED on IO8 + power led 
- qwiic / stemma qt connector (jst-sh 4pin, i2c)
- two 13 pin 2.54mm headers, 0.9" apart for breadboards + every pin labeled 
- back silkscreen with build305 wordmark, a QR code to docs (currently being built), PCBWay logo (thanks for sponsoring <333)

## board details 

- 2 layer board, 85 x 38.1mm 
- blue solder mask & white silkscreen 
- boot pins are starred 

## pinout 

Top row (left to right): GND, IO9, IO18, IO19, IO20, IO21, IO22, IO23, IO15, TX, RX, IO3, IO2
Bottom row (left to right): 5V, GND, 3V3, EN, IO4, IO5, IO6, IO7, IO0, IO1, IO8, IO10, IO11

USB-C on the right edge, antenna on the left.

## schematic 

![schematic](image-2.png)

## firmware 

no custom firmware, running standard esp32-c6 firmware (im too lazy to make some FOR NOW :eyes:)

flashing: 

1. Plug in USB-C. If the board doesn't show up, hold **BOOT**, tap **EN**, then release BOOT to enter the bootloader.
2. Install [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c6/) or the Arduino ESP32 core, and select **ESP32-C6** as the target.
3. Build and flash, for example with ESP-IDF:
   ```
   idf.py set-target esp32c6
   idf.py build flash monitor
   ```
4. The RGB LED is on **IO8**, so a blink or rainbow test is a quick way to check the board.

## bill of materials 

see [`bom.csv`](bom.csv) , parts are chosen so PCBWay can source by MPN 

## build status 

design only submission (we are too broke for prototypes for now), passes DRC and ERC. will fabricate around january and ill update the repo with pics. 

## credits

fabrication and assembly by [PCBWay](https://www.pcbway.com)

