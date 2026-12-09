# How to flash

The ESP32 on this board must be programmed with a firmware like [ESPHome](https://esphome.io/).

## ESPHome Example Configuration

The example config can be found in the [config.yml](../firmware/esphome/config.yaml) file in the `firmware/esphome` folder.

## Flashing

For flashing you need a USB-to-serial adapter that supports 3.3V and has the required pins.

| USB-to-serial adapter | Programming header of the board |
| --------------------- | ------------------------------- |
| VCC                   | 3V3                             |
| GND                   | GND                             |
| TX                    | RX                              |
| RX                    | TX                              |

The board does not enter flashing mode automatically. To put the ESP32 into bootloader (download) mode, press and hold the `BOOT` button while powering on the board, then release it.

If your USB-to-serial adapter can't supply enough power to flash the ESP32 you can disconnect `3V3` and connect an external power supply (12-30V DC) to the `BUS+` and `BUS-` pins.

## Installation

Before connecting the device to the ABB-Welcome bus it is recommended to check the bus voltage. It should be between 20V and 30V DC. Above 36V the device can take damage.

Connect the positive wire to `BUS+` and the negative wire to `BUS-`.  
If the TX LED lights up continuously after connecting you should disconnect the wires and check your yaml configuration. The device has protection against reverse polarity and a resettable fuse.

Note: You are responsible for connecting the device to your system and for the firmware you upload. The author of this project takes no responsibility for any damages.
