<div align="center">

<a href="https://github.com/Sovra-AI/SovraHarness"><img src="https://raw.githubusercontent.com/Sovra-AI/SovraHarness/main/crates/sovra-ui/assets/branding/sovra-logo.svg" alt="Sovra logo" width="72"></a>

<h1>Sovra small boards plugin</h1>

<p><strong>Program an ESP32, ESP8266, Arduino or similar board from Sovra, and upload with one click.</strong></p>

<p>
  <a href="https://github.com/Sovra-AI/SovraHarness"><img alt="Official Sovra plugin" src="https://img.shields.io/badge/Sovra-official%20plugin-7c3aed"></a>
  <a href="https://github.com/Sovra-AI/sovra-microcontrollers/actions/workflows/check.yml"><img alt="Checks" src="https://github.com/Sovra-AI/sovra-microcontrollers/actions/workflows/check.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue"></a>
</p>

<p>
  <a href="#install">Install</a> ·
  <a href="#what-you-can-ask">What you can ask</a> ·
  <a href="#good-to-know">Good to know</a> ·
  <a href="https://github.com/Sovra-AI/SovraHarness">Get Sovra</a>
</p>

<img src=".github/readme/card.png" alt="The Small boards plugin's card in Sovra: what it does, and a button for an ESP32 or ESP8266, or an Arduino" width="860">

</div>

An official [Sovra](https://github.com/Sovra-AI/SovraHarness) plugin for small boards plugged into your computer by USB: ESP32 and ESP8266 with MicroPython, Arduino with `arduino-cli`, and similar boards. You say what you want in ordinary words; Sovra writes the program for your exact board's pins, uploads it and shows what the board prints.

For a Raspberry Pi Pico, use the [Raspberry Pi plugin](https://github.com/Sovra-AI/sovra-raspberry-pi).

## Install

1. In Sovra, open **Plugins → Made by Sovra**.
2. On **Small boards**, answer **Which board do you have?** with one click. Sovra installs the plugin and shows the first steps.
3. Plug the board in with a USB cable that carries data, press **Start developing** and say what you want, for example *“blink the light every second”*.

<p align="center">
  <img src=".github/readme/flow.png" alt="After choosing ESP32 or ESP8266: two first steps and Start developing" width="860">
</p>

<p align="center"><sub>The first steps Sovra shows for an ESP32 or ESP8266.</sub></p>

## What you can ask

Each skill also sits on Sovra's **Skills** page with a **Try the example** button.

<table>
  <tr><th align="left">Skill</th><th align="left">Say something like</th></tr>
  <tr><td><a href="skills/set-up-a-microcontroller/SKILL.md"><b>Set up my small board</b></a></td><td>“Set up the ESP32 I just plugged in and make its light blink”</td></tr>
  <tr><td><a href="skills/build-for-my-microcontroller/SKILL.md"><b>Build something for my small board</b></a></td><td>“Make my ESP32 read the temperature sensor on pin 4 every few seconds”</td></tr>
  <tr><td><a href="skills/check-my-microcontroller/SKILL.md"><b>Fix or check my small board</b></a></td><td>“My Arduino won't upload anymore, can you find out why?”</td></tr>
  <tr><td><a href="skills/uninstall-plugin/SKILL.md"><b>Remove my small-board tools</b></a></td><td>“Remove the ESP32 and Arduino tools Sovra installed, but keep my projects”</td></tr>
</table>

## Good to know

- Sovra finds the board's port, installs the right tools, and puts MicroPython on ESP boards for you.
- Anything that installs software or changes your computer or the board shows a card first, and nothing runs until you allow it.
- **Remove my small-board tools** removes only what Sovra installed, and keeps your projects.

## License

[MIT](LICENSE).
