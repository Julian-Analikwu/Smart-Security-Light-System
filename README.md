# Smart Security Light System

## Overview
A microcontroller-free security lighting system that combines ambient light detection and motion sensing to provide automatic lighting control. The system adjusts LED brightness based on surrounding light conditions and detected movement.

## How It Works
The system uses two sensing stages:

- **Ambient Light Detection:** An LDR monitors surrounding light levels and determines when the lighting system should operate.
- **Motion Detection:** An HC-SR501 PIR sensor detects movement and triggers increased LED brightness for improved visibility.

A transistor-based switching and timing circuit controls the lighting response without requiring an Arduino or other microcontroller.

## Key Features
- Automatic operation based on ambient lighting.
- Motion-triggered increase in LED brightness.
- Reduced brightness during normal operation.
- Microcontroller-free hardware implementation.

## Hardware Components
- LDR (Light Dependent Resistor)
- HC-SR501 PIR Motion Sensor
- BC547 NPN Transistor
- BC557 PNP Transistor
- LEDs
- Resistors and capacitors
- Supporting circuit components

## Engineering Concepts
- Voltage dividers and sensor interfacing.
- Transistor biasing and switching.
- Analog signal processing.
- Timing circuits.
- Sensor integration and automatic control.

## Project Status
Hardware prototyping and testing.

## Project Gallery

### Circuit Schematic

![Completed Circuit](Media/SecurityLightSchematicLabelled.png)

### Physical Build

![Physical Circuit](Media/FullBreadboardCircuit.png)

![Light Bright](Media/SecurityLightON.png)

### Video Preview

![Video Preview](Media/SmartSecurityLight_Git2.png)

## Author
Julian Analikwu
