This page provides information about the software of our smart trash bins.

## Contents
- [Tools & Libraries](#tools--libraries)
- [File Structure](#file-structure)
- [Settings](#settings)
- [The Measurement Cycle](#the-measurement-cycle)
- [Component APIs](#component-apis)

## Tools & Libraries
The entire software was written in C++ using the [Arduino IDE](https://docs.arduino.cc/software/ide/) (version 2.3.2). This IDE makes developing software for a variety of microcontrollers easier by providing so-called "cores" that contain all tools and basic libraries that are required for a microcontroller family. In our case, the [esp32 core](https://github.com/espressif/arduino-esp32) (version 3.0.2) by Espressif was used to compile and upload the software. It comes with a predefined profile for the Seeed Studio XIAO ESP32S3 microcontroller board and also provides some board-specific functionality from the [ESP IDF](https://docs.espressif.com/projects/esp-idf/en/v5.2.2/esp32s3/api-reference/index.html). 

In addition to the basic functionality of the core, there are two libraries that our software also depends on. The [MCCI LoRaWAN LMIC library](https://github.com/mcci-catena/arduino-lmic) (version 4.1.1) is used to control the Adafruit RFM95W radio transceiver. It takes care of many details concerning the LoRaWAN protocol, including the timing of messages. To make sure that messages are properly received and sent, the library's programming model uses inversion of control. This means that it heavily relies on callbacks and event handlers. Further details are available in its [documentation](https://github.com/mcci-catena/arduino-lmic/blob/master/doc/LMIC-v4.1.0.pdf).

The [STM32duino VL53L8CX library](https://github.com/stm32duino/VL53L8CX) (version 1.0.4) provides access to the capabilities of the senseBox VL53L8CX time-of-flight sensor. A [usage guide](https://www.st.com/resource/en/user_manual/um3109-a-guide-for-using-the-vl53l8cx-lowpower-highperformance-timeofflight-multizone-ranging-sensor-stmicroelectronics.pdf) is also available for this library which does a good job at explaining its intended operation. At the time of writing, version 2.0.0 of this library was recently made available in the Arduino IDE. Do **_not_** attempt to compile the software with this version! It renames many existing functions that are referenced by their old names in the code. We tried to refactor our code to make use of the new version, but this introduced runtime issues while retrieving the measurements from the API.

## File Structure
The software's source code is split up into multiple files based on their purpose.

| Files | Description |
|-|-|
| [`settings_template.h`](https://github.com/tinyaiot-ps/sensor/blob/main/trash_bin/settings_template.h) | A template used to define important values or to alter the software's behavior. |
| [`lmic_project_config.h`](https://github.com/tinyaiot-ps/sensor/blob/main/trash_bin/lmic_project_config.h) | This file has to be copied to the MCCI LoRaWAN LMIC library's `project_config` directory. |
| [`trash_bin.ino`](https://github.com/tinyaiot-ps/sensor/blob/main/trash_bin/trash_bin.ino) | This is the sketch's main file that defines a set of jobs. |
| [`scheduler.h`](https://github.com/tinyaiot-ps/sensor/blob/main/trash_bin/scheduler.h) [`scheduler.cpp`](https://github.com/tinyaiot-ps/sensor/blob/main/trash_bin/scheduler.cpp) | The scheduler manages and executes jobs using the MCCI LoRaWAN LMIC library. |
| [`tof_sensor.h`](https://github.com/tinyaiot-ps/sensor/blob/main/trash_bin/tof_sensor.h) [`tof_sensor.cpp`](https://github.com/tinyaiot-ps/sensor/blob/main/trash_bin/tof_sensor.cpp) | A wrapper for the functionality provided by the STM32duino VL53L8CX library. |
| [`battery.h`](https://github.com/tinyaiot-ps/sensor/blob/main/trash_bin/battery.h) [`battery.cpp`](https://github.com/tinyaiot-ps/sensor/blob/main/trash_bin/battery.cpp) | A simple API to measure the LiPo battery's voltage using the voltage divider. |
| [`lora_transceiver.h`](https://github.com/tinyaiot-ps/sensor/blob/main/trash_bin/lora_transceiver.h) [`lora_transceiver.cpp`](https://github.com/tinyaiot-ps/sensor/blob/main/trash_bin/lora_transceiver.cpp) | A wrapper for the functionality provided by the MCCI LoRaWAN LMIC library. |
| [`status.h`](https://github.com/tinyaiot-ps/sensor/blob/main/trash_bin/status.h) | An enumeration that represents the status of all components. |
| [`debug.h`](https://github.com/tinyaiot-ps/sensor/blob/main/trash_bin/debug.h) | A macro that removes marked code if debug mode is disabled. |

## Settings
The source code refers to a dedicated header file called `settings.h` in order to alter its behavior. Due to the sensitive nature of some settings, only the template file `settings_template.h` was uploaded to the repository. It must be edited and renamed for the software to work properly.

| Name | Description |
|-|-|
| `SETTINGS_DEVICE_EUI` | A comma-separated list of eight unsigned bytes. This is the device EUI of the transceiver board which is either provided by the manufacturer or generated by The Things Network. |
| `SETTINGS_APP_KEY` | A comma-separated list of sixteen unsigned bytes. This is the encryption key which can be generated by and copied from The Things Network. |
| `SETTINGS_SLEEP_TIME` | An unsigned integer. It specifies how many seconds are spent in deep sleep mode after each measurement cycle to save energy. | 
| `SETTINGS_DEBUG_MODE` | A signed integer. If this value is zero, no debugging output will be printed to the console. Any other value will print debugging messages to the serial monitor. |

The MCCI LoRaWAN LMIC library requires a separate configuration file called `lmic_project_config.h`. The configuration provided in this repository has to be copied into the `project_config` directory within library's own installation directory.

## The Measurement Cycle
The main purpose of our software is to regularly measure a trash bin's fill level and send it to the backend using LoRaWAN. Because this communication protocol defines precise timings, the MCCI LoRaWAN LMIC library requires the programmer to write application code as a set of jobs that are executed on the programmer's behalf by a scheduler. Three jobs are defined in the main file of our software that perform initialization, measurements and data transmission. When these jobs are completed, the microcontroller enters its deep sleep mode.

Each job either passes control to the next job, reschedules itself or aborts the measurement cycle. Which of these actions is taken depends on the status flag of each component that is used by a job. The following diagram gives a broad overview of the measurement cycle. It closely matches the logic described in the `trash_bin.ino` sketch.

```mermaid
flowchart TB
start([start])
initialize[initialize]
measure[measure]
measure_loop{status?}
transmit[transmit]
transmit_loop{status?}
sleep[sleep]
start --> initialize
initialize --> measure
measure --> measure_loop
measure_loop -- MEASURING --> measure
measure_loop -- SUCCEEDED --> transmit
measure_loop -- FAILED --> sleep
transmit --> transmit_loop
transmit_loop -- TRANSMITTING --> transmit
transmit_loop -- "SUCCEEDED\nor FAILED" --> sleep
sleep -- "SETTINGS_SLEEP_TIME\npassed" --> initialize
```

### The Scheduler
The jobs in the measurement cycle are managed by a scheduler that is implemented by the MCCI LoRaWAN LMIC library. A simple wrapper API has been designed to hide some of its details in the main sketch. Its variables and functions are defined inside a C++ namespace called `Scheduler`.

| Name | Description |
|-|-|
| `gStatus` | A read-only variable representing the scheduler's status. Its value is either `SCHEDULING` or `SUCCEEDED`. |
| `begin()` | Prepares the scheduler for operation and starts it. |
| `schedule()` | Runs any jobs that are scheduled for the current time and checks whether there are jobs remaining in the queue. |
| `enqueue(cbjob_t)` | Schedules the next job. Job function signatures are described in the [MCCI LoRaWAN LMIC library documentation](https://github.com/mcci-catena/arduino-lmic/blob/master/doc/LMIC-v4.1.0.pdf). |
| `end()` | Stops the scheduler, prepares it for deep sleep and finally causes the microcontroller to enter deep sleep. |

Internally, this API has two main tasks. First, it maintains a ring buffer of data structures that are used to schedule sequentially executed jobs. Second, it adjusts the duty cycle timings used by the MCCI LoRaWAN LMIC library because they would otherwise be incorrect when the microcontroller wakes up from deep sleep.

The scheduler's state transitions can be described by the following diagram.

```mermaid
flowchart LR
start([start])
scheduling[SCHEDULING]
scheduling_loop{"any\njobs\nleft?"}
succeeded[SUCCEEDED]
sleep([sleep])
start -- begin() --> scheduling
scheduling -- schedule() --> scheduling_loop
scheduling_loop -- yes --> scheduling
scheduling_loop -- no --> succeeded
succeeded -- end() --> sleep
```

## Component APIs