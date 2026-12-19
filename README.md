# Quick Teleport

Save a spot, then teleport back to it with one button: your car and all, stopped, facing the same way. Made for
drift runs, stunts and testing: finish the run, press the button, you're back at the start.

## How to use

| | Controller | Keyboard |
|---|---|---|
| Save Point Here | hold **L1 + D-pad up** | pick one in Settings |
| Teleport to Point | hold **R1 + D-pad up** | pick one in Settings |

Set or change them in **Settings > Hotkeys > Addon Hotkeys**. The page **Addons > Quick Teleport** has both actions,
**Repair On Teleport** (fixes the car each time) and where the point is. The point is kept between sessions.

If you drive with a manual transmission mod in manual, a teleport also puts you back in 1st for the launch.

Made and tested on GTA VI 1.0.2.1 with Kerosene 0.13.5 under VODKA.

## Install

From the game: **Main Menu > Workshop > Addons**. By hand: download the zip from
[Releases](../../releases), put the `.asi` next to `Kerosene.asi` (usually `VODKA\mods\`) and reload plugins or restart.
Needs Kerosene 0.13.5 or later (larp family / VODKA).

## Build

```sh
pip install ziglang
git clone https://github.com/ACDevkit/Kerosene ../Kerosene
./build.sh
```

MIT licensed. Uses Kerosene's addon API and the ViceHook SDK (both MIT).
