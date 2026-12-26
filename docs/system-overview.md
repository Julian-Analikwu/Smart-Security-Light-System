# System Overview

## 1. Project Purpose
The Smart Security Light System is designed to provide automatic lighting control based on ambient light conditions and detected movement. It aims to improve visibility in dark environments while reducing unnecessary lighting during periods of inactivity.

## 2. System Architecture
The system consists of three main functional stages:

- **Light Detection:** An LDR senses ambient light levels and determines whether the environment is sufficiently dark for the lighting system to operate.
- **Motion Detection:** An HC-SR501 PIR sensor detects movement within its sensing range and provides a control signal to the lighting circuit.
- **Lighting Control:** A transistor-based circuit controls the LED brightness in response to the sensor signals.

## 3. Operating Principle
The system uses ambient light detection to establish its operating condition. During darkness, the LEDs operate at a reduced brightness level.

When movement is detected, the PIR sensor triggers the control circuit, increasing the LED brightness to provide better illumination.

When movement is no longer detected and the PIR output returns LOW, the system returns to its reduced-brightness state.

During sufficiently bright ambient conditions, the lighting system remains inactive.

## 4. Operating States

| Condition | System Response |
|---|---|
| Bright environment | LEDs OFF |
| Dark environment, no motion | LEDs at reduced brightness |
| Dark environment, motion detected | LEDs at increased brightness |

## 5. Design Considerations

- **Microcontroller-free operation:** The system uses discrete electronic components and sensor modules rather than a programmable microcontroller.
- **Automatic response:** Lighting behaviour is determined by ambient light and motion conditions without manual intervention.
- **Power efficiency:** Reduced brightness during inactivity helps limit unnecessary power consumption.
- **Modular design:** Light detection, motion detection, and lighting control are implemented as distinct functional stages.

## 6. Project Status
The project is currently a hardware prototype and built on a breadboard. Further refinements may be made in the future.
