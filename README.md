# Quick Teleport
![Quick Teleport](banner.jpg)

**Save a spot in GTA 6 and jump back to it with one button, car and all.** You arrive stopped and facing the same way, ready for another try. Made for drift runs and stunts.

An addon for the Kerosene mod menu.

## Controls
| | Controller |
|---|---|
| **Save the spot** | Hold **L1**, press **D-pad up** |
| **Go back to it** | Hold **R1**, press **D-pad up** |

There are no keyboard keys at first. Add your own in Kerosene under **Settings > Hotkeys** (U and Y are free).

## What you need
- GTA VI running through VODKA, story mode
- [Kerosene](https://kerosene.gg) 0.13.5 or newer

## Install
1. Download **QuickTeleport-1.0.0.zip** from [Releases](../../releases/latest) and unzip it.
2. Put **QuickTeleport.asi** in your mods folder, next to **Kerosene.asi**. Usually that is `%LOCALAPPDATA%\VODKA\mods` (press Windows + R and paste it in).
3. Restart the game.

You'll find it in the Kerosene menu under **Addons > Quick Teleport**. To uninstall, close the game and delete **QuickTeleport.asi**.

## Good to know
- Works on foot and in a car. Your car comes with you when you're driving.
- **Repair On Teleport** fixes the car each time you go back. It's on by default, and you can turn it off on the addon's page.
- It keeps one spot at a time, and remembers it after you close the game.
- "No teleport point yet" means you haven't saved a spot.

## Build it yourself
`KEROSENE=/path/to/Kerosene ./build.sh` (uses Zig's compiler: `pip install ziglang`)

## Credits
- [Kerosene](https://github.com/ACDevkit/Kerosene) by ACDevkit and contributors, MIT
- [ViceHook](https://github.com/0x000NULL/vicehook) by 0x000NULL, MIT

My other addons: [Car Copy](https://github.com/shapowed/GTA-6-Car-Copy) and [Clutch No Gun](https://github.com/shapowed/GTA-6-kerosene-clutch-weapon-fix). Licence: [MIT](LICENSE).

<sub>The picture is a photo from the game, not of the addon itself. It shows my [BMW M2 mod](https://github.com/shapowed/GTA-6-BMW-M2); car model by [Ddiaz Design](https://sketchfab.com/ddiaz-design), CC BY-NC-SA 4.0.</sub>
