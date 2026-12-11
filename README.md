# Ps Legacy
README
 · MD
PS Legacy

Turn your keyboard and mouse into a DualShock 4 controller for PS Remote Play on Windows.

PS Legacy creates a virtual controller on your PC. Remote Play sees it as a regular gamepad, so you can play your PS5 games with keys and a mouse.

Ko-fi: https://ko-fi.com/pslegacy/goal?g=0

Features
On-screen controller that lights up as you press keys
Click to rebind: left-click any button or stick direction, then press a key
Mouse buttons: right-click any control to bind a mouse button instead
Mouse look on the right stick, with sensitivity and Invert Y (toggle with F8)
Smooth keyboard sticks that ease in instead of snapping to full
D-pad on the controller picture, with arrow keys by default
Presets for common game types, plus your own saved presets
F12 stops the controller from any window
Built-in presets
Preset	For
GTA VI (GTA V PC inputs)	Open-world games. Uses GTA V's PC layout, with mouse aim and fire
Third-person shooter	Shooters with mouse aim and fire
Racing	Steering on A/D, throttle and brake on W/S
Platformer	Arrow keys and a jump button
Fighting game	WASD for movement, I/J/K/L and U/O for buttons
Sports (EA FC style)	Sports games with a sprint button

The GTA VI preset is a best guess based on GTA V's PC defaults. Check it against the game's own control settings and edit it if anything differs.

Requirements
Windows 10 or 11
Python 3.10+ (tick Add python.exe to PATH during install)
The ViGEmBus driver. The installer included in this project sets it up.
PS Remote Play for PC, installed and signed in
Installation
Download the project and unzip it anywhere, such as your Desktop.
Double-click install.bat and click Yes when Windows asks for administrator permission.
Open PS Legacy from the desktop shortcut.
Restart Windows once if the virtual controller doesn't appear.
Usage
Choose a preset from the drop-down, or make your own with + New.
Click START. The status bar shows that the controller is live.
Open PS Remote Play and play. Keys and the mouse now control the virtual controller.
Press F12 or click STOP to stop.

Before you start, disconnect any physical controller so Remote Play only uses the virtual one.

Mouse look

Turn on Mouse look (F8), then move the mouse to turn the camera. Use the sensitivity slider and Invert Y to adjust it. Mouse look pauses while the PS Legacy window has focus, so you can still click the app.

Tip: in Windows Settings > Mouse, turn off Enhance pointer precision for consistent aim.

Troubleshooting
"Couldn't create the virtual controller": ViGEmBus isn't installed or isn't running. Run install.bat again and restart Windows.
Remote Play doesn't respond: make sure no physical controller is connected, then restart Remote Play. Some Remote Play versions need a restart before they detect a new controller.
Up and down feel backwards: this was fixed in the current version. If you still see it, open an issue and include your Windows version.
Keys don't work in a game: check that the game isn't using raw input for a different device. Press START again after changing bindings.
Notes and limitations
Windows only. The ViGEmBus driver doesn't run on macOS or Linux.
Tested with the DualShock 4 report format. Every game and Remote Play version handles virtual controllers the same way, so results can vary.
The app reads keys globally while it runs, so keys also reach the window you're using.
Support

If PS Legacy helps you play, you can support its development on Ko-fi:

Ko-fi

Support helps me keep the project going and add features like new presets and controller improvements.

Credits
ViGEmBus by nefarius: the virtual gamepad driver
vgamepad: Python bindings for ViGEmBus
Disclaimer

PS Legacy is an independent project and is not affiliated with, endorsed by, or sponsored by Sony Interactive Entertainment. PlayStation, PS5, PS Remote Play, and DualShock are trademarks of Sony Interactive Entertainment.
