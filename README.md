# Arbind Chaudhary

**Embedded systems · IoT · Web development**

I build sensor-based devices and interactive web interfaces. Two of my projects start with the same question — how far away is an object?

| CubeSat telemetry prototype | Arduino model car |
| --- | --- |
| ![CubeSat transmitter board with an ESP32, sensors and a radio antenna](./cubesat-cover.jpg) | ![Top view of the Arduino car chassis, controller and motor wiring](./arduino-car-top.jpg) |
| **Send the reading.** An ESP32 combines distance, motion and GPS data into a packet. An SX1278 radio sends it to a receiver over LoRa. | **Act on the reading.** I use an ultrasonic sensor to measure the distance ahead. The Arduino compares it with a threshold to decide when to stop the motors. |

## Inside my web portfolio

I built an interactive circuit board using **Three.js**. You can separate the board into layers, explore the components and follow a signal from the sensors to the radio.

I used **Next.js**, **React** and **TypeScript** to build two demos that let you step through a telemetry transmission and test how the car responds as an obstacle gets closer.
