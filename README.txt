Join LAN Button mod for Nuclear Option
=====================================

What it does
------------
Adds a new JOIN LAN button above EXIT GAME on the main menu.
When clicked, it opens a small prompt for a LAN host IP.
You can enter either:
- 192.168.1.50
- 192.168.1.50:7777

If no port is entered, it uses 7777.

Important
---------
Steam still needs to be running, matching what the developer mentioned.
This mod uses the game's UDP client connection path.

Build + install
---------------
1. Make sure BepInEx is already installed in Nuclear Option.
2. Make sure .NET SDK 8+ is installed.
3. Double-click build.bat
4. The compiled DLL will be copied to:
   C:\Program Files (x86)\Steam\steamapps\common\Nuclear Option\BepInEx\plugins\JoinLanButtonPlugin.dll

Manual install after building
-----------------------------
Copy this file:
  bin\Release\netstandard2.1\JoinLanButtonPlugin.dll
into:
  C:\Program Files (x86)\Steam\steamapps\common\Nuclear Option\BepInEx\plugins\

Notes
-----
- The button is cloned from the existing EXIT GAME button so it matches the menu style.
- The popup tries to clone the existing player-name TMP input style from the main menu.
- If the game UI changes in a future patch, the button-finding logic may need a small update.
- Check BepInEx\LogOutput.log if something fails.


Version 1.1.0 changes:
- Added START LAN GAME button above JOIN LAN
- START LAN GAME opens the normal mission picker
- When you confirm a mission from that picker, the mod relaunches Nuclear Option with -socket udp -mission "<mission>" -autoHost
- JOIN LAN still opens the IP prompt and connects to an existing LAN host
