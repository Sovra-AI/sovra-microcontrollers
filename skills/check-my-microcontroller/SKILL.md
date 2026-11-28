---
name: check-my-microcontroller
description: Use when someone's ESP32, ESP8266, Arduino or other small board isn't showing up, won't upload, keeps resetting, or they want to see what it is printing.
metadata:
  sovra-title: Fix or check my small board
  sovra-example: My Arduino won't upload anymore, can you find out why?
---

# Check a microcontroller

Read before you change anything, one step at a time:

1. Is it there? List serial ports (see **Set up my small board**). No port: try another
   cable (many only charge) and another USB socket, and check for the CH340/CP210x
   driver on macOS and Windows.
2. Who has the port? Another program (an IDE's serial monitor) blocks uploads:
   `lsof <port>` on macOS and Linux.
3. What does it say? A short bounded read of its output (MicroPython:
   `mpremote connect <port> repl` for a few seconds; Arduino:
   `arduino-cli monitor -p <port>` for a few seconds). Repeating boot messages mean it
   keeps resetting: usually power (a motor or LED strip drawing too much) or a crash.
4. Upload fails on ESP boards: hold **BOOT** while the upload starts, or lower the baud.
   On Arduino: check the FQBN from `arduino-cli board list` matches the board.

Only erase or reflash when the person agrees, and say first that it wipes the board.

## Always finish with a plain message

Your last message must be words to the person, never a tool call. Say what you found and
what you'd do next, one short line each.
