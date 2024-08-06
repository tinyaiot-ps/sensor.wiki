This page provides information regarding the communication protocols and services used for sensor data transfer and handling in our smart trash bins.

## Contents
- [Communication Protocols](#communication-protocols)
- [The Things Network Configuration](#the-things-network-configuration)

## Communication Protocols
The trash can is fitted with a Time of Flight (ToF) sensor which is the distance sensor, thus, making it a smart trash can. The Time of Flight sensor records the fill level of the trash can and sends these measurements using the LoRa Gateway which are part of the LoRaWAN network. LoRaWAN is the name of the protocol that defines the system architecture, as well as the communication parameters, while LoRa allows the long-range communication link. The LoRaWAN protocol implements details like operations, data security, quality of service etc. Moreover, it functions as a standard for communication with gateways enabling interoperability. A LoRaWAN network consists of a star topology which includes three different types of devices: end devices, gateways and network server. The end devices are the various applications that send the collected data to the gateways using LoRa technology and consequently, the gateways forward the packets received from the devices to a network server.