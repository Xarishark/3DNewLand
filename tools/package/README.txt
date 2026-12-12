3DNewLand - Super Mario 3D Land on PC, without an emulator
==========================================================

The game's code runs as native code that is built on your PC from your own copy of the
game. A small 3DS runtime of its own stands in for the console: no emulator is involved.
Nothing of the game comes with this program. The game runs on one screen: the 3DS's top
screen fills yours, and the touch screen's menus are drawn over it.

You need
--------
- A decrypted dump of Super Mario 3D Land, the USA release, revision 1: a .3ds, .cci or .cxi
  file, or one compressed by Azahar (.zcci, .zcxi), which is read as it is.
- A graphics card with Vulkan 1.3.
- About 1 GB of free space and an internet connection for the first build (it downloads
  the build tools: Zig, capstone and, on Windows, Python; about 105 MB).

First start
-----------
1. Windows: unpack the zip anywhere you can write to and start 3dnewland.exe.
   Linux / Steam Deck: make the AppImage executable and start it.
   macOS (Apple Silicon, macOS 13 or newer): unzip it and open 3dnewland.app. It is not
   notarized: the first time, choose "Open Anyway" in System Settings, Privacy & Security.
2. GAME tab, "Game file": choose your dump with Browse... or type its path.
3. "Build the native code". This takes a few minutes the first time, then it is done.
4. Play.

The same menu opens in the game with F1, or Back + Start on a controller. The launcher comes
back when the game closes.

3dnewland-direct.exe, beside 3dnewland.exe, starts the game straight away, without the
launcher: use it for a desktop shortcut, Steam or a frontend. When the game cannot start yet
(no game file, or the native code needs building), it opens the launcher. On Linux the
launcher makes 3dnewland-direct.sh beside the AppImage once the native code is built.

Android
-------
The Android app (3dnewland-<version>-android-arm64.apk: Android 10 or newer, a 64-bit
phone or handheld with Vulkan 1.1 or newer; a controller, or the touch controls drawn over the
game, on by default) cannot build the native code itself:
the PC version builds it for the app.
1. On the PC, with your game file chosen: GAME tab, "Build for Android" (a few minutes).
2. Copy your game file and the PC's user/nl/recomp-android folder to the device, into its
   Download folder for example.
3. Install the APK and start it. On its GAME tab, "Browse..." takes the game file and
   "Choose recomp-android..." the folder (open it, then "Use this folder"). Play.
They can also be put in place by hand over USB, as a video shows
(https://youtu.be/MQ2ipegMHRg): the game file in
Android/data/io.github.gminustwo.newland/files/user, the folder in user/nl there.

Updates
-------
When a new version is out, the launcher's GAME tab says so when it starts. "Update now"
downloads it and replaces this program's files where they are (the same folder or the same
AppImage), then starts the new version. Your saves, settings, mods and the native code are
kept. "What's new" opens the release's page.

Your files
----------
Everything goes in the user folder ("Open the user folder" on the GAME tab): user\ beside
3dnewland.exe, user/ beside the AppImage on Linux, ~/Library/Application Support/3dnewland
on a Mac (or a user folder you make beside 3dnewland.app). It holds your saves
(native-save/savedata/GameData.bin), settings, logs, save states, the native code and its
build tools. To bring saves from a 3DS or an emulator, use "Import saves..." and choose the
folder they are in (a Checkpoint or JKSM backup, or the emulator's folder); your current
saves are kept in nl/save-backups.

Controls
--------
Controller (by button position, as on the 3DS):
  Move: left stick or D-pad     Jump: A or B          Run, throw: hold X or Y
  Crouch, ground pound: LB, RB, LT or RT              Turn the camera: right stick
  Use the stocked item: Back    Pause: Start          Settings: Back + Start
  Save state: Back + RB         Load state: Back + LB     Fast-forward: hold the right stick's click
Keyboard (change them in the menu's CONTROLS tab):
  Move WASD or the arrows       Jump Space or F       Run V or R
  Crouch Q, E, Left Shift or C  Camera 2 / 3, or drag with the right mouse button
  Stocked item Backspace
  Pause Tab                     Settings F1           Save state F5, load state F8
  Fast-forward: hold G
  Fullscreen F11
The picture fills 16:10, 21:9 and 32:9 screens with more of the level; the HUD keeps its
shape in the corners.

Licenses
--------
3DNewLand is free software under the GNU GPL version 3 or later (LICENSE-GPL-3.0.txt). The
parts from the emulator-based Samus Returns port it grew from are GPL 2.0 or later
(LICENSE-GPL-2.0.txt). zstd, which reads compressed game files, is BSD (LICENSE-zstd.txt).
shaderc, which compiles the game's vertex shaders for the graphics card, is Apache 2.0 (in
the Windows zip: LICENSE-shaderc.txt). Dear ImGui and AMD FidelityFX FSR 1 are MIT. The
system archives in sysdata/ (the Mii data, the bad word list, the font) are free
replacements, described in sysdata/README.md; the font's license is
sysdata/OFL-Montserrat.txt. The Linux AppImage also holds MHGU Recomp's second display code
(MIT, LICENSE-MHGU-Recomp.txt).
Super Mario 3D Land belongs to Nintendo; this program contains none of it.
