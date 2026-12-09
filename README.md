# ESP32-Based Digital Oscilloscope

A compact educational oscilloscope prototype built around an ESP32 and a 128×64 SH1106 OLED. The firmware samples an analog input, plots a scrolling waveform and calculates basic voltage and frequency estimates.

## Features in the checked-in firmware

- Analog input sampling on ESP32 GPIO 34 (ADC1 channel 6).
- 12-bit ADC configuration and 11 dB attenuation.
- 128-sample waveform buffer displayed on a 128×64 OLED.
- Averaging of 32 ADC readings for each displayed sample.
- Voltage peak-to-peak estimate (Vpp).
- RMS voltage estimate (Vrms).
- Approximate frequency estimate using threshold crossings.
- Push-button controls for vertical scale, time scale and Run/Stop.
- SH1106 OLED graphics using Adafruit GFX and Adafruit SH110X libraries.

> **Measurement caution:** This is a learning prototype, not a calibrated test instrument. The firmware uses a simplified ADC voltage conversion and zero-crossing estimate. Accuracy, input bandwidth, sampling timing and voltage range depend on the board and circuit. Never connect mains or signals beyond the ESP32 input limits.

## System architecture

```text
Analog signal
     |
Input protection / conditioning
     |
ESP32 ADC (GPIO 34)
     |
Averaging + sample buffer
     |
Vpp / Vrms / frequency estimates
     |
SH1106 OLED (128 × 64)
```

The input conditioning network must ensure the ADC pin remains within its permitted voltage range. The firmware itself does not provide isolation or high-voltage protection.

## Hardware

| Component | Purpose |
|---|---|
| ESP32-WROOM-32 | ADC sampling and processing |
| SH1106 OLED, 128×64, I²C | Waveform and measurement display |
| Input conditioning / voltage divider | Scale the signal to a safe ADC range |
| Push buttons | Adjust V/div, T/div and Run/Stop |
| USB 5 V supply | Board power |

## Pin configuration

| Function | ESP32 GPIO |
|---|---:|
| Analog input | 34 |
| V/div increase | 32 |
| V/div decrease | 33 |
| T/div increase | 25 |
| T/div decrease | 26 |
| Run/Stop | 27 |
| OLED I²C | Default `Wire` pins for the selected board |
| OLED I²C address | 0x3C |

The button inputs are configured as `INPUT_PULLDOWN`; wire each button so pressing it connects the input to 3.3 V, with a common ground reference.

## Software requirements

- Arduino IDE
- ESP32 board package
- Adafruit GFX Library
- Adafruit SH110X Library
- Wire library (included with Arduino framework)

## Build and run

### PlatformIO

The repository includes a `platformio.ini` environment for the generic ESP32 development board. Open the repository in VS Code with PlatformIO installed, then run `pio run` to compile. Confirm the selected board matches your hardware before uploading.

### Arduino IDE

1. Install Arduino IDE and the ESP32 board package.
2. Install Adafruit GFX and Adafruit SH110X through Library Manager.
3. Connect the OLED to the board's I²C pins.
4. Connect the conditioned analog signal to GPIO 34.
5. Wire the five control buttons to the GPIOs listed above.
6. Open `Oscilloscope.ino`, select the correct ESP32 board and port, then upload.
7. Observe the waveform and measurements on the OLED.

## Controls

- **V/div + / −:** Change the selected vertical scale value.
- **T/div + / −:** Change the selected time scale value.
- **Run/Stop:** Pause or resume waveform buffer updates.

The current source defines the scale selections and displays them, but the voltage-to-pixel mapping is based on the ADC's 0–3.3 V range rather than applying the selected V/div value to the waveform amplitude. Treat the scale labels as UI controls pending full calibration.

## Measurement calculations

- ADC voltage estimate: `V = ADC × 3.3 / 4095`
- Peak-to-peak: `Vpp = Vmax − Vmin`
- RMS: `Vrms = sqrt(mean(V²))`
- Frequency: estimated from crossings around half the reference voltage.

The RMS calculation includes the signal's DC offset. For AC-only RMS, subtract the mean before calculating RMS. The frequency estimator is approximate and can be inaccurate for noisy, clipped or non-sinusoidal inputs.

## Repository files

- `Oscilloscope.ino` — ESP32 firmware.
- `AMCL Report CRO.pdf` — project report.
- `AMCL Literature Review_ESP32.pdf` — literature review.
- `AMCL Conferance.pdf` — conference document.
- `AMCL_Final_Poster.pdf` — project poster.

## Engineering documentation

- [Architecture and measurement limitations](docs/ARCHITECTURE.md)
- [Input front-end safety and calibration](docs/SAFETY_AND_INPUT_FRONT_END.md)
- [Bench test plan](docs/TEST_PLAN.md)

## Limitations and future work

- Single analog channel.
- Limited ADC resolution and sampling performance compared with dedicated oscilloscopes.
- No calibrated probe or input protection circuit is defined in the firmware.
- Timebase and voltage scale require proper implementation and calibration.
- Improve sampling with hardware timers or DMA where supported.
- Add trigger control, AC/DC coupling, calibrated attenuation and a safer input front end.
- Consider an external ADC for improved performance.

## Safety

Do not connect this prototype directly to mains electricity, high-voltage circuits or unknown signal sources. Use a properly rated, isolated and current-limited signal-conditioning front end and verify the input voltage before connecting it.

## Author

**Vivek Deshmukh**  
Electronics and Telecommunication Engineering
