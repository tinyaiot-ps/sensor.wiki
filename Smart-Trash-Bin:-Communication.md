This page provides information regarding the communication protocols and services used for sensor data transfer and handling in our smart trash bins.

## Contents
- [Communication Protocols](#communication-protocols)
- [The Things Network Configuration](#the-things-network-configuration)

## Communication Protocols
The trash can is fitted with a Time of Flight (ToF) sensor which is the distance sensor, thus, making it a smart trash can. The Time of Flight sensor records the fill level of the trash can and sends these measurements using the LoRa Gateway which are part of the LoRaWAN network. LoRaWAN is the name of the protocol that defines the system architecture, as well as the communication parameters, while LoRa allows the long-range communication link. The LoRaWAN protocol implements details like operations, data security, quality of service etc. Moreover, it functions as a standard for communication with gateways enabling interoperability. A LoRaWAN network consists of a star topology which includes three different types of devices: end devices, gateways and network server. The end devices are the various applications that send the collected data to the gateways using LoRa technology and consequently, the gateways forward the packets received from the devices to a network server.

Our smart trash can that has the Time of Flight sensor deployed in it acts as the End Node or the End Device in the LoRaWAN network. Then, comes the LoRa gateway which is mounted for example, on a rooftop. The LoRa gateway receives messages sent from sensor device installed in smart trash cans and in turn forwards these LoRa messages containing sensor measurements to the Network Server in LoRaWAN network which is 
[The Things Network](https://www.thethingsnetwork.org/) (TTN) in our case as can be seen in the following image. 

<img src="https://github.com/tinyaiot-ps/sensor/blob/main/wiki/Workflow.jpg" width="100%"/>

The Things Network Server is a critical component for any LoRaWAN solution. The Things Network aggregates and processes the sensor data received from the LoRa gateways. It ensures that the data meets LoRaWAN specifications and further routes it to the Application Server on the other end of the network. LoRa is one of the most promising technologies for loT applications together with it’s LoRaWAN communication protocol. LoRa together with LoRaWAN offer a number of favourable features that are well suited for "TinyAIoT" Project scenario. It offers long range communication capabilities along with low power consumption. It can scale to support thousands of devices and it is also cost effective. 

Measurement information sent from the ToF sensor consists of the Fill Level of the trash can, the battery level of the attached battery and the signal level.

The sensor measurements received by The Things Network are sent to the backend database using [MQTT](https://mqtt.org/) (Message Queuing Telemetry Transport). MQTT is used because it is light weight in nature, it is reliable, secure and has efficient use of bandwidth which makes it ideal for IoT devices with limited resources like in “TinyAIoT” case. MQTT is a Machine-to-Machine (M2M protocol) and is currently being globally used for IoT applications. It is designed to be extremely light in message transport and it is useful for connections where small messages in low transmission rates are the pattern. MQTT uses a publish subscribe model whereby devices subscribe to a topic and only receive relevant messages from the broker. Hence, our backend database subscribes to relevant MQTT Topic in order to receive sensor recorded measurements from TTN where these messages are stored. The back end database is MQTT Topic Subscriber and Smart Trash Can is MQTT Publisher. 

## The Things Network Configuration
Each sensor device is registered at The Things Network and then the messages sent by sensor devices are received and processed at TTN. Device registering can be carried out under “End Devices” menu as can be seen in the following image:

<img src="https://github.com/tinyaiot-ps/sensor/blob/main/wiki/TTN Device Registering.jpg" width="100%"/>



In The Things Network configuration, custom JSON (Java Script Object Notation) payload formatter is defined in order to decode the messages received at TTN sent by sensor device.

In order to connect to MQTT an API key needs to be generated at The Things Network which functions as connection password. This is shown under Integrations -> MQTT menu on TTN as can be seen in the following image: 


<img src="https://github.com/tinyaiot-ps/sensor/blob/main/wiki/API Key at TTN.jpg" width="100%"/>


Once the sensor devices are registered successfully at TTN, then any live data sent by these sensor devices can also be seen on TTN under “Live Data” menu as can be seen in the following image:

<img src="https://github.com/tinyaiot-ps/sensor/blob/main/wiki/TTN Live Data.jpg" width="100%"/>



