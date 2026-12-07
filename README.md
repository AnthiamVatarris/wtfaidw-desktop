# wtfaidw desktop

A Windows app for reviewing FFXIV raid pulls. Open a duty-recorder replay (`.dat`) and play each pull back on an arena map: where everyone stood, who died, what hit them last, and what the boss was casting.

This repo only holds the installers. Download them from [Releases](../../releases).

## Install

1. Download `wtfaidw-setup-<version>.exe` from the latest release.
2. Run it. It installs for your Windows user only, so it doesn't need admin rights.
3. Windows may say **"Windows protected your PC"** because the installer isn't signed. Click **More info**, then **Run anyway**.

To check the download, compare its SHA-256 with `SHA256SUMS.txt` in the release. In PowerShell:

```
Get-FileHash .\wtfaidw-setup-<version>.exe
```

## Using it

- Open a replay with **Open replay…**, or drop the `.dat` onto the window. Replays are in `Documents\My Games\FINAL FANTASY XIV - A Realm Reborn\FFXIV_CHR...\replay`.
- Pick a pull. Click a death to watch the 10 seconds before it.
- **Space** plays and pauses. The arrow keys step 5 seconds.

Everything stays on your PC. The app only goes online to check this page for a newer version.

## Requirements

Windows 10 or 11 (64-bit). Fights supported so far: Futures Rewritten (Ultimate). Replays must come from the game version the app knows. A replay from a newer patch gets a message saying so.

## Feedback

Open an issue here.
