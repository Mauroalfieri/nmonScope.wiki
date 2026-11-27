# Installation

Ready-made builds are attached to every [release](https://github.com/Mauroalfieri/nmonScope/releases).

| System | File | How to install |
| --- | --- | --- |
| macOS 11 or later, Apple Silicon and Intel | `nmonScope-macos-universal.dmg` | Open the disk image and drag **nmonScope** to Applications. A `.zip` with the same app is also available. |
| Windows 10/11, 64-bit | `nmonScope-windows-x86_64.zip` | Unzip to a folder of your choice and double-click `nmonScope.exe`. Keep the `lang` folder next to the `.exe`. |
| Linux x86_64 | `nmonScope-linux-x86_64.tar.gz` | `tar xzf nmonScope-linux-x86_64.tar.gz && ./nmonScope` |

On Linux the archive also contains `nmonScope.png` and `nmonScope.desktop`. To add nmonScope to the applications
menu with its icon:

```bash
mkdir -p ~/.local/bin ~/.local/share/applications ~/.local/share/icons/hicolor/256x256/apps
cp nmonScope ~/.local/bin/ && cp -R lang ~/.local/bin/
cp nmonScope.png ~/.local/share/icons/hicolor/256x256/apps/
cp nmonScope.desktop ~/.local/share/applications/
```

nmonScope runs on your workstation, not on the servers: copy the `.nmon` files from the servers to your machine (or
open them from a shared folder).

## First start

- **macOS**: the app is not signed with an Apple developer certificate. The first time, right-click the app and
  choose **Open**, or allow it in System Settings → Privacy & Security.
- **Windows**: SmartScreen may warn about an unknown publisher; choose **More info → Run anyway**.
- **Linux**: a desktop session (X11 or Wayland) with OpenGL is required. File dialogs use the XDG desktop portal,
  available on all mainstream desktops.

## Requirements

- Memory grows with the amount of data: in our tests about 1,800 daily files (5-minute samples with process data)
  used about 6 GB; a few hundred files need much less.
- Any recent CPU; parsing uses all cores.

## Updating

Download the new release and replace the old app or executable. Your language choice is kept (see
[Languages](Languages)).
