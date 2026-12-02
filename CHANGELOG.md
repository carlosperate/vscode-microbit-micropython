# Release Notes

## v0.7.0 - Unreleased

- The "open simulator" command has been removed to keep the list lean, since
  the "Run in simulator" command performs this as well.
- The simulator shows a loading spinner until the board appears, instead of
  an empty panel on slower connections like vscode.dev.
- Needs VS Code 1.103 or later, as the micro:bit manager extension requires it
  and will be the oldest tested version.

## v0.6.0 - 2026/09/28

- The Flash and serial terminal buttons are native VS Code buttons, in a
  section of their own above the simulator.
- A **Show All Actions** icon on the buttons header opens the micro:bit
  menu with every command.
    - Uses BBC micro:bit Manager v0.3.1 (needs v0.3.0 or later).
- Fix project description not loading images on vscode.dev.

## v0.5.0 - 2026/09/23

- Add "Create MicroPython Project" command to create a `main.py` file.
- Flash and terminal buttons are now in two separate lines.
- A project too big for any micro:bit is refused before choosing a board.
- An empty project folder says it is empty, and how to start a project.

## v0.4.0 - 2026/09/19

- MicroPython has its own icon in the activity bar and its own side bar, the
  full height of the window. Its commands are still in the micro:bit menu in
  the status bar.
- Needs BBC micro:bit Manager v0.2.0 or later.

## v0.3.0 - 2026/09/17

- The micro:bit panel moved to use the vscode-microbit-manager extension.
  This extension manages the WebUSB connection, desktop flashing and terminal
  connections.
- Added combined `npm run test:all` command to run all tests.

## v0.2.0 - 2026/09/04

- Added a micro:bit simulator, so code can be run there.
  It appears in the side bar on the micro:bit icon.
- The simulator runs the same files a flash would send, from the **Run in
  Simulator** command or the board's own play button.
- Added **Open Simulator Terminal**, a MicroPython REPL on the simulated board,
  in a VS Code terminal of its own.
- Added a Sensors panel under the simulated board: sliders for the
  accelerometer, compass, temperature, light and sound, a gesture to send, and
  the touch pins. Buttons A and B and the logo stay on the board itself.
- Added a Device section above the simulator, with Flash and Serial Terminal
  buttons and a menu of every command on its header.

## v0.1.0 - 2026/08/31

- Initial release.
- Extension can build a MicroPython hex with the user code, flash it and
  open a serial terminal.
- Known issues: Serial terminal echoes inputted text, MicroPython does as well,
  so we get input text doubled.
