<img src="icon.png" width="96" height="96" alt="">

# SweepMac

Shows what fills your Mac’s disk and clears the clutter: caches, build leftovers, forgotten AI models.

**[Download SweepMac.dmg](https://github.com/moondigitalpro/sweepmac/releases/latest/download/SweepMac.dmg)**
<br>macOS 14 or later, Apple silicon and Intel

[На русском](README.ru.md)

![SweepMac: the disk as a ring of coloured segments](screenshot.webp)

## What it does

- **Space Lens** draws a folder or a whole drive as a ring. Click a segment to go deeper, and move what you no longer need to the Trash.
- **System Junk** finds caches of browsers and other apps, logs, mail attachments and old iPhone backups.
- **Developer Junk** finds what Xcode, Homebrew, npm, pip, Cargo, Gradle and Docker leave behind.
- **Projects & AI** finds `node_modules`, `target`, `.venv` and other build folders in projects you have not touched for a while, and downloaded models from Hugging Face, LM Studio, PyTorch and Whisper.
- **Erase Free Space** overwrites the free space on a drive, so that files deleted earlier are harder to recover. On an SSD this is not a full guarantee.

## How it treats your files

- Files go to the Trash, unless you choose permanent deletion yourself.
- You see the full list before anything is removed.
- Dry Run goes through the whole clean‑up and changes nothing on the disk.
- Cleaning caches never touches Documents, Desktop, Downloads and Pictures. Something from there goes to the Trash only if you pick it yourself in Space Lens or Projects & AI.
- Keychains and SSH keys cannot be removed with SweepMac at all.

## Installing

1. Open the DMG and drag SweepMac to Applications.
2. Open SweepMac. macOS will block it the first time, because the app is not signed with an Apple developer certificate.
3. Close that message, open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to SweepMac. This is needed once per version.

Full Disk Access is optional. Without it SweepMac cannot see Safari’s cache, mail attachments and the Trash.

## Questions

[hello@moondigital.pro](mailto:hello@moondigital.pro)

[Moon Digital Limited, Hong Kong](https://moondigital.pro/work/sweepmac/)
