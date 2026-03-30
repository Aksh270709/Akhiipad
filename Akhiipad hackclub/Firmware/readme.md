#Akhiipad - 4 Key Macropad with Rotary Encoder

Akhiipad is a compact and macropad easy for a beginner featuring 4 programmable keys and a rotary encoder. It is designed by me using a custom PCB and powered by the XIAO RP2040 microcontroller, running KMK firmware (Python-based). This macropad is beginner friendly and even i am also a begginer. 

## Features
*  4 mechanical keys for quick actions
*  Rotary encoder for volume control
*  Powered by RP2040 microcontroller
*  Works as a USB macro keyboard

## Hardware Components
* XIAO RP2040
* 4x Mechanical switches
* 1x Rotary encoder
* Custom PCB

## Keymap
| Button | Function |
| Key 1  | Copy     |
| Key 2  | Paste    |
| Key 3  | Cut      |
| Key 4  | Enter    |

## rotary Encoder
* Rotate Clockwise → Volume Up
* Rotate Counterclockwise → Volume Down

## Firmware

This project uses KMK firmware, which is Python-based and easy to customize.

Main firmware file:

* code.py

You can edit the keymap inside the file to assign different functions to each button.

## Getting Started
1. Install Python
2. Download KMK firmware
3. Place the kmk folder inside a lib/ directory
4. Add code.py to your project
5. Upload files to your microcontroller (optional)

## Future Improvements
* Add RGB lighting
* Add multiple layers for macros
* Add encoder button press action
* Improve case design

## Preview
![pcb](<rohitmacropad — PCB Editor 29-03-2026 10_06_37 AM.png>)
![schematic](<rohitmacropad — Schematic Editor 29-03-2026 11_13_32 AM.png>)
![Case top](<top _ Part Studio 1 - Google Chrome 29-03-2026 11_17_32 AM.png>)
![Case bottom](<top _ Part Studio 1 - Google Chrome 29-03-2026 11_21_57 AM.png>)

## Acknowledgment
Built as part of a Hack Club hardware project to explore PCB design and custom keyboards.