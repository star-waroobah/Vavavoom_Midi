# Vavavoom: Custom USB-C MIDI Keypad

[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https://github.com/star-waroobah/Vavavoom_Midi)

Vavavoom is a custom-designed USB-C MIDI keypad built for interactive music creation and Digital Audio Workstation (DAW) control. Designed entirely in KiCad, it puts music production hardware right at your fingertips using mechanical switches, a rotary encoder, and a custom capacitive touch strip. I made it as my Half-Life Week 3 project, to learn more about KiCad PCB design and to try out a capacitive touch strip.

## Features

* **Microcontroller:** Powered by the Waveshare ESP32-S3-Zero, which handles USB connectivity and processes user inputs.
* **Mechanical Switches:** 3 Kailh Choc mechanical switches for triggering notes or shortcuts.
* **Rotary Encoder:** An Alps EC11 encoder used for volume control, scrolling, or parameter adjustments.
* **Capacitive Touch Strip:** A custom 7-pad touch interface connected to the ESP32's touch pins to act as a pitch bend or mini touch keyboard.

## Schematic
<img width="1258" height="850" alt="vavavoom_schematic" src="https://github.com/user-attachments/assets/0b4b344a-a6a7-40ce-91fd-0e0031dfb58e" />

## PCB
<img width="981" height="805" alt="vavavoom_pcb" src="https://github.com/user-attachments/assets/e69e090c-fc9c-4ba4-88e8-52b6adc20b47" />

## 3D view
<img width="967" height="859" alt="Screenshot 2026-11-02 182628" src="https://github.com/user-attachments/assets/4beb2a65-b567-4571-a4c1-b7add3a25328" />

## Firmware
My firmware is based on Kai Pereira's MIDI Keypad guide and uses CircuitPython and KMK.

### Modifications
- Updated GPIO assignments to match my PCB schematic.
- Added a smart slider function to improve minimum and maximum MIDI value handling and avoid duplicate messages.

The firmware will be tested on the assembled PCB during build week.

### Credits
Original firmware and hardware guide by Kai Pereira:
https://github.com/KaiPereira/MIDI-Keypad


## Bill of Materials (BOM)

| Component | Quantity | Supplier | Total Cost | Link |
|---|---:|---|---:|---|
| EC11 Rotary Encoder | 1 | Daraz | $1.99 | [Product](https://www.daraz.pk/products/1-ec11-30-15-15-i615433553.html) |
| ESP32-S3-ZERO | 1 | Daraz | $6.88 | [Product](https://www.daraz.pk/products/esp32-wifi-5-i1983828380.html) |
| Custom PCB with Capacitive Touch Keys | 1 order | PCBX | $7.97 | [Website](https://www.pcbx.com/) |
| Mechanical Switches | 1 pack | Daraz | $4.35 | [Product](https://www.daraz.pk/products/mechanical-keyboard-switch-for-mechanical-gaming-keyboard-5-pin-switches-red10pcs-i1950018328.html) |
| SK6812MINI-E RGB LEDs | 3 | PCBX (Quote Pending) | $2.89 (Estimated) | Pending |
| WH148 B10K Rotary Potentiometers | 1 pack (3 pcs) | Daraz | $0.93 | [Product](https://www.daraz.pk/products/3-wh148-10k-i102982029-s1248918203.html) |
| Estimated Shipping | - | - | $7.99 | - |
| **Total Estimated Cost** | | | **$33.00** | |

### Component Sourcing Notes

- I replaced the original slide potentiometers with more affordable WH148 B10K rotary potentiometers to stay within my budget without losing functionality.
- Due to high international shipping costs to Pakistan, I have requested a combined component quotation from PCBX for the SK6812MINI-E LEDs.
- PCBX is expected to respond within two business days.
- The BOM and shipping costs are estimates and will be updated once the quotation is received.
