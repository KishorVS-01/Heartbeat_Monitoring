# Wiring Guide (Arduino Uno + Pulse Sensor)

| Pulse Sensor wire | Arduino Uno |
|-------------------|-------------|
| Signal (S, purple) | A0 |
| + (red)           | 5V (or 3.3V) |
| - (black)         | GND |

The on-board LED on **digital pin 13** blinks with each detected pulse (no extra parts needed).

## Notes
- Place a fingertip (or earlobe) gently on the sensor's front. Too much pressure restricts blood flow and flattens the signal.
- Keep the sensor still and your hand warm; cold fingers give a weak signal.
- Cover the exposed back of the sensor (tape or heat-shrink) so skin sweat doesn't short the electronics.
- Power the Arduino from a laptop on battery or a clean supply if you see mains noise.
