---
name: uninstall-plugin
description: Use when someone wants to remove the tools Sovra installed for small boards (esptool, mpremote, arduino-cli and its cores) or clean up after removing the microcontrollers plugin.
metadata:
  sovra-title: Remove my small-board tools
  sovra-example: Remove the ESP32 and Arduino tools Sovra installed, but keep my projects
---

# Remove microcontroller tools

Ask what to keep. With approval for each step, remove only what Sovra installed:

1. The Python tools environment: `rm -rf ~/.sovra-mcu` (esptool, mpremote).
2. `arduino-cli` if it was installed for this plugin, using the same method
   (`brew uninstall arduino-cli` on macOS), and its cores and libraries in
   `~/Library/Arduino15` / `~/.arduino15` only if no other program uses them.
3. Leave project folders alone unless the person names ones to delete.
4. Programs already on the boards keep running; reflashing is only needed if they ask.

If they only installed the plugin and never set up a board, they can simply confirm
**Remove** in Plugins.

## Always finish with a plain message

Your last message must be words to the person, never a tool call. Say what was removed and
what was kept.
