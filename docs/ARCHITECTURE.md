# System Architecture

## Functional signal path

```text
External analog signal
        |
        v
External attenuation / bias / protection network
        |
        v
ESP32 ADC1 input (GPIO34)
        |
        v
32-reading average per displayed sample
        |
        v
128-point rolling sample buffer
        |
        +--> Min / max --> Vpp estimate
        |
        +--> Mean square --> RMS estimate (includes DC offset)
        |
        +--> Threshold crossings --> approximate frequency
        |
        v
SH1106 128x64 OLED
```

## Hardware interface

| Signal | ESP32 GPIO | Notes |
|---|---:|---|
| Analog input | 34 | ADC1 input-only pin |
| V/div increase | 32 | INPUT_PULLDOWN; button to 3.3 V |
| V/div decrease | 33 | INPUT_PULLDOWN; button to 3.3 V |
| T/div increase | 25 | INPUT_PULLDOWN; button to 3.3 V |
| T/div decrease | 26 | INPUT_PULLDOWN; button to 3.3 V |
| Run/Stop | 27 | INPUT_PULLDOWN; button to 3.3 V |
| OLED SDA/SCL | Board Wire defaults | Confirm board pin mapping |
| OLED address | 0x3C | Must match module straps |

## Sampling behavior in current firmware

The firmware takes 32 ADC readings and averages them for each displayed sample. It shifts a 128-point buffer, updates one new sample, draws the display and then delays based on the selected time-per-division value.

The displayed sample interval is therefore not guaranteed to equal the calculated timebase. ADC conversion, averaging, drawing and serial/runtime overhead all contribute to elapsed time. The frequency estimator uses an idealized sample-rate calculation rather than timestamps measured for each sample.

## Measurement definitions and limitations

- Vpp = maximum sample voltage minus minimum sample voltage in the current buffer.
- Vrms = square root of mean squared sample voltage. This includes DC offset; it is not AC-only RMS.
- Frequency is estimated from crossings around half the configured 3.3 V reference. It is unreliable for noisy, clipped, offset, low-amplitude or non-periodic waveforms.
- ADC conversion assumes a linear 0–3.3 V mapping. ESP32 ADC attenuation, nonlinearity, board variation and input source impedance affect accuracy.
- The selected V/div values are displayed but are not yet applied as a calibrated vertical gain/offset transform.
- The selected T/div affects the nominal delay, but actual sample timing is not measured.

This is an educational display prototype, not a calibrated oscilloscope or a safety-rated measurement instrument.
