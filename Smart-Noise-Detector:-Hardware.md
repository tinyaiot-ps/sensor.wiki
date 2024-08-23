This page provides information about the hardware of our smart noise detection project.

## Contents
- [Components](#components)
- [Wiring](#wiring)

## Components
The Seeed Studio XIAO ESP32S3 Sense is a very small yet powerful microcontroller board. A USB-C cable can be used to flash new programs onto this board, for example with the [Arduino IDE](https://docs.arduino.cc/software/ide/), Thonny, or VSCode using extensions. The Sense version of the XIAO comes with a microphone and camera attachment that has a micro SD card slot. This micro SD can prove very useful when collecting samples for machine learning model training using the real setup that should be later running the inference.

The ICS-43434 I2S Digital Microphone is advertised as having low background noise and good frequency characteristics. It outputs I2S audio as a stream of 24-bit serial words and uses only ca. ~500 uA power in normal mode and 230 uA in low power mode.
Our exemplar was from the DNMS Luftdaten environmental monitoring project and sealed with resin in a thin tube. For outdoor use a foam cap to shield the microphone from wind and etc. is recommendable.

## Wiring
[TODO]
The electrical diagram on the left uses labeled lines to represent connections between components. The image on the right shows how the wiring shown in the diagram looks in the real world, including the colors used to identify each wire's role.

<img src="https://github.com/tinyaiot-ps/sensor/blob/main/wiki/noise_detection_schematic.svg" width="49%"/> <img src="https://github.com/tinyaiot-ps/sensor/blob/main/wiki/noise_detection.png" width="46%"/>

This table describes how the digital microphone was wired to the Seeed Studio XIAO ESP32S3 microcontroller. (The colors were chosen according to the cables available.)

### ICS-43434 Digital Microphone
| Component Pin | Microcontroller Pin | Wire Color |
|-|-|-|
| GND | GND | black |
| 3V3 | 3V3 | orange |
| SCL | SCK | blue |
| SD | SDA | green |
| WS | TX | white |
| L/R | GND* | black | 

 Note: * L/R of the ICS-43434 should be always connected to either ground or power to indicate channel since the I2S audio is always stereo.
