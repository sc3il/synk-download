# Synk installers

Synk is a panel for After Effects and Premiere Pro that does the sound design for your edits and motion graphics.
Get a plan at [8bitbrain.store/products/synk](https://8bitbrain.store/products/synk).

## Download

| Your computer | Installer |
|---|---|
| Windows 10 or 11 | [Synk-win.zxp](https://github.com/sc3il/synk-download/releases/latest/download/Synk-win.zxp) |
| Mac with Apple silicon (M1 or newer) | [Synk-mac.zxp](https://github.com/sc3il/synk-download/releases/latest/download/Synk-mac.zxp) |

Each file is about 210 MB and works in both After Effects 2022+ and Premiere Pro 2022+.
Intel Macs are not supported. Older versions are on the [Releases](https://github.com/sc3il/synk-download/releases) page.

## Install (about 5 minutes)

1. Close After Effects and Premiere Pro.
2. Install **ZXP/UXP Installer** from aescripts.com if you don't have it (free, Windows and Mac).
   On a Mac use its latest version: if it offers an update when it opens, take it.
3. Drag the `.zxp` for your computer onto its window and wait for "Installation successful".
   On a Mac it may ask for your password: it installs for all users of the Mac.
   If it says "No application compatible with Synk was found", press **Install**: Synk works in the newest After Effects and Premiere Pro.

Without an installer program:
- **Windows:** rename the file to `.zip`, unpack it, and put the unpacked folder at
  `C:\Users\<you>\AppData\Roaming\Adobe\CEP\extensions\com.sfxauto.panel`
  (so that `com.sfxauto.panel\CSXS\manifest.xml` exists).
- **Mac:** don't double-click the file in Finder (macOS then blocks Synk's Python). Unpack it in Terminal:

  ```
  mkdir -p ~/Library/Application\ Support/Adobe/CEP/extensions/com.sfxauto.panel
  unzip -q ~/Downloads/Synk-mac.zxp -d ~/Library/Application\ Support/Adobe/CEP/extensions/com.sfxauto.panel
  ```

## Sign in

1. Open After Effects (a project with a composition) or Premiere Pro (a project with a sequence).
2. **Window > Extensions > Synk**.
3. Type the email you bought with and press **Continue**.
4. Type the 6-digit code from the email and press **Open Synk**.
5. The first time, Synk unlocks its sound library in a few seconds. Then press **Generate**.

You stay signed in. Without internet Synk keeps working for 3 days after it last saw your plan.

## If something goes wrong

| What you see | What to do |
|---|---|
| Synk asks you to pick a plan, but you already have one | Sign in with the email you bought with, or write to us |
| "That code is not right" / "no longer valid" | Type it again, or ask for a new code |
| "No connection" | Check the internet and try again. A firewall that blocks After Effects or Premiere Pro is fine: Synk goes round it by itself |
| Synk is not in Window > Extensions | The app was open during the install: restart it. Still missing: install again with both apps closed |
| "This Synk is the Windows installer" (or "the Mac installer") | Install the file for your computer (`-win` or `-mac`) |
| Mac: ZXP/UXP Installer says "Installation failed" | Update it to its latest version (it offers the update when it opens), then install again |
| Mac: a window says "python3" was not opened (Synk 0.3.4 or older) | Press **Done**, not Move to Bin, and update Synk. If it was moved to the Bin, install Synk again |
| Mac: "Synk's Python could not start" | Remove Synk and install again with ZXP/UXP Installer, or with the Terminal commands above |

Help: **8bit16brain@gmail.com**
