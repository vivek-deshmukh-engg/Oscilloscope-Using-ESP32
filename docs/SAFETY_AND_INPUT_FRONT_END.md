# Input Front-End and Electrical Safety

## Absolute rule

Never connect mains voltage, a high-voltage node, or an unknown signal directly to ESP32 GPIO34. The ESP32 is not a high-voltage measurement instrument and the firmware does not provide galvanic isolation.

## Required front-end design work

Before connecting an external signal, define:
- Maximum input voltage and transient voltage.
- Signal source impedance and frequency range.
- Attenuation ratio and resistor voltage/power ratings.
- DC biasing if the signal swings below ground.
- Input current limiting and clamp strategy.
- AC/DC coupling requirements.
- Grounding and isolation boundary.
- Expected ADC input range for the exact ESP32 board.

The ADC pin must remain within the electrical limits specified for the exact ESP32 module/board. A simple resistor divider alone is not automatically adequate protection for transients or negative voltages.

## Safe development sequence

1. Start with the ESP32 disconnected from any external circuit.
2. Verify the board ADC pin and OLED operation.
3. Use a current-limited, low-voltage function generator or a known safe signal source.
4. Measure the front-end output with a separate trusted instrument before connecting GPIO34.
5. Begin at a small amplitude and low frequency.
6. Check for clipping and unexpected DC offset.
7. Compare the displayed values with a calibrated reference instrument.
8. Record error over input amplitude and frequency before making accuracy claims.

## Calibration record template

| Parameter | Record |
|---|---|
| ESP32 board/module revision | Not recorded |
| ADC attenuation setting | 11 dB in current sketch |
| ADC reference/conversion calibration | Not performed |
| Input divider ratio | Not specified |
| Input protection network | Not specified |
| Reference instrument | Not specified |
| Test signal amplitude/frequency | Not measured |
| Vpp/RMS/frequency error | Not measured |

Do not publish accuracy or bandwidth figures until this record is populated with repeatable measurements.
