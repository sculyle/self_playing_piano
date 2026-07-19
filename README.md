# Self-Playing Piano

Undergraduate Project Lab that would utilize a Raspberry Pi and custom hardware to actuate solenoids that would play a piano with songs that were downloaded from the internet. The programs in this file leverage MIDI type files to convert songs into notes that can be played recognizably when played on a piano.

## Repository Structure

- `scripts/` — Main programs for MIDI playback and GPIO control
  - `led_piano.py` — Primary playback script; reads a MIDI file and drives GPIO pins to fire solenoids
  - `midi_translation.py` — Core MIDI-to-GPIO translation logic with velocity filtering and pause/resume via signals
  - `midi_msg_output.py` — MIDI message diagnostic output
  - `gpio_off.py` — Utility to turn off all GPIO pins
  - `gui_test.py` / `gui_test_sean.py` — GUI front-end experiments for song selection and control
- `test_scripts/` — Standalone test and debug scripts used during development
- `midi_files/` — Sample MIDI songs used with the project

## Hardware

- Raspberry Pi (GPIO BCM pin mode)
- Custom solenoid driver board wired to 12 piano keys (C4–B4, one octave)
- GPIO pin mapping: C4→4, C#4→17, D4→27, D#4→22, E4→23, F4→10, F#4→9, G4→11, G#4→5, A4→6, A#4→26, B4→21

## Dependencies

```
pip install mido RPi.GPIO
```
