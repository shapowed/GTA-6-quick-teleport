# Quick Teleport

Save a spot, then teleport back to it with one button: your car and all, stopped, facing the same way. Made for
drift runs, stunts and testing: finish the run, press the button, you're back at the start.

**New to mods? Jump to the [installation guide](#installation-guide-step-by-step).**

## How to use

| | Controller | Keyboard |
|---|---|---|
| Save Point Here | hold **L1 + D-pad up** | pick one in Settings |
| Teleport to Point | hold **R1 + D-pad up** | pick one in Settings |

Set or change them in **Settings > Hotkeys > Addon Hotkeys**. The page **Addons > Quick Teleport** has both actions,
**Repair On Teleport** (fixes the car each time) and where the point is. The point is kept between sessions.

If you drive with a manual transmission mod in manual, a teleport also puts you back in 1st for the launch.

Made and tested on GTA VI 1.0.2.1 with Kerosene 0.13.5 under VODKA.

## Installation guide (step by step)

Takes about 2 minutes. You don't need to know anything about code. Follow the steps in order and don't skip any.

### Before you start: what you need

You need **all three** of these already working. Quick Teleport is an add-on *for* them; it won't do anything without them.

1. **GTA VI on PC, running through VODKA.**
2. **Kerosene, version 0.13.5 or newer.** It's the mod menu Quick Teleport plugs into. If you can open the Kerosene menu in
   game (**F4** on the keyboard, or **R1 + D-pad left** on a controller), you have it.
3. **ViceHook.** It comes with Kerosene, so if Kerosene works you already have it.

> Not sure which Kerosene version you have? Open the Kerosene menu, go to **Settings**, and look for the version
> number. If it's older than 0.13.5, update Kerosene first by running `update.bat` in your `mods\Kerosene` folder.

---

### Option A: the easy way (from inside the game)

Use this if Quick Teleport shows up in Kerosene's Workshop.

1. Start the game and load into your save.
2. Open the Kerosene menu (**F4**, or **R1 + D-pad left** on a controller).
3. Go to **Main Menu > Workshop > Addons**.
4. Find **Quick Teleport** in the list and open it.
5. Press **Install**.
6. Press **Reload Plugins Now** when it shows up, or just restart the game.

Done. Skip to **[Check that it worked](#check-that-it-worked)**.

If you can't find Quick Teleport in the Workshop, use Option B.

---

### Option B: by hand (always works)

#### Step 1: Download the file

1. Go to the **[Releases page](../../releases)** of this page (or click **Releases** on the right side of the repo page).
2. Under the newest release, click **Assets** if it's folded up.
3. Click **`QuickTeleport-1.0.0.zip`** to download it.
   - **Don't** download "Source code (zip)". That's the code, not the mod.

#### Step 2: Unzip it

1. Open your **Downloads** folder.
2. **Right-click** `QuickTeleport-1.0.0.zip` and choose **Extract All...**, then **Extract**.
3. A new folder opens. Inside is one file: **`QuickTeleport.asi`**.
   - Windows might show it as just **`QuickTeleport`** with the type "ASI File". That's the same file, and it's fine.

> **Don't** try to use the file while it's still inside the zip. It has to be extracted first.

#### Step 3: Find your mods folder

This is the folder where **`Kerosene.asi`** is (it's the `mods` folder right next to `vodka.exe`). On most setups that's:

```
C:\Users\YOUR-NAME\AppData\Local\VODKA\mods
```

The fastest way to get there:

1. Press the **Windows key + R** on your keyboard. A small "Run" box opens.
2. Paste this in and press **Enter**:
   ```
   %LOCALAPPDATA%\VODKA\mods
   ```
3. A folder opens. **Look for `Kerosene.asi` in it.** If you see it, you're in the right place.

> **Can't find `Kerosene.asi` there?** Your VODKA is installed somewhere else. Search your PC for `Kerosene.asi`
> (Start menu search, or File Explorer's search box in your C: drive). The folder it's in is your mods folder.

#### Step 4: Put the file in

1. **Copy** `QuickTeleport.asi` from the unzipped folder (right-click > Copy).
2. **Paste** it into the mods folder from Step 3, **right next to `Kerosene.asi`**.

That's the whole install. Your mods folder should now have both files side by side:

```
mods
├── Kerosene.asi
├── QuickTeleport.asi     <- the one you just added
└── ... (your other mods)
```

**Common mistakes. Don't do these:**

- Don't put it in the **`plugins`** folder. That one is for VODKA's own plugins, not Kerosene addons.
- Don't put it inside the **`Kerosene`** folder. It goes **next to** `Kerosene.asi`, not inside the folder with the same name.
- Don't put it in a new folder of its own inside `mods`.
- Don't rename it.
- Don't keep two copies (say, an old one and a new one). Delete the old one first.

#### Step 5: Load it

- **If the game is closed:** just start it.
- **If the game is already running:** press **Insert** on your keyboard. That's ViceHook's "reload plugins" key, and
  it loads the new mod without a restart. (If you moved that key in Kerosene's Settings > Hotkeys, press your key.)

---

### Check that it worked

1. Open the Kerosene menu (**F4**, or **R1 + D-pad left**).
2. Go to **Addons**. You should see **Quick Teleport** there.
3. Try it:
   - **Hold L1 + D-pad up** on a controller. You should see **"Teleport point saved here"**.
   - Walk or drive somewhere else, then **hold R1 + D-pad up**. You should jump back to that spot.
   - Want keyboard keys too? Set them in **Settings > Hotkeys > Addon Hotkeys** (try **U** and **Y**, which the game doesn't use).

If that works, you're done. Have fun.

---

### It's not showing up / not working

Go through these in order:

1. **Is the file in the right place?** It has to be right next to `Kerosene.asi` (Step 3 and 4). This is the cause
   90% of the time.
2. **Did you extract it?** The mods folder needs `QuickTeleport.asi`, not `QuickTeleport-1.0.0.zip`.
3. **Did you reload or restart?** The game only notices new mods when it starts or when you reload plugins (Step 5).
4. **Is Kerosene new enough?** It needs 0.13.5 or newer.
5. **Is it switched on?** In the Kerosene menu: **Settings > Advanced > Addon Settings**. Find Quick Teleport and check its
   **Status**. It should say **Active**. If it says **Off**, switch it on. If it says anything else, the line under
   it says why.
6. **Did Windows or your antivirus remove it?** Some antivirus programs don't like `.asi` files because they're mod
   files that load into a game. Check your antivirus's quarantine, and restore the file if it's there.
7. **Still stuck?** Open the file **`ViceHook.log`** in your mods folder (it opens in Notepad) and search for
   **QuickTeleport.asi**. If it says `plugin QuickTeleport.asi loaded`, the game sees it. Then open an
   [issue on this page](../../issues) and paste the lines around it.

---

### Updating

- **Workshop:** it tells you when there's an update. Press **Update to ...** on its page.
- **By hand:** download the new zip from [Releases](../../releases), extract it, and paste the new `QuickTeleport.asi` over
  the old one in your mods folder. Choose **Replace** when Windows asks. Then reload or restart.

Your settings are kept.

### Uninstalling

- **Workshop:** open its page and press **Remove**.
- **By hand:** delete `QuickTeleport.asi` from your mods folder, then reload or restart.

## Build

```sh
pip install ziglang
git clone https://github.com/ACDevkit/Kerosene ../Kerosene
./build.sh
```

MIT licensed. Uses Kerosene's addon API and the ViceHook SDK (both MIT).
