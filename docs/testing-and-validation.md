# Testing and Validation

## 1. Overview

Testing and validation are carried out to evaluate the operation of the Smart Security Light System under different ambient-light and motion conditions.

The tests focus on verifying the interaction between the LDR sensing stage, PIR motion detector, and transistor-based LED control circuit.

## 2. Test Objectives

- Verify automatic lighting control based on ambient light conditions.
- Confirm that the LEDs remain OFF under sufficiently bright conditions.
- Verify reduced LED brightness during darkness without detected motion.
- Confirm increased LED brightness when motion is detected.
- Evaluate the response of the system when motion detection ends.
- Verify the operation of the adjustable ambient-light sensitivity control.

## 3. Functional Test Cases

| Test | Input Condition | Expected Behaviour |
|---|---|---|
| 1 | Bright environment, no motion | LEDs remain OFF |
| 2 | Dark environment, no motion | LEDs operate at reduced brightness |
| 3 | Dark environment, motion detected | LED brightness increases |
| 4 | Dark environment, motion ends | LEDs return to reduced brightness |
| 5 | Ambient-light threshold adjusted | Lighting activation point changes |

## 4. Testing Procedure

### 4.1 Ambient Light Detection

The LDR is exposed to different ambient-light conditions to evaluate the response of the sensing stage.

The potentiometer is adjusted to establish the desired transition between daytime and nighttime operation.

### 4.2 Motion Detection

The PIR sensor is tested under dark ambient conditions.

Movement within its detection range is used to verify that the sensor output activates the transistor-based brightness control stage.

### 4.3 LED Brightness Control

The LED response is observed under two conditions:

- No motion detected: reduced brightness.
- Motion detected: increased brightness.

The transition between these states is evaluated to confirm the intended operation of the lighting circuit.

### 4.4 Return to Reduced Brightness

After motion detection ends, the system is observed to verify that LED brightness returns to its reduced level.

The PIR sensor's output hold time is considered when evaluating this behaviour.

## 5. Test Results

Actual observations and measurements will be recorded here as testing progresses.

| Test | Observed Result | Status |
|---|---|---|
| Ambient-light detection | Light comes On | Success |
| Daytime LED control | Light Stays Off | Success |
| Reduced brightness | Works when no movement | Success |
| Motion-triggered brightness | Light goes bright | Success |
| Return to reduced brightness | When no movement or out of PIR range | Success |
| Sensitivity adjustment | Potentiometer controls sensitivity | Success |

## 6. Limitations and Further Improvements

Potential areas for further evaluation and improvement include:

- Optimising the ambient-light activation threshold.
- Evaluating PIR detection reliability and response time.
- Evaluating power consumption during normal operation and motion detection.
- Improving circuit stability and reliability during extended operation.

## 7. Validation Status

The system works and there is room for further developments.
