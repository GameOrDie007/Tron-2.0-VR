# Tron 2.0 VR

Play the 2003 Tron 2.0 in a PC VR headset, with head tracking, motion controllers and full stereo.
You need your own copy of the game.

Trailer: https://youtu.be/NoWs3Hd8lvg

## Install

1. Download **Tron 2.0 VR Installer.exe** from the [latest release](https://github.com/GameOrDie007/Tron-2.0-VR/releases/latest) and double-click it. (If Windows says it protected your PC: More info, Run anyway.)
2. Press **INSTALL**. It finds your Tron 2.0 by itself (Steam, GOG or a disc install; Steam is not required).
3. Press **PRESS START**, or use the **Tron 2.0 VR** shortcut on your desktop. Start your VR runtime (Virtual Desktop, or Steam Link / SteamVR) first.

Updating keeps your saves and settings.

### Installing by hand

1. Download **Tron-2.0-VR-1.0-PCVR.zip** from the latest release and unzip it anywhere.
2. Double-click **Setup.bat**. It finds your Tron 2.0 by itself (every Steam library, GOG, a disc
   install or the usual folders; Steam is not required) and makes a **VR** folder inside the game's
   folder, with a **Tron 2.0 VR** shortcut on your desktop. If it cannot find the game, drop the
   game's folder on Setup.bat, or drag it into its window. Run it again any time: it never touches
   your saved games or settings.
3. Start your VR runtime (Virtual Desktop, or Steam Link / SteamVR) and Steam.
4. Start **Tron 2.0 VR** from the desktop shortcut, or **Play Tron 2.0 VR.cmd** in the game's VR
   folder. (Starting the game from Steam's Play button runs it flat, at its normal size.)

Setup also fetches the two arcade games for Flynn's Arcade (Tron and Discs of Tron) and the main tracks of the four Tron film soundtracks (about 160 MB, under a minute
on most connections) from the Internet Archive for the jukebox in Flynn's Arcade. They are not part of this download. A track that fails to come is tried
again the next time Setup runs. To skip them, run `files\setup.ps1 -NoMusic`.

Only one file goes beside the game itself: d3d9.dll, which the game loads from there. Everything
else is in the VR folder. A disc install under Program Files needs administrator rights; Setup asks
Windows for them.

The VR folder also holds:

* **Uninstall.bat** takes the mod out: d3d9.dll, the VR files and the shortcut. Your saved games and
  your VR settings are kept.
* **Collect logs.bat** puts the logs, the game's settings and a short description of your PC in one
  zip on your desktop, to send in when something goes wrong. Nothing is sent by itself.

With no headset connected the game plays flat, as normal. Requirements: Windows 10 or 11 and a 32-bit
capable OpenXR runtime (Virtual Desktop or SteamVR).

### For tools and hubs

`Setup.bat -Quiet -GamePath "<game folder>"` installs with no questions; add `-Json` for the result
as JSON, `-Detect` to report without changing anything, `-NoShortcuts` to skip the desktop shortcut.
`files\setup.ps1 -Uninstall -Quiet` uninstalls. Exit codes: 0 done, 1 no game found, 2 error.

## Controls

The controller maps are the two **Controls** pictures in this folder, one for the Meta Quest 3 and one for the Steam Frame.

| | Right controller | Left controller |
|---|---|---|
| Stick | Turn (smooth, 120 deg/s); up/down change weapon | Move |
| Stick click | Tap: subroutines (again to close). Hold: weapon wheel | Run lock |
| Trigger | Throw the disc and fire. Keep holding it to steer the disc. Pointed at something usable up close, it uses it (hold it for transfers) | Block, and recall the disc |
| Grip | Hold the disc; swing and let go to throw | Hold with the right trigger for a disc melee |
| A / X | Jump; A skips cutscenes | Use |
| B / Y | Crouch | Status display |
| Menu button | | Pause menu |

* **Choices and item lists** (Continue or Skip, an archive bin's items): A, B, X and Y pick 1 to 4. The box's top line says so.
* **Block** by raising the disc in front of your face, too.
* **Recenter:** hold both grips for a moment, anywhere (the splash screen too).
* **Game Tome** (the manual as a book in your hands): both palms up together, like holding an open book, for a second. Or VR Options > Game Tome. B, Y or Menu closes it.
* **Menus:** point with your right hand and pull the trigger, or use a stick and A / B. Clicking the left stick in the pause menu hides it for a screenshot.
* **Holsters:** a rod hangs at your hip and a disc sits on your shoulder, both on your gun side. Reach for one and
  squeeze grip to draw it. The ball and mesh weapons stay on the weapon wheel.
* The game's own help files and tutorial name these buttons, and VR Options has a Controls page.
## Steam Frame

Start SteamVR first, then start Tron 2.0 VR on the PC. The Frame's controllers
work as a Quest's do: the right hand's A B X Y and the left hand's D-pad stand in for A B X Y, and
the View button opens the menu. Tron 2.0 is a 32-bit game, and Tron 2.0 VR picks SteamVR's 32-bit
runtime by itself.

## Multiplayer

Disc Arena, Team Derez and Light Cycles all play in the headset. **Multiplayer > Host > Launch** starts a match of your
own, and bots join it (VR Options > Multiplayer Bots: how many, how good, whether they talk). **Join LAN game** lists the
Game Or Die servers, one each for Disc Arena, Team Derez and Light Cycles, running around the clock with bots, and the
matches on your network.

* **Picking a team:** point at a team and pull the trigger, then Back. In Disc Arena and Light Cycles a team holds two
  players: pick one with an open place (shown as a row of dashes).
* **Derezzed:** the arena comes up as a table in front of you until you are back in. A or the trigger brings you back
  where the game allows it. Grip the table to move it; the right stick turns it.
* **Disc Arena's lobby:** between matches you wait in the lobby with no disc. Your team is called to an arena by the game.

## The Holodeck

Every run starts in the Holodeck. Walk through its doorway to reach the game's main menu (VR Options > Holodeck
takes you back to it; VR Options > Your Body > Start in the Holodeck turns the start there off). In it:

* **The weapon wall:** every weapon on the wall, to pick up and try.
* **Flynn's Arcade:** Tron and Discs of Tron in their cabinets, played with your hands on the controls. Tokens,
  soda cans, a pay phone, and a jukebox with the four Tron film soundtracks: touch a card to play it.
* **Server doors:** each Game Or Die server behind a door. Walk in to join it.

## VR Options

**VR OPTIONS** is the top row of the game's own Options screen (Options, from the main menu or the pause menu): turning, the comfort
vignette, left-handed mode, aiming with your hand, vibration, the weapon in your hand, where the
HUD and the menu screen sit, and a Graphics page (render quality, brightness, and a frame rate readout).
Changes apply at once and are saved to `tronvr.ini` in the game's VR folder. Each changed setting has
its own Reset (or press X on it), and each page a Reset page.

* **Move the menu screen:** point at the thin bar under it, hold the trigger and move your hand. It
  stays there until you recenter.
* **Calibration:** VR Options > Calibration fits your hands, your weapons and where they sit on your body, and you
  try them on the Firing Range.
* **Intro movies** are skipped (VR Options > HUD and Menu Screen turns that off).
* **Hits** show as a red glow at the edge of your view on the side they came from, both sides from behind.
  VR Options > HUD and Menu Screen > Damage effect: Classic leaves only the game's own arrows.
* **Updates:** at start Tron 2.0 VR looks once for a newer version, and VR Options says so if there is
  one. Nothing is downloaded by the game. VR Options > HUD and Menu Screen turns the check off.
* Playing in VR never changes your flat settings: the game's resolution and the rest are put back when
  it quits, so starting it flat from Steam looks as it did before.

## Render size

The launcher asks for 3840 x 3328 per eye, which suits a Quest 3 at Virtual Desktop's quality. On a
slower PC, open **Play Tron 2.0 VR.cmd** (in the VR folder) in Notepad and lower the two numbers near the top.

## Tested on

* Meta Quest 3 through Virtual Desktop, Windows 11, Intel Core i7-14700K, NVIDIA GeForce RTX 5080, 64 GB.
* The Steam release of Tron 2.0 (v1.042) and the GOG release, with and without the Killer App Mod.
* Steam Link and SteamVR headsets use the same path as Virtual Desktop.
* Quest Link and Air Link: Meta's 32-bit OpenXR runtime loads and answers the game (checked with no headset on), but a
  full session on Link has not been played yet. Set Meta as the active OpenXR runtime in the Meta Horizon Link app.

## Updating

Unzip the new version anywhere and run its **Setup.bat**. It replaces the VR files and nothing else: your saved
games, your game settings and your VR settings (tronvr.ini) are kept.

## Questions

* **The game starts flat, on the monitor.** Start your VR runtime first, then use the **Tron 2.0 VR** shortcut. Steam's
  own Play button always starts it flat. The first lines of `VR\tronvr.log` say why VR was not used.
* **It is blurry or it stutters.** VR Options > Graphics has a render quality row and a frame rate readout. On a slower
  PC lower the render size (see Render size above).
* **My antivirus complains about d3d9.dll.** The mod works by standing in for that file beside the game, which some
  scanners flag by habit. The release is checked with Windows Defender before it goes out.
* **I am left-handed.** VR Options > Hands and Weapons > Leftorium.
* **Can I play flat again?** Yes. Start the game from Steam as before, or run Uninstall.bat in the VR folder.
* **Hosting a match for friends.** In Multiplayer > Host, set **LAN only** to Yes. The game's old online listing
  service closed years ago, and with LAN only off the game still asks it about every player who joins.
* **Something broke.** Run **Collect logs.bat** in the VR folder and send the zip it leaves on your desktop.

## Known issues

* Closing the game window while a menu is up can crash on the way out. This is the original game
  (it happens without the mod); quit from the game's own menu instead.
* The Suffusion's build-up when you draw it (the rod flying apart and the energy ring) is not seen in the headset:
  the gun appears ready in your hand.

## Credits

Tron 2.0 VR is a Game Or Die project. Tron 2.0 is by Monolith Productions and Buena Vista Interactive. VR mod by Game Or Die, free to play,
all rights reserved ([LICENSE](LICENSE)). The parts by other people, and their licences, are listed in
`LICENSES\README.txt` in the download.
