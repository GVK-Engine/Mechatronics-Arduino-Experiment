# Arduino Sensor and Actuator Interface

An Arduino UNO wired to sensors and an output stage, with live data going to the serial monitor. The point of the build was to see the whole signal path working end to end: read a sensor, decide, drive an actuator, and log what happened.

<img width="1623" height="855" alt="Recorded results" src="https://github.com/user-attachments/assets/15fb5955-9b79-47c6-8760-262964cee207" />

## What it covers

- Digital writes, analog reads and PWM output on an Arduino UNO R3
- Sensor-to-actuator control flow, from raw reading to a driven output
- Serial logging to check behaviour against what the circuit should do
- Wiring on a breadboard with a separate, stable power supply

## Hardware

| Part | Role |
|------|------|
| Arduino UNO R3 | Controller |
| Sensors | Input |
| LED, motor or buzzer | Output |
| Breadboard and jumpers | Wiring |

## Demonstration

[Demo video and project folder](https://drive.google.com/drive/folders/19nO2xyonf41xWDoI_OCgZAh7yHyOrOEV?usp=sharing)

## Author

Vamshikrishna Gadde, Arizona State University. [GitHub](https://github.com/GVK-Engine)
