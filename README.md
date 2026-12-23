<img src="assets/DroidDesk.png" width="84" alt="DroidDesk icon">

# DroidDesk

**Android device manager for Windows and macOS** · v1.3.0-beta.2 · Python 3.10+

Manage apps, transfer files, mirror your screen, and diagnose Android phones and automotive head units from your desktop. Connect over USB or Wi-Fi, or explore all ten sections in demo mode without a device.

[Quick start](#quick-start) · [Wi-Fi discovery](#wi-fi-discovery) · [Features](#features) · [Troubleshooting](#troubleshooting) · [Development](#development)

> [!IMPORTANT]
> This is a beta release. Automated tests use simulated devices. Visual checks, Windows testing, and validation on physical Android devices are still in progress. Back up important data before changing installed packages.

## Quick start

Download the repository using **Code → Download ZIP** and extract the entire archive. Run the commands below from the project directory. On Windows, use Command Prompt.

If you already have Python 3.10 or newer with Tk, try the English demo first. It requires neither ADB nor a connected device.

| Task | macOS | Windows |
|---|---|---|
| Try the demo | `python3 DroidDesk.py --demo --lang=en` | `py -3 DroidDesk.py --demo --lang=en` |
| Install missing tools | `./Install.command` | `Install.bat` |
| Start in English | `./Start.command --lang=en` | `Start.bat --lang=en` |
| Start with saved preferences | `./Start.command` | `Start.bat` |

The setup scripts check for missing tools and ask before installing them through [Homebrew](https://brew.sh/) or [WinGet](https://learn.microsoft.com/windows/package-manager/winget/). Downloads require internet access. DroidDesk uses the Python standard library and Tk. No pip packages are required to run it.

### Connect over USB

1. Enable **USB debugging** in Android Developer options.
2. Connect the device using a USB data cable. Unlock it and approve the debugging request only if you trust the computer.
3. Click **Refresh**, select the serial number, and check the model and Android version in **Overview**.
4. Open **Screen**. Choose **ADB viewer** for periodic screenshots or **Start scrcpy** for live video. Enable **Control** before starting scrcpy if you want to use your mouse and keyboard.

### Wi-Fi discovery

On Android 11 or newer, connect the phone and computer to the same trusted Wi-Fi network.

1. On Android, open **Developer options → Wireless debugging → Pair device with pairing code**.
2. Click **Wi-Fi** in DroidDesk. While the window is open, DroidDesk refreshes the list of ADB services advertised through mDNS every four seconds.
3. Select the **Pairing** entry whose address matches the phone. Confirm the address and enter the six-digit code.
4. If ADB has not already connected, reopen **Wi-Fi** and select the **Connection** entry. Check its address against the main Wireless debugging screen.

Pairing and connection usually use different ports. If the network blocks mDNS, enter the IPv4 address and port manually. Turn off wireless debugging when you finish.

## Features

| Section | What you can do |
|---|---|
| Overview | Check the device model, Android version, build, security patch, and battery readings. Export a text report. |
| Apps | Install standalone or split APKs, export APK files, and uninstall third-party apps. |
| System apps | Disable or enable packages, remove them from the active Android profile, and restore them where supported. |
| Files | Browse shared storage, transfer files, and back up or restore folders with SHA-256 checks. |
| Screen | Save PNG screenshots, view periodic captures over ADB, or mirror and control the device through scrcpy. |
| Monitor | Track CPU load, RAM usage, and battery temperature. Export the latest 60 samples to CSV. |
| Error log | Review recent Logcat errors, filter entries, and save the log. |
| Auto Edition | Inspect head unit hardware, display settings, Android Automotive features, and MCU version when available. |
| Firmware | Inspect local images and OTA metadata, compare SHA-256 hashes, and detect Fastboot devices. |
| Odin Mode | Request Download Mode on supported Samsung devices, check USB detection, and group firmware components by filename. |

### Before changing a device

- **Apps:** Uninstalling a third-party app affects all users and deletes its local data. APK exports do not include private app data.
- **System apps:** Disable a package first and check the device before removing it from the active profile. Disabling essential services can prevent startup or break ADB access. Restoration depends on the firmware.
- **Backups:** Folder backups are unencrypted and cover accessible files only. Keep `DroidDesk.json` and the accompanying `.bin` files together. Restoration writes to a new folder.
- **Firmware:** DroidDesk does not flash partitions or unlock bootloaders. Matching a device code or checksum does not establish firmware compatibility. Entering Samsung Download Mode restarts the device.
- **Head units:** Work only while parked. Auto Edition reads Android properties and does not access the CAN bus or control the vehicle.

## Compatibility and tools

Most device operations require an authorized [ADB connection](https://developer.android.com/tools/adb). Available functions depend on the manufacturer, installed firmware, and device management policies.

| Tool | Purpose |
|---|---|
| [Android SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools) | ADB communication and Fastboot detection |
| [scrcpy](https://github.com/Genymobile/scrcpy) | Optional live mirroring and remote input |
| [Heimdall](https://github.com/Benjamin-Dobell/Heimdall) | Optional Samsung USB detection, installed separately |
| [OEM USB drivers](https://developer.android.com/studio/run/oem-usb) | May be required on Windows |

## Languages

Choose a language in the top bar and restart DroidDesk. The preference is stored in `~/.droiddesk/language`. Russian is the default. Use a command-line flag to override the preference for one session.

| Русский | English | Español | 简体中文 |
|---|---|---|---|
| `--lang=ru` | `--lang=en` | `--lang=es` | `--lang=zh` |

Messages from Android and external tools may appear in a different language.

## Troubleshooting

| Symptom | What to check |
|---|---|
| No devices listed | Run `adb devices`. Check the data cable, USB debugging, and Windows driver. |
| Device is unauthorized | Unlock the device and review the debugging prompt. |
| Device is offline | Reconnect the cable and press **F5** to refresh. |
| Wi-Fi list is empty | Confirm that wireless debugging is enabled. Try manual entry if the network filters multicast traffic. |
| No live video | Run `scrcpy --version` and try **ADB viewer**. Protected content may appear black. |
| macOS reports a permission error on startup | Run `chmod +x Install.command Start.command` in the project directory. |

## Development

Run the unit tests, built-in checks, and GUI smoke test from the repository root. The last command requires a graphical session. On Windows, replace `python3` with `py -3`.

```sh
python3 -m unittest -v
python3 DroidDesk.py --test
python3 -m scripts.check_gui --demo --lang=en
```

Use `Build-Windows.bat` to build a Windows executable or `./scripts/build-mac.command` to package the macOS launcher. The macOS launcher requires a local Python installation with Tk.

The following project documents are currently in Russian: [User guide](docs/GUIDE.md) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md).

Before sharing a bug report, remove serial numbers, IP addresses, pairing codes, personal files, and other sensitive data. Include your OS, Android version, connection method, and steps to reproduce the issue.

## License

No distribution license has been selected for DroidDesk. Third-party tools retain their own licenses. DroidDesk is an independent project.
