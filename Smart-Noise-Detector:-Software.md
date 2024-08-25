This page provides information about the software of our smart noise detector.

## Contents
- [Tools & Libraries](#tools--libraries)
- [Settings](#settings)
- [Uploading the Code](#uploading-the-code)
- [Inference Cycle](#inference-cycle)
- [Tiny Machine Learning](#tiny-machine-learning)

## Tools & Libraries
Beyond the basic core functionality, our software relies on several additional libraries to provide key features:

This project uses the WiFi (ESP32) and HTTPClient libraries for network communication to transmit the noise level and predictions over Wifi. The WiFi library offers functionality to handle the connection to a wireless network, while HTTPClient manages the HTTP requests sent to the TinyAIoT backend.

ESP32 I2S Driver Library
The project uses the ESP32 I2S driver library for audio capture. The library configures the I2S peripheral, handles DMA operations, and manages the low-level details of audio streaming. It offers more configurations than the other I2S libraries and allows connection to the MEMS microphone using the GPIO pins.

Edge Impulse Inference SDK
The project's machine learning part uses a custom Edge Impulse SDK library, the DuoNoise_inferencing library, which facilitates real-time machine learning inference on microcontrollers. The library was created on the Edge Impulse platform and integrates our trained noise recognition model. The library has methods to handle feature extraction and model prediction.

## File Structure
The software's source code is split up into multiple files based on their purpose.

| Files | Description |
|-|-|
| [`config.h`](https://github.com/tinyaiot-ps/sensor/blob/main/General_EI_dB_Wlan/config.h) | The file where the network and other settings should be made. |
| [`debug.h`](https://github.com/tinyaiot-ps/sensor/blob/main/General_EI_dB_Wlan/debug.h) | Contains a macro that conditionally includes or excludes debug code, depending on whether debug mode is enabled or disabled. |
| [`General_EI_dB_Wlan.ino`](https://github.com/tinyaiot-ps/sensor/blob/main/General_EI_dB_Wlan/General_EI_dB_Wlan.ino) | The main Arduino sketch file that coordinates the different components of the program. |
| [`microphone.h`](https://github.com/tinyaiot-ps/sensor/blob/main/General_EI_dB_Wlan/microphone.h) [`microphone.cpp`](https://github.com/tinyaiot-ps/sensor/blob/main/General_EI_dB_Wlan/microphone.cpp) | Files for managing microphone-related functions, such as processing audio data, making predictions, and handling I2S communication. |
| [`wifi_manager.h`](https://github.com/tinyaiot-ps/sensor/blob/main/General_EI_dB_Wlan/wifi_manager.h) [`wifi_manager.cpp`](https://github.com/tinyaiot-ps/sensor/blob/main/General_EI_dB_Wlan/wifi_manager.cpp) | Files for managing Wi-Fi-related operations, like connecting to a network and sending data to a server over Wi-Fi. |

## Configurations
The device-specific configurations must be made in the file `config.h`.

| Name | Description |
|-|-|
| `CONFIG_DEBUG_MODE` |Integer value that controls debug output. When set to 0, no debug messages are printed. Any non-zero value enables debug messages to be displayed in the serial monitor. |
| `WIFI_SSID` | The name (SSID) of the Wi-Fi network as a Sring that the device should connect to. This should be the exact name as it appears when searching for available networks. |
| `WIFI_PASSWORD` | The password for the specified Wi-Fi network as a Sring. |
| `API_URL` | A String containing the URL of the backend server where data will be sent via an HTTP POST request. | 
| `AUTH_BEARER` | A String containing the secure API token used to authenticate the device when sending data to the backend. | 
| `PROJECT_ID` | A unique identifier as a String representing the project with which this device is associated. It helps categorize and manage data within the backend platform. | 
| `SENSOR_ID` | A unique identifier as a String assigned to the specific device, allowing the backend to distinguish between data from multiple devices. |

## Uploading the Code
This chapter explains how to compile and upload the onto the XIAO ESP32S3 microcontroller. 
First, you need to have [Arduino IDE](https://docs.arduino.cc/software/ide/), and the [ESP32 Board Manager](https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json) set in the Preferences. 
In the "Board Manager" tab search for "esp32" by Espressif Systems and change the installed version to 2.0.17. This needs to be done because the newer versions don't have the `<driver/i2s.h>` necessary for the external I2S microphone.

Download the folder `General_EI_dB_Wlan` and the [`ei-duonoise-arduino-1.0.2.zip`](https://github.com/tinyaiot-ps/sensor/blob/main/ei-duonoise-arduino-1.0.2.zip). Place the `General_EI_dB_Wlan`, where you keep your other Arduino sketches.
To import the custom Machine Learning Library, go to "Sketch", then under "Include Library" select "Add .ZIP Library" and choose the downloaded `ei-duonoise-arduino-1.0.2.zip`.

After you connect the microcontroller to the computer make sure to enable PSRAM in the "Tools".
Then you can upload the code to the microcontroller via the right-pointing arrow at the top. 
If you run into a "Ping timeout" message that crashes the IDE, you can try switching to the older IDE version, which seems to work around the problem for some.

## Inference Cycle
The software continuously classifies ambient noise using a pre-trained machine learning model and sends the results to a backend server over Wi-Fi. The system operates in a loop that handles data acquisition, inference, and network communication.

The process is divided into phases, which are executed sequentially. The main phases in the code are initialization, data collection, inference, and result transmission. The process repeats once all phases are complete, and no power-saving modes or deep sleep are implemented.

```mermaid
flowchart LR
start([Start]) --> init_wifi[Initialize and Connect to Wi-Fi]
init_wifi --> init_inference[Setup Inference and I2S Interface]
init_inference --> collect_data[Capture Audio Data]
collect_data --> check_data{Is Data Ready?}
check_data -- "Not Ready" --> collect_data
check_data -- "Ready" --> run_inference[Run Audio Inference]
run_inference --> calculate_dbfs[Calculate dBFS Sound Level]
calculate_dbfs --> transmit_results[Transmit Results Over Wi-Fi]
transmit_results --> loop[Repeat Process]
loop --> collect_data
```

## Tiny Machine Learning

[TODO]