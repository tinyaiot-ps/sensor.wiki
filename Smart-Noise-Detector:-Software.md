This page provides information about the software of our smart noise detector.

## Contents
- [Tools & Libraries](#tools--libraries)
- [Settings](#settings)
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
| [`microphone.h`](https://github.com/tinyaiot-ps/sensor/blob/main/General_EI_dB_Wlan/microphone.h) [`microphone.cpp`](https://github.com/tinyaiot-ps/sensor/blob/main/General_EI_dB_Wlan/microphone.cpp) | File for managing microphone-related functions, such as processing audio data, making predictions, and handling I2S communication. |
| [`wifi_manager.h`](https://github.com/tinyaiot-ps/sensor/blob/main/General_EI_dB_Wlan/wifi_manager.h) [`wifi_manager.cpp`](https://github.com/tinyaiot-ps/sensor/blob/main/General_EI_dB_Wlan/wifi_manager.cpp) | File for managing Wi-Fi-related operations, like connecting to a network and sending data to a server over Wi-Fi. |

## Configurations
The device-specific configurations must be made in the file `config.h`.

| Name | Description |
|-|-|
| `WIFI_SSID` | The name (SSID) of the Wi-Fi network that the device should connect to. This should be the exact name as it appears when searching for available networks. |
| `WIFI_PASSWORD` | The password for the specified Wi-Fi network. |
| `API_URL` | The URL of the backend server where data will be sent via an HTTP POST request. | 
| `AUTH_BEARER` | A secure API token used to authenticate the device when sending data to the backend. | 
| `PROJECT_ID` | A unique identifier representing the project with which this device is associated. It helps categorize and manage data within the backend platform. | 
| `SENSOR_ID` | A unique identifier assigned to the specific device, allowing the backend to distinguish between data from multiple devices. |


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