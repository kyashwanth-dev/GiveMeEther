# GiveMeEther v2

**Share your PC's internet with an Android phone over a USB cable.**

GiveMeEther is a Windows-first desktop app that uses Android reverse tethering to route the phone's traffic through the PC. It works with Ethernet, Wi-Fi, or another internet connection on the PC and does not require:

- A rooted Android phone
- A Wi-Fi adapter
- A system-wide PC installation
- Administrator rights

This repository documents and contains **direct v2**, not a v1 upgrade path.

## Download

Download the standalone Windows executable from the latest release:

- [`GiveMeEther.exe`](https://github.com/kyashwanth-dev/GiveMeEther/releases/latest/download/GiveMeEther.exe)
- [Release v2.0.0](https://github.com/kyashwanth-dev/GiveMeEther/releases/latest)

The release package contains one unsigned Windows executable. No Python or separate installer is required.

**SHA-256:** `9d2456726101e7910b3ce46ad1ac1d0829525a3bc067bdf2a78acb8c`

> Windows SmartScreen or antivirus software may warn about the unsigned executable. You can use **More info > Run anyway** or verify the checksum above.

## Quick start

1. On the Android phone, open **Settings > About phone** and tap **Build number** seven times.
2. Open **Developer options** and enable **USB debugging**.
3. Connect the phone to the PC with a USB data cable.
4. Run `GiveMeEther.exe` and press **Start**.
5. Tap **Allow** on the USB debugging prompt.
6. Tap **OK** on the Gnirehtet VPN prompt when it appears.

The phone should then receive internet through the PC over the USB cable.

On first use, the app downloads Google's ADB platform-tools and Gnirehtet to `~/.usb-share`. It uses this private folder and does not install tools system-wide. The PC therefore needs internet access during the first setup.

## Features

### V2 application

- Tkinter desktop window
- Connected-phone status table
- Start and Stop controls
- Share or stop individual selected phones
- Automatic sharing when an authorized phone is plugged in
- Automatic reconnect after unplugging and replugging
- Live download and upload speed for each phone
- Downloaded and uploaded data totals per phone
- Support for multiple connected phones through one relay
- First-run setup guide
- USB and cable health tips
- Manufacturer-specific hints for common Android permission settings
- Plain-language status and error messages

### How it works

1. Gnirehtet creates a local VPN on the Android phone.
2. ADB transports the VPN traffic over USB.
3. A relay running on the PC forwards traffic through the PC's active internet connection.

Gnirehtet is a local reverse-tethering VPN: it captures phone traffic and sends it to your own PC over the USB cable.

## Controls

| Control | Purpose |
|---|---|
| **Start** | Prepare ADB/Gnirehtet, start the relay, and scan for phones |
| **Stop** | Stop sharing and stop the relay |
| **Share selected** | Start sharing for the selected authorized phone |
| **Stop selected** | Stop sharing for the selected phone |
| **Setup guide** | Reopen the in-app setup instructions |
| **Auto-share phones when plugged in** | Automatically share newly detected authorized phones |

Live values are sampled every two seconds from the phone's tunnel interface.

## Brand-specific Android settings

Some Android manufacturers add extra restrictions to USB debugging.

| Manufacturer | Setting to enable |
|---|---|
| Xiaomi, Redmi, POCO | **USB debugging (Security settings)** and **Install via USB** |
| Oppo, Realme, Vivo, iQOO | **Disable permission monitoring** |
| Samsung, Pixel, Motorola, and others | Usually no extra setting |

If sharing fails with `returned with value 255`, apply the matching setting, unlock the phone, turn off any other active VPN, unplug the cable, and try again.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Unauthorized" or "Tap ALLOW" | Unlock the phone and allow the USB debugging prompt. Enable "Always allow" if offered. |
| Phone stays offline | Unlock the phone, replug the cable, and disable any other active VPN app. |
| Sharing fails with value `255` | Enable the brand-specific Developer option listed above, then replug. |
| Phone is not detected | Try a known USB data cable, another USB port, or a rear USB port on a desktop PC. |
| Charging icon flickers or sharing drops repeatedly | Use a short, undamaged cable and a powered USB 3.0 or rear port. |
| Windows reports SmartScreen or antivirus warnings | This release is unsigned. Verify the SHA-256 checksum or use the normal Windows warning override. |

## Run from source

V2 source currently uses Python 3.8+, Tkinter, and the standard library for the GUI.

```powershell
python givemeether.py
```

The GUI is implemented in `givemeether.py` and expects a local `usb_share` module for ADB/Gnirehtet downloading and relay commands. That module is not included in the current source tree, so source execution may require the implementation to be restored or added before it will run. The downloadable Windows executable is the complete release artifact.

## Build the Windows executable

The release workflow is manually packaged rather than an existing source build script:

```powershell
python -m pip install pyinstaller
python -m PyInstaller --noconfirm --clean --onefile --noconsole --name GiveMeEther givemeether.py
```

The executable is written to `dist\GiveMeEther.exe`.

Do not name the script `usb.py`; it can conflict with the `pyusb` package during packaging.

## Tested status

According to release v2.0.0:

- Core sharing is tested on Windows.
- Auto-share, reconnect behavior, multi-phone support, live statistics, and the standalone executable need broader real-device testing.
- Linux and macOS are untested.
- Android TV and iOS modes are not included in this v2 release.

## Known limitations

- Android phones are supported; iOS is not supported without jailbreaking.
- USB debugging must be enabled once on the phone.
- Internet access is required on the PC for the first-run download of ADB and Gnirehtet.
- Reverse tethering may be slower than native USB tethering.
- Speeds are sampled every two seconds, not measured continuously.
- The executable is unsigned.

## Credits

Built around [Gnirehtet](https://github.com/Genymobile/gnirehtet) by Genymobile and Google's [ADB platform-tools](https://developer.android.com/tools/releases/platform-tools).

Gnirehtet is Apache-2.0 licensed. This project is independent and is not affiliated with Genymobile or Google.

## License

Apache-2.0
