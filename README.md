# ESP32 ABB/Busch-Welcome Bus Interface

This device lets you integrate your ABB-Welcome or Busch-Welcome 2-wire doorbell intercom system into your smart home setup.  
The fully assembled board can be ordered directly from [PCBWay](https://www.pcbway.com/).

This project is based on the original work by [Mat931](https://github.com/Mat931/esp32-doorbell-bus-interface).

Compared to the original design, this version has been updated to use the ESP32-C6-MINI and includes a reworked step-down power supply from the bus, designed to eliminate audible interference on the intercom speaker, as reported in [issue #21](https://github.com/Mat931/esp32-doorbell-bus-interface/issues/21) and [issue#40](https://github.com/Mat931/esp32-doorbell-bus-interface/issues/40).

### Applications

- Get notified when someone rings your doorbell
- Open your front door using your smartphone
- Build external door opener buttons that also stop the doorbell ringtone
- Send and receive any control message on the ABB-Welcome 2-wire bus

### Limitations

- Only works with 2-wire systems, not ABB-Welcome IP
- Audio and video is not supported by this hardware

## Hardware

![PCB top](exports/pcb/renders/top.jpeg)
![PCB bottom](exports/pcb/renders/bottom.jpeg)

### Installation

Before connecting the device to the ABB-Welcome bus it is recommended to check the bus voltage. It should be between 20V and 30V DC. Above 36V the device can take damage. Connect the positive wire to `BUS+` and the negative wire to `BUS−`. The polarity is marked on the back of the PCB. If the TX LED lights up continuously after connecting you should disconnect the wires and check your ESPHome configuration. The device has protection against reverse polarity and a resettable fuse.

Note: You are responsible for connecting the device to your system and for the firmware you upload.  
The author of this project takes no responsibility for any damages.

### Pinout

| Name   | Pin     | Description       |
|--------|---------|-------------------|
| BUS_TX | GPIO00  | BUS Transmitter   |
| BUS_RX | GPIO01  | BUS Receiver      |
| STAT   | GPIO03  | Status LED        |

### Indicators

| Name   | Color  | Description |
|--------|--------|-------------|
| PWR    | Green  | Power       |
| TX     | Yellow | BUS TX      |
| RX     | Yellow | BUS RX      |
| STAT   | Blue   | Status      |

## Firmware

The firmware can be generated using [ESPHome](https://esphome.io/). An example configuration is provided in [firmware/esphome/config.yaml](firmware/esphome/config.yaml).

## License

This project is licensed under the [CERN Open Hardware Licence Version 2 - Weakly Reciprocal (CERN-OHL-W)](LICENSE).
