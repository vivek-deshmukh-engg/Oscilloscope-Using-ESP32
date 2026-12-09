# Bench Test Plan

## Scope

This plan validates the educational ESP32 oscilloscope display. It does not establish compliance with professional oscilloscope specifications.

## Preconditions

- ESP32 board and SH1106 OLED confirmed.
- Adafruit GFX and Adafruit SH110X libraries installed.
- Analog input front end reviewed and verified safe.
- Low-voltage, current-limited signal source available.
- Reference multimeter or oscilloscope available.

## Test cases

| ID | Test | Procedure | Expected observation |
|---|---|---|---|
| OSC-01 | OLED startup | Power the board with no signal | OLED initializes and UI is visible |
| OSC-02 | ADC baseline | Apply a safe known DC level through the approved front end | Displayed voltage changes monotonically |
| OSC-03 | Waveform display | Apply a low-voltage sine wave | A periodic trace appears |
| OSC-04 | Vpp estimate | Compare displayed Vpp with reference instrument | Difference is recorded; no pass tolerance is claimed before calibration |
| OSC-05 | RMS estimate | Compare displayed RMS with reference; account for DC offset | Difference is recorded |
| OSC-06 | Frequency estimate | Test multiple known frequencies | Frequency estimate and error are recorded |
| OSC-07 | Button debounce | Press each button repeatedly | One scale step per press; no repeated unintended toggles |
| OSC-08 | Run/Stop | Toggle Run/Stop | Buffer stops/resumes updating |
| OSC-09 | Input limits | Verify front-end output over intended input range | ADC pin remains inside board limits |
| OSC-10 | Long run | Operate for 30 minutes with safe input | No unexpected reset or display lockup |

## Evidence to publish

- Board/module revision and firmware commit.
- Front-end schematic and component values.
- Signal generator settings.
- Reference instrument and calibration status.
- Captured OLED output.
- Measured sample interval distribution.
- Error table for Vpp, RMS and frequency.

Do not report the project as calibrated until the results support that statement.
