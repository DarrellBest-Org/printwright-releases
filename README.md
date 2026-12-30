# Printwright releases

Installers for Printwright, a desktop 3D-printing workbench. This repository holds only releases; the source isn't here.

Download the newest version from the [latest release](https://github.com/DarrellBest-Org/printwright-releases/releases/latest). Before running an installer, compare its SHA-256 hash with the release's `SHA256SUMS.txt` (on macOS use `shasum -a 256 <file>`, on Linux use `sha256sum <file>`, and in Windows PowerShell use `Get-FileHash -Algorithm SHA256 <file>`).

## Which file do I need?

| System | Download |
| --- | --- |
| Mac with Apple silicon (M1 and later) | `Printwright-<version>-mac-arm64.dmg` |
| Mac with an Intel processor | `Printwright-<version>-mac-x64.dmg` |
| Windows 10 or 11 (x86-64) | `Printwright-<version>-win-x64.exe` |
| Linux (x86-64), recommended per-user installation | `Printwright-<version>-linux-x86_64-setup.run` |
| Linux (x86-64), standalone alternative | `Printwright-<version>-linux-x86_64.AppImage` |

The macOS `.zip` files, `latest.json` and `latest.json.sig` are for the built-in updater; you do not need to download them manually.

## Installing

- **macOS:** open the DMG and drag Printwright to Applications. Some releases are not notarized. If Gatekeeper blocks the first launch, verify that the file came from the official release and its hash matches before deciding whether to allow it under System Settings → Privacy & Security → **Open Anyway**.
- **Windows:** run the verified installer. If Windows SmartScreen warns, confirm its origin and checksum before deciding whether to choose **More info** → **Run anyway**.
- **Linux, recommended:** make the downloaded setup file executable with `chmod +x Printwright-*-linux-x86_64-setup.run`, then run `./Printwright-*-linux-x86_64-setup.run` from the download directory. Use the exact filename if several versions are present. It installs per user, adds an application-menu entry and provides an uninstall script; no administrator privileges are needed.
- **Linux, standalone:** alternatively, make the downloaded AppImage executable with `chmod +x Printwright-*-linux-x86_64.AppImage` and run it from its location. If you want automatic updates, keep the AppImage in a writable location.

## Updates

Printwright checks this repository's releases, downloads available updates in the background and installs them when you choose to restart. The updater verifies the signed manifest against its pinned Printwright release key and checks the downloaded file's size and SHA-512 before installation. This is separate from macOS notarization and Windows code signing.

To stop automatic update requests, turn off **Keep Printwright up to date** in Settings.

Report bugs at [printwright-issues](https://github.com/DarrellBest-Org/printwright-issues/issues), or from inside the app.
