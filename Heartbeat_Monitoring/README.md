# ❤️ Heartbeat Monitoring with Pulse Sensor (Arduino)

A simple heartbeat monitor using an **Arduino** and a **Pulse Sensor** (the purple analog sensor). It reads the pulse signal, streams it to the Serial Monitor/Plotter, and blinks the on-board LED every time a heartbeat is detected.

> ⚠️ **Not a medical device.** This is an educational project. Do not use it for health decisions.

## Features

- Reads the analog pulse signal from the sensor on `A0`
- Prints raw values to the Serial Monitor (9600 baud) so you can see the waveform in the **Serial Plotter**
- Blinks the on-board LED (pin 13) when the signal rises above a threshold (a heartbeat)
- Adjustable detection threshold

## Hardware Required

| Component | Qty |
|-----------|-----|
| Arduino Uno (or compatible) | 1 |
| Pulse Sensor (analog, purple) | 1 |
| Jumper wires | 3 |
| USB cable | 1 |

## Wiring

| Pulse Sensor | Arduino |
|--------------|---------|
| Signal (S) | A0 |
| + | 5V (or 3.3V) |
| - | GND |

The LED used is the Arduino's built-in LED on pin 13. See [docs/wiring.md](docs/wiring.md) for tips on sensor placement.

## Software Requirements

- [Arduino IDE](https://www.arduino.cc/en/software). No extra libraries are needed.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/Heartbeat_Monitoring.git
   cd Heartbeat_Monitoring
   ```
2. Open `Heartbeat_Monitoring/Heartbeat_Monitoring.ino` in the Arduino IDE.
3. Select **Tools → Board → Arduino Uno** and the correct port.
4. Upload the sketch.
5. Open **Tools → Serial Plotter** (9600 baud) to see the pulse waveform, or the Serial Monitor to see the raw numbers.
6. Place your fingertip on the sensor. The LED blinks with each beat.

## How It Works

1. `analogRead(A0)` returns a value from 0 to 1023 that rises and falls with blood flow under the sensor.
2. The value is printed every 10 ms.
3. When the value is above `Threshold` (550), the LED turns on. Otherwise it turns off.

## Configuration

| Setting | Variable | Default |
|---------|----------|---------|
| Detection threshold | `Threshold` | 550 |
| Sensor pin | `PulseSensorPurplePin` | `A0` (0) |
| LED pin | `LED13` | 13 |
| Sample interval | `delay(10)` | 10 ms |

If the LED stays on or off, look at the Serial Plotter and set `Threshold` roughly halfway between the lowest and highest values.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Flat line | Check wiring and that the sensor is touching skin. |
| LED always on/off | Adjust `Threshold` to match your signal range. |
| Noisy signal | Hold still, press lightly, keep wires short, cover the sensor back. |
| No serial output | Set the Serial Monitor to 9600 baud. |

## Project Structure

```
Heartbeat_Monitoring/
├── Heartbeat_Monitoring/
│   └── Heartbeat_Monitoring.ino   # Main sketch
├── docs/
│   └── wiring.md                  # Wiring and usage tips
├── .gitignore
├── LICENSE
└── README.md
```

## Future Improvements

- Calculate and display beats per minute (BPM)
- Show BPM on an LCD/OLED display
- Send readings over Wi-Fi/Bluetooth (ESP8266/ESP32) to an app or cloud dashboard
- Use the PulseSensor Playground library for automatic thresholding and BPM

## License

Released under the [MIT License](LICENSE).
