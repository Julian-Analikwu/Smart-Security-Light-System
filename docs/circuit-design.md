# Circuit Design

## 1. Design Approach

The Smart Security Light uses discrete BJT transistor stages to implement ambient-light-dependent switching and motion-triggered brightness control.

The circuit is divided into three functional stages: ambient light control, LED power switching, and motion-controlled brightness adjustment.

## 2. Circuit Schematic

The circuit schematic is maintained in the project repository.

![Circuit schematic](../images/SecurityLightSchematicLabelled.png)

## 3. Ambient Light Detection Stage

The ambient light detection stage consists of an LDR and a 500 kΩ potentiometer configured as a voltage divider. The divider output is connected to the base of Q1 (BC547B).

- **LDR:** Provides ambient light sensing through its varying resistance.
- **500 kΩ potentiometer:** Adjusts the sensitivity threshold of the lighting system.
- **Q1 (BC547B):** Acts as the switching transistor for ambient-light-dependent control.
- **R5 (10 kΩ):** Provides collector pull-up and helps establish the control signal for the next stage.

The circuit operates as follows:

**Bright conditions:** The LDR resistance decreases, reducing the voltage at Q1's base. Q1 switches OFF, allowing R5 to pull its collector voltage HIGH. This keeps Q2 OFF and disables the LED.

**Dark conditions:** The LDR resistance increases, raising Q1's base voltage. Q1 switches ON, pulling its collector voltage LOW. Through R4, this activates Q2 and enables the LED lighting stage.

The potentiometer allows the ambient-light activation threshold to be adjusted.

## 4. LED Power Switching Stage

The second stage uses a BC557B PNP transistor (Q2) as a high-side switch.

- Q2: BC557B
- R4: 10 kΩ (base drive resistor)
- LED current-limiting resistor: 100 Ω

Q2 supplies current to the LED branch when activated by the preceding transistor stage.

The 100 Ω resistor limits the LED current and protects the LED from excessive current.

## 5. Motion Detection and Brightness Control

The motion detection stage uses a BC547B transistor (Q3), controlled by the digital output of the HC-SR501 PIR sensor.

- Q3: BC547B
- R3: 10 kΩ (base drive resistor)
- R6: 10 kΩ (reduced-brightness path)

The circuit implements two brightness conditions:

**Reduced brightness:**

When the PIR output is LOW, Q3 remains OFF. Current flows through R6, providing a higher-resistance return path and allowing the LED to illuminate at reduced brightness.

**Increased brightness:**

When the PIR output goes HIGH, Q3 conducts and provides a lower-resistance path to ground. This increases the LED current and produces greater brightness.

This arrangement allows the system to maintain low-level illumination during inactivity and increase brightness when movement is detected.

## 6. Main Component Values

| Reference | Component | Value / Type |
|---|---|---|
| Q1 | NPN transistor | BC547B |
| Q2 | PNP transistor | BC557B |
| Q3 | NPN transistor | BC547B |
| R1 | Potentiometer | 500 kΩ |
| - | LDR | Light-Dependent |
| R3 | Resistor | 10 kΩ |
| R4 | Resistor | 10 kΩ |
| R5 | Resistor | 10 kΩ |
| R6 | Resistor | 10 kΩ |
| R | LED resistor | 100 Ω |
| D1 | LED | QTLP690C |

## 7. Power Supply

The simulation uses:

- 5 V DC for the main transistor and LED circuit.
- 3.3 V DC to represent the PIR sensor's digital output.

The physical implementation uses a common ground reference between the sensor and transistor circuit.

## 8. Design Considerations

- Discrete transistor circuitry eliminates the need for a programmable microcontroller.
- The PNP transistor provides high-side LED switching.
- A separate transistor stage controls the brightness response to motion.
- The 10 kΩ reduced-brightness path allows the LED to remain illuminated at a lower intensity.
- The PIR sensor's output duration determines how long increased brightness is maintained.

