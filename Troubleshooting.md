*If you're having the trouble the first thing to try is upgrading MMapper to the [latest version](https://mume.github.io/MMapper/).*

## Commands
You can type `_help` to see more MMapper features when connected.

## Windows
Ensure you have the latest runtime installed: https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist

Install the OpenGL Compatibility Pack: https://apps.microsoft.com/detail/9nqpsl29bfff?hl=en-US&gl=US

## Mac
If you're on an older Mac that is not able to upgrade to macOS Sierra 10.12 you should try using MMapper 2.3.6:
https://github.com/MUME/MMapper/releases/tag/v2.3.6

## Linux

### Wayland
If you're running on Wayland you might need to fallback to X11: `QT_QPA_PLATFORM=xcb mmapper`

### Dark Mode
If you're having trouble with dark mode on Gnome try: https://forum.qubes-os.org/t/dark-theme-for-qt-apps-in-debian/34979

### High-DPI

If the world looks too big try to a Round rounding policy: `QT_SCALE_FACTOR_ROUNDING_POLICY=Round mmapper`

### Raspberry Pi
Make sure you have run `raspi-config` > Advanced Options > GL Driver and select the `GL (Fake KMS)` driver.

### Remote Editing with VS Code in MMapper

To enable remote editing with VS Code, use a similar command(use `which code` to find out the path):

```bash
/usr/local/bin/code -w
```
<img width="669" height="486" alt="image" src="https://github.com/user-attachments/assets/40014ba2-02b5-41d4-9f5f-67e84b14c23c" />

**Notes:**

* The `-w` flag makes MMapper wait until you close VS Code.
* You must **save** and **exit VS Code completely** for the changes to be applied in MUME.
* For VSCode syntax highlighting uncompress the .zip to `/Users/XXX/.vscode/extensions/mume.mudlle-1.0.0`
[mume.mudlle-1.0.0.zip](https://github.com/user-attachments/files/23262276/mume.mudlle-1.0.0.zip)

