**BERT**: **B**ackup **E**mergency **R**ecovery **T**ransmitter

# Introduction

BERT serves as our redundant system for tracking the spacecraft during a flight. BERT is equipped with a satellite transceiver that can transmit its position along with some limited sensor data. It is also capable of receiving commands which can be useful for triggering an emergency release from the parachute or activating an audible siren.

## GitHub Repo

# Electrical Specification

BERT is an isolated avionics package that operates separately from any avionics found inside the spacecraft. This allows BERT to be unaffected by any power issues that could happen in the main spacecraft. BERT also serves as an emergency beacon with audible, visual, and of course, SatComm tracking. A feature request for BERT is also an emergency termination system that would separate the spacecraft from the parachute. This is useful for situations where the spacecraft is located in a tree and usually, it is hung up by the parachute.

## Power Management

This module includes a few unique features for managing power. First, a Li-Ion charger is built in to allow for the battery to be re-charged through the USB-C connector. This allows for BERT to operate with external power before it is launched and helps to make sure the battery is fully charged. Second, the satellite transceiver requires a large amount of current but only for short bursts when it is transmitting. To help with this, the unit is equipped with two supercapacitors that charge up before a transmission. This helps to ensure that a well-regulated 5V is delivered even during transmissions while operating off batteries.

## Electrical Overview

| Feature | Specification |
| --- | --- |
| Power | Independent power system isolated from the main avionics EPS |
| Data Link | Iridium data link, 340 bytes TX and 270 bytes RX |
| Data Storage | Currently, no data storage (feature requested) |
| GPS | Full GPS operation to 200,000 feet |

## On-Board Computer

BERT uses a dedicated microcontroller that uses the Sparkfun Artemis Module. This system is coupled with a RockBloc Iridium 9603N satellite transceiver and a u-blox ZOE-M8Q GNSS GPS unit. Both the satellite transceiver and GPS unit share the same antenna port and the switching is handled by the microcontroller. An onboard temperature, pressure, and humidity sensor is also on board. Finally, the system does have various GPIO pins and a QWIIC connector for additional expansion of the system. A GPS/Satellite antenna sold by Sparkfun is used through the SMA connector.

## Satellite Data Packets

The RockBlock service limits data to packets of 340 bytes for transmission and 270 bytes for receiving. However, the cost of sending these is divided into credits, and each credit is 50 bytes. So we often want to keep our data packet size small to optimize for costs. If our packet payload is 50 bytes or less, then we pay only one credit.

