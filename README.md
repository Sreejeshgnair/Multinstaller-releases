# Multinstaller Releases

Release distribution for [Multinstaller](https://github.com/Sreejeshgnair/Multinstaller), a macOS app for batch-installing packages and audio plugins.


**Batch-install macOS packages and audio plugins.** Point it at a folder, review everything it found, tick what you want, and install the lot with a single password prompt.

<p align="center"><img src="screenshot.png" alt="Multinstaller main window" width="700"></p>

Built for setting up a new Mac or re-installing a studio full of plug-ins. No more clicking through twenty installers one at a time.

---

## Download & Install

1. Grab **`Multinstaller-x.x-universal.dmg`** 
2. Open the DMG and drag **Multinstaller** into **Applications**.
3. Launch it. The app is signed and notarized by Apple, so it opens without security warnings.

**Requirements:** macOS 13 (Ventura) or later. One build runs natively on Apple Silicon and Intel.

## How to Use

1. **Choose a folder.** Click **Browse**, or drag a folder (or loose installers) onto the window. The scan is instant: DMGs and ZIPs are listed as tiles and only opened when you install them, so browsing never waits on a big archive. It lists:
   - `.pkg` / `.mpkg` installer packages
   - `.component` / `.vst3` / `.vst` / `.aaxplugin` / `.clap` plugin bundles, copied to the matching system Plug-Ins folder
   - anything nested in subfolders, or inside those DMGs and ZIPs, including a **DMG inside a ZIP** (common for large sample libraries)
   - a vendor's own installer app (e.g. Audio Ease Altiverb/Speakerphone). These can't be automated, so they appear as a blue **APP** tile. Click it to launch the vendor installer and finish there.
2. **Pick what to install.** Every item appears as a tile with its type badge and size. Click a tile to include or exclude it; use **Select all** / **Deselect all** for a big folder. The filter pills (All / Done / Queued / Errors / Selected) narrow the view as you go.
3. **(Optional) Narrow the formats.** The **Formats** checkboxes limit what gets installed. They skip plugin bundles of unwanted types, and for packages that offer per-format choices (many pro-audio installers do) they deselect the formats you didn't ask for. A package with no format choices installs in full, and the Log says so.
4. **Install All**, or **Install Selected** to run only the ticked tiles.
5. **Enter your administrator password once.** If you selected a DMG/ZIP, it's extracted and mounted first (you'll see "Opening archives…"), then everything installs in one batch. The whole batch runs in a single privileged session, so macOS asks exactly once no matter how many packages you install, including overnight runs.
6. **Watch it go.** Tiles show a spinner while installing and a check when done; the counter tracks `done / total` with a percentage and rough ETA. **Pause** holds between items and **Cancel** stops cleanly after the current one.
7. **Open the Log** (top right) for the detail: what was mounted, which formats were narrowed, and the installer's own output for anything that failed.

## FAQ & Troubleshooting

**Does it really only ask for the password once?**
Yes, once per batch, however long the batch runs. The whole run happens inside one authorization, so a package that takes an hour won't trigger a second prompt.

**It skipped something in the folder.**
Uninstaller packages (anything named `*uninstall*` / `*deinstall*`) are skipped on purpose, since vendor media often ships one next to the real installer. Plugin formats you unticked are skipped too. Both are reported in the Log.

**A tile went red.**
Open the Log. It carries the exact error from the macOS installer for that package. The batch continues past a failure; one bad package doesn't stop the rest.

**A DMG has a license agreement.**
It's accepted automatically so the scan doesn't stall. By using Multinstaller on such an image you're agreeing to that license.

**Where did my installers go? Did it move them?**
No. Your files are never modified or moved. Packages are staged as temporary copies/hard-links and cleaned up afterwards, and mounted images are unmounted when you quit.

## How It Works

Scanning is shallow and instant. DMGs and ZIPs show up as tiles without being opened - a selected archive only gets mounted or extracted at install time (via hdiutil, with license prompts auto-accepted), so even a folder holding a 4 GB plugin library browses immediately. Mounts are released on quit.

Install builds one shell script for the whole batch and runs it as root through a single osascript … with administrator privileges call. That's why there's only one prompt: system.privilege.admin is shared=false, so the admin credential is only reusable inside one authorization session. A process per package would mean re-prompting every time.

That script writes progress markers to a file the app tails, which drives the per-tile states live without a second prompt, and it checks flag files between items so Pause and Cancel work mid-batch.

Paths meet a shell exactly once, inside that generated script, quoted with POSIX single-quote escaping - so a hostile filename can't inject commands into a root shell.

Plugin bundles are copied with ditto and have quarantine stripped so the host DAW will load them.

Nested archives are handled recursively (a DMG inside a ZIP gets mounted and scanned). A package delivered only as a custom vendor installer app is detected and surfaced for a one-click hand-off instead of silently producing nothing - no per-vendor scripting required.

No password is ever typed into the app, stored, or passed to a shell. Authorization is handled entirely by macOS.
