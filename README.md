# ESP32 Five-IR Line Follower

Five analog IR sensors and two PWM-controlled DC motors. Uses rule-based steering, not PID or maze solving.

## Files

- `original/arm/arm.ino`: existing line-follower code, copied from the Arduino repository without changes.
- `sensor_test/sensor_test.ino`: new sensor calibration utility.
- `line_follower/line_follower.ino`: new compact rule-based reference; not a hardware-verified replacement.

## Hardware

| Signal | GPIO |
| --- | --- |
| IR sensors (left to right) | 34, 36, 35, 39, 32 |
| Left PWM / direction | 23, 21, 22 |
| Right PWM / direction | 33, 26, 27 |

The original threshold is 2000 ADC counts, with higher readings treated as black. Verify polarity and safe voltage (ESP32 inputs are not 5 V tolerant). Sketches use Arduino ESP32 2.x LEDC functions. Use one sketch at a time.

## Working

The sensor pattern identifies the line position. Slow the inner wheel or reverse it for sharper turns. A centered pattern drives forward. The compact variant stops on lost line, intersection or unknown pattern.

## Testing

Open the sensor test in Arduino IDE, select the correct ESP32 board and inspect readings at 115200 baud without motor power. Calibrate threshold, confirm pinout and motor direction, then test low-speed motion with an independent power cutoff. No measured performance is claimed.

Original source: [Arduino](https://github.com/Pranav-710/Arduino/blob/main/arduino%20codes/arm.ino).
