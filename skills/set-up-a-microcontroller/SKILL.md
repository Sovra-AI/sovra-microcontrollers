---
name: set-up-a-microcontroller
description: Use when someone has plugged an ESP32, ESP8266, Arduino or similar small board into this computer by USB and wants to set it up — find it, install the tools to program it, put MicroPython on an ESP board, or check it answers.
metadata:
  sovra-title: Set up my small board
  sovra-example: Set up the ESP32 I just plugged in and make its light blink
---

# Set up a microcontroller

Ask one question at a time, only what you need. Look up board-specific details (flash
addresses, driver names, firmware versions) on the web from the maker's or
micropython.org's own pages, and say which page you used.

1. **Which board.** If they don't know, list USB serial devices
   (`ls /dev/cu.* /dev/tty.usb* 2>/dev/null` on macOS, `ls /dev/ttyUSB* /dev/ttyACM* 2>/dev/null`
   on Linux, `mode` on Windows) before and after they plug it in. A new `ttyACM`/`usbmodem`
   port is often an Arduino or a board with native USB; `ttyUSB`/`usbserial`/`wchusbserial`
   is a USB-serial chip (CP210x, CH340) common on ESP boards. A missing port usually
   means a charge-only cable or a missing CH340/CP210x driver; say so plainly.
2. **ESP32 / ESP8266 with MicroPython.** Install the tools in a virtual environment with
   the person's approval: `python3 -m venv ~/.sovra-mcu && ~/.sovra-mcu/bin/pip install esptool mpremote`.
   Download the right firmware for the chip from micropython.org/download (show the page).
   First install erases the board: say so and ask. Then
   `esptool --port <port> erase_flash` and
   `esptool --port <port> --baud 460800 write_flash <address> <firmware.bin>` where the
   address comes from that board's download page (0x1000 for the classic ESP32, 0x0 for
   ESP32-C3/S3/C6 and ESP8266). If flashing fails part way, retry without `--baud 460800`.
   Check it: `mpremote connect <port> exec "import sys; print(sys.implementation)"`.
3. **Arduino.** Install `arduino-cli` (Homebrew on macOS, the official install script on
   Linux, winget on Windows), then `arduino-cli core update-index`,
   `arduino-cli board list` to get the port and FQBN, and
   `arduino-cli core install <vendor:arch>` for that board (for example `arduino:avr`).
   On Linux, if upload says permission denied, the user needs the `dialout` group; ask
   before adding them and explain they must sign out and in again.
4. **Prove it with a blink**, then tell them they can press **Code for my board** on the
   plugin card (or open **Code** and pick their board) to build something and **Deploy** it.

## Always finish with a plain message

Your last message must be words to the person, never a tool call. Say what is installed,
which port the board is on, and what they can do next, one short line each.
