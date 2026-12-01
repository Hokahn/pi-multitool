# Firmware for the RP2040-Zero

`rp2040_micarray_8ch_16k.uf2` turns the RP2040-Zero into a USB microphone with 8 channels (16 kHz, 32 bit). It reads the four I2S data lines of the Sipeed Mic Array 6+1 at the same time.

## Flash it (once, on the Windows PC)

1. Hold the BOOT button on the RP2040-Zero and plug the USB-C cable into the PC.
2. Release the button. A drive named RPI-RP2 appears in Explorer.
3. Drag `rp2040_micarray_8ch_16k.uf2` onto this drive.
4. The drive disappears by itself. Windows shows a new microphone named Pico Microphone under Sound. Done.

## Wiring

| RP2040-Zero | Mic Array |
| --- | --- |
| GP0 | MIC_CK |
| GP1 | MIC_WS |
| GP2 | MIC_D0 |
| GP3 | MIC_D1 |
| GP4 | MIC_D2 |
| GP5 | MIC_D3 |
| GND | GND |

## USB channels

Channel 0 = D0 left, 1 = D1 left, 2 = D2 left, 3 = D3 left (middle), 4 = D0 right, 5 = D1 right, 6 = D2 right, 7 = empty. The board decides which microphone is left or right. The command `multitool-test calibrate` finds out which.

## Source

Built from https://github.com/denisgav/microphone-array-library-for-pico (MIT license), commit 01f3e68, example `usb_microphone_array`, Pico SDK 2.1.1, `PICO_BOARD=waveshare_rp2040_zero`. The only change is the missing `#include <stdint.h>` (see `patch_stdint.diff`).
