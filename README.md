# Sovra microcontrollers plugin

An official [Sovra](https://github.com/Sovra-AI/SovraHarness) plugin for small boards
plugged into your computer by USB: ESP32 and ESP8266 (with MicroPython), Arduino (with
`arduino-cli`) and similar boards. For the Raspberry Pi Pico, use the Raspberry Pi plugin.

## What it does

- **Set up my small board**: finds the board's port, installs the right tools and puts
  MicroPython on ESP boards.
- **Build something for my small board**: writes the program for your exact board's pins,
  uploads it and shows what it prints.
- **Fix or check my small board**: missing ports, failed uploads and boards that keep
  resetting.
- **Remove my small-board tools**: removes only what Sovra installed.

## Use it

1. In Sovra open **Plugins → Made by Sovra** and choose **Install** on *Small boards*.
2. Press **Code for my ESP32** (or **Arduino**). Sovra opens **Code** with a project for it.
3. Say what you want ("blink the light every second"), check the changes, press **Deploy**.

Anything that installs software or writes to a board shows a card first, and nothing
runs until you allow it.

## License

MIT. See [LICENSE](LICENSE).
