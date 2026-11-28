---
name: build-for-my-microcontroller
description: Use when someone wants a program on their ESP32, ESP8266, Arduino or other small USB board — blink lights, read a sensor, drive a servo, connect to Wi-Fi — and uploaded to the board.
metadata:
  sovra-title: Build something for my small board
  sovra-example: Make my ESP32 read the temperature sensor on pin 4 every few seconds
---

# Build something for a microcontroller

The easiest way is Sovra's **Code** workspace: on the plugin card press **Code for my
ESP32** or **Code for my Arduino**, or open **Code** and pick the board. Describe what you
want, check the changes, then press **Deploy** to upload it and see its first output. Say
this first, in one sentence, then help in chat if they'd rather stay here.

When working in chat:

1. Confirm the board and port (see **Set up my small board** if it isn't set up).
2. Look up the exact board's pinout on the web before choosing pins. Never assume pin
   numbers from another board; on ESP32 avoid strapping and flash pins (6–11) and
   input-only pins (34–39) for outputs.
3. **MicroPython boards:** write `main.py` (plus modules) in a project folder, copy with
   `mpremote connect <port> cp main.py :main.py`, reset with `mpremote connect <port> reset`,
   and show the first output with a short, bounded read
   (`timeout 10 mpremote connect <port> repl` or a `print` loop that ends).
4. **Arduino boards:** keep the sketch in a folder of the same name
   (`blink/blink.ino`), then `arduino-cli compile --fqbn <fqbn> blink` and
   `arduino-cli upload -p <port> --fqbn <fqbn> blink`. Install libraries with
   `arduino-cli lib install "<name>"` after asking. Read output with a bounded
   `arduino-cli monitor -p <port> --config baudrate=115200` (stop after a few seconds).
5. Never put Wi-Fi passwords or keys in files you show or save; read them from a
   separate `secrets.py` / `secrets.h` the person fills in, and add it to `.gitignore`.

Treat motors, relays and mains power as physical: say what will switch before uploading.

## Always finish with a plain message

Your last message must be words to the person, never a tool call. Say what the board is
doing now and how to change it, then list what they can do next.
