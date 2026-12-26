# Hardware Implementation

## 1. Overview

The Smart Security Light System was physically implemented using discrete electronic components and a PIR motion sensor module.

The hardware integrates ambient-light sensing, motion detection, and transistor-based LED control to achieve automatic lighting with two brightness levels.

## 2. Hardware Components

The main components used in the implementation include:

| Component | Purpose |
|---|---|
| LDR | Detects ambient light intensity |
| 500 kΩ Potentiometer | Adjusts light sensitivity |
| HC-SR501 PIR Sensor | Detects movement |
| BC547B Transistors | NPN switching and control |
| BC557B Transistor | PNP high-side switching |
| LED | Provides illumination |
| Resistors | Biasing and current limiting |
| Power Supply | Provides operating voltage |

## 3. Physical Assembly

The circuit was assembled by integrating the individual functional stages:

- **Ambient-light sensing:** The LDR and potentiometer form a voltage divider connected to the base of the first BC547B transistor.
- **LED switching:** The BC557B transistor controls power delivery to the LED stage.
- **Motion detection:** The HC-SR501 PIR sensor provides a digital output to the third BC547B transistor.
- **Brightness control:** The transistor switching arrangement provides separate current paths for reduced and increased LED brightness.

## 4. Sensor Integration

### 4.1 LDR Integration

The LDR is incorporated into the ambient-light sensing circuit. Its resistance changes with surrounding light intensity, influencing the base voltage of the sensing transistor.

The potentiometer provides adjustment of the ambient-light activation threshold.

### 4.2 PIR Sensor Integration

The HC-SR501 module is connected to the motion-control stage.

Its digital output controls the switching state of the third BC547B transistor, determining whether the LED operates at reduced or increased brightness.

## 5. Power and Ground Connections

The hardware requires a DC supply for the transistor circuit, LED, and PIR sensor.

A common ground reference is maintained between the control circuit and the PIR sensor to ensure proper signal interfacing.

The supply voltage and connections should be verified against the final physical implementation.

## 6. Assembly and Testing Considerations

During hardware assembly and testing, the following considerations are important:

- Correct transistor pin identification and orientation.
- Proper polarity of the LED and power connections.
- Appropriate LED current-limiting resistance.
- Secure connections between the PIR output and transistor control stage.
- Stable power supply and common ground connections.
- Proper adjustment of the ambient-light sensitivity threshold.

## 7. Prototype Documentation

Photographs of the physical prototype, sensor arrangement, and completed circuit will be added here to document the hardware implementation.

