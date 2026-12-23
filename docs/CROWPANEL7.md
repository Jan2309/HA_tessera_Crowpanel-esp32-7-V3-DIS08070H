# Elecrow CrowPanel Basic 7.0 inch, ESP32-S3, experimental

This is the **Elecrow CrowPanel ESP32 Basic 7.0-inch HMI display** (SKU DIS08070H, PCB V3.0): a 7-inch 800 x 480 RGB
panel with GT911 capacitive touch, an ESP32-S3-WROOM-1-N4R8 (4 MB flash, 8 MB octal PSRAM), a PWM backlight and a USB-UART
port that serves as the log and flashing port.

A V3.0 panel was checked for this board file: the picture and its colours, touch, brightness, standby, night mode, lying
down and standing up, an update over Wi-Fi and a run over a night. About 100 KB of internal memory stayed free with a
small layout. A long run with a full layout and a unit whose GT911 answers at 0x14 have not been checked yet (see "What
to report while testing" below).

## Which board

- **PCB V3.0 only.** V2.x panels use other display settings, and this board file is not for them.
- **Not the CrowPanel Advance 7** (DIS02170A). That is other hardware.

## What the 4 MB of flash costs

The board has 4 MB of flash, so a screen gets the same wide update slots as the CYD (2,031,616 bytes each, see
[FLASH_LAYOUT.md](FLASH_LAYOUT.md)). A firmware with the full feature set does not fit them on this board, so it is built
with:

- the compact look, which has smaller text and keys than the standard look;
- text drawn with 1 bit a pixel, which saves about 317 KB and leaves the letters with hard edges, without smoothing;
- no camera tiles, snapshots or camera alerts (about 155 KB);
- no large title: the player's title and the thermostat's setpoint keep the normal size;
- no digits of its own for the bedside clock (about 40 KB).

With these the firmware takes about 90 % of a slot. Everything else works as on the other boards.

## Install

Update Tessera Screen Manager and choose **CrowPanel · Basic 7.0 DIS08070H V3.0** (marked Experimental) in **New
screen**. Follow [Easy setup](EASY_SETUP.md) to create a profile with its own name, Wi-Fi references and unique API/OTA
keys. Flash it through the board's **USB-UART port**, the one that shows up as a serial port, either from the browser or
with a firmware file you download. The chip's own USB is not used. Tessera adds the screen to Home Assistant by itself
once it is on your Wi-Fi; then add its tiles.

The remote package is `packages/crowpanel7.yaml` and the checkout entry `checkout/crowpanel7.yaml`. Each combines
`packages/core.yaml` with the board file `packages/boards/crowpanel7.yaml`. The chip, its memory and the ESP-IDF settings
an RGB panel needs come from `packages/hardware/esp32s3-rgb.yaml`, the wide slots from `packages/hardware/flash-4mb.yaml`.

## Layout and capabilities

- 800 x 480 at 133 dpi, the compact look. A screen starts with four columns of four lying down and two columns of seven
  standing up. The editor offers up to four columns standing up, because a cell of the compact look would be too narrow
  for wide cards with five.
- The panel is 800 x 480 itself. Standing up, the display driver turns the picture.
- The backlight is a PWM pin (GPIO2, 1220 Hz): brightness is a percentage. There is no standby key, because the BOOT key
  (GPIO0) is the panel's pixel clock.
- The GT911 reports pixel coordinates, with no calibration. It is read every 20 ms on a 50 kHz bus. The touch has no
  interrupt and no reset pin in the file: both break it on this board.
- The board has no speaker, microphone or camera in use here.

## Notes on the hardware

- GPIO19 and GPIO20 are the GT911's I2C bus and also the pads of the chip's own USB (USB-Serial-JTAG). ESPHome warns about
  that when it builds. Some reports say the pads must be released on ESPHome 2026.3 and later
  ([esphome/esphome#15356](https://github.com/esphome/esphome/issues/15356)); on the panel checked here the touch worked
  without that, on ESPHome 2026.11.1.
- A PCA9557 expander (I2C 0x18) sits on the same bus. Reports say it holds the touch controller's reset and interrupt
  lines, and the firmware does not switch it.
- The GT911 answers at 0x5D on most units and at 0x14 on some. If the touch stays dead, set the address in the screen's
  Override YAML:

```yaml
touchscreen:
  - id: !extend ts_touch
    address: 0x14
```

## Hardware references

- [Elecrow's wiki for this board](https://elecrow.com/wiki/esp32-display-702727-intelligent-touch-screen-wi-fi26ble-800480-hmi-display.html).
- [ESPHome MIPI RGB](https://esphome.io/components/display/mipi_rgb/): the panel uses `model: RPI` at 800 x 480 with a
  15 MHz pixel clock and inverted colours.
- The pins:
  - Display: DE GPIO41, HSYNC GPIO39, VSYNC GPIO40, PCLK GPIO0; the colour lines on GPIO14, 21, 47, 48, 45 (red),
    GPIO9, 46, 3, 8, 16, 1 (green) and GPIO15, 7, 6, 5, 4 (blue).
  - Touch: GT911 on I2C SDA GPIO19, SCL GPIO20.
  - Backlight: GPIO2, PWM.
  - Log: UART0 through the USB-UART bridge.

## What to report while testing

1. The board's PCB revision, a successful boot and the screen's appearance in Tessera.
2. Correct colours and a stable picture across several page changes, a restart from the screen's settings, an update over
   the air and a cold start.
3. Physical taps near each corner. Touch that lands mirrored or swapped points at the touch transform (`TOUCH_SWAP_XY`,
   `TOUCH_MIRROR_X`, `TOUCH_MIRROR_Y`).
4. The picture standing up as well, built that way from New screen.
5. The brightness setting across its range, and night mode.
6. `sensor.<screen>_heap_free` with a full layout, any reset, Wi-Fi drop or I2C error, and how long the screen stayed
   running.
7. Whether the text is readable enough at 1 bit a pixel, and what is missing that you use.

Do not publish Wi-Fi passwords or API/OTA keys with logs.
