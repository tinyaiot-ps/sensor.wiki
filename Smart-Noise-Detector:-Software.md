This page provides information about the software of our smart noise detector.

## Contents
- [Tools & Libraries](#tools--libraries)
- [Settings](#settings)
- [The Measurement Cycle](#the-measurement-cycle)
- [Tiny Machine Learning](#tiny-machine-learning)

## Tools & Libraries
Beyond the basic core functionality, our software relies on several additional libraries to provide key features:

This project uses the WiFi (ESP32) and HTTPClient libraries for network communication to transmit the noise level and predictions over Wifi. The WiFi library offers functionality to handle the connection to a wireless network, while HTTPClient manages the HTTP requests sent to the TinyAIoT backend.

ESP32 I2S Driver Library
The project uses the ESP32 I2S driver library for audio capture. The library configures the I2S peripheral, handles DMA operations, and manages the low-level details of audio streaming. It offers more configurations than the other I2S libraries and allows connection to the MEMS microphone using the GPIO pins.

Edge Impulse Inference SDK
The project's machine learning part uses a custom Edge Impulse SDK library, the DuoNoise_inferencing library, which facilitates real-time machine learning inference on microcontrollers. The library was created on the Edge Impulse platform and integrates our trained noise recognition model. The library has methods to handle feature extraction and model prediction.

## Settings
The top of the file contains configurations that need to be changed based on the available Wi-Fi network and the individual device. 

| Name | Description |
|-|-|
| `ssid` | The name (SSID) of the Wi-Fi network that the device should connect to. This should be the exact name as it appears when searching for available networks. |
| `password` | The password for the specified Wi-Fi network. |
| `apiUrl` | The URL of the backend server where data will be sent via an HTTP POST request. | 
| `authBearer` | A secure API token used to authenticate the device when sending data to the backend. | 
| `projectId` | A unique identifier representing the project with which this device is associated. It helps categorize and manage data within the backend platform. | 
| `sensorId` | A unique identifier assigned to the specific device, allowing the backend to distinguish between data from multiple devices. |


## The Inference Cycle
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