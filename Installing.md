# Installing MMapper

## Windows
Download and run the file ending in `Windows-x86.exe` from the [releases page](https://github.com/MUME/MMapper/releases).

There is a [visual guide](https://docs.mume.org/wiki/pages/Guide_to_installing_MMapper_on_Windows) that you can follow to set up your client.

## Mac
Download and run the file ending in `Mac-x86_64.dmg` from the [website](https://mume.github.io/MMapper/).

Drag and drop the MMapper folder into the Applications folder.

Right-click the mmapper and run Open twice to get past the security nag.

## Linux
The recommended way to install MMapper on Linux is by using the Flatpak, AppImage, or Snap images. Flatpak is the recommended installation methodology.

### Linux - Flatpak

The easiest way to install MMapper on Linux is by using [Flatpak on Flathub](https://flathub.org/apps/org.mume.MMapper).

### Linux - AppImage
Download the file ending in `.AppImage` from the [website](https://mume.github.io/MMapper/).
```
chmod a+x *.AppImage
./MMapper*.AppImage
```

### Linux - Snap
If that doesn't work, try installing [snapd](https://docs.snapcraft.io/installing-snapd).

You can follow these instructions to install MMapper on your distribution:
 * [Debian](https://snapcraft.io/install/mmapper/debian)
 * [Ubuntu](https://snapcraft.io/install/mmapper/ubuntu)
 * [Fedora](https://snapcraft.io/install/mmapper/fedora)
 * [Arch Linux](https://snapcraft.io/install/mmapper/arch)

## Chrome OS
You need to be running at least Chrome OS 80 for this to work. [Install the Linux app](https://support.google.com/chromebook/answer/9145439?hl=en) and run the following commands:
```
sudo apt-get update
sudo apt-get dist-upgrade
dpkg --print-architecture
```

Download the file ending in `.deb` from the [website](https://mume.github.io/MMapper/) for your architecture.

## Raspberry Pi
You need to have a Raspberry Pi 3 or 4 for this to work. Open a terminal and enter:
```
sudo raspi-config
```

Afterwards, navigate to the following menus:
1. Advanced Options > Memory Split > and allocate at least `128` MB of memory to the GPU.
1. _(Raspberry Pi 3 Only)_ Advanced Options > GL Driver and select the `GL (Fake KMS)` driver.
1. Finish > Yes

Wait for your Raspberry Pi to reboot and then follow the [Debian](https://snapcraft.io/install/mmapper/debian) instructions to install MMapper.

If you want to have MMapper show up in your LXDE menus you can also run the following command:
```
ln -sf /var/lib/snapd/desktop/applications/mmapper_mmapper-desktop.desktop ~/.local/share/applications/
```