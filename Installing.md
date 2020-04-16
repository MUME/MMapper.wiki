# Installing MMapper

## Windows
Download and run the file ending in `Windows-x86.exe` from the [releases page](https://github.com/MUME/MMapper/releases).

There is a [visual guide](http://mume.org/wiki/index.php/Guide_to_install_mmapper2_on_Windows) that you can follow to set up your client.

## Mac
Download and run the file ending in `Mac.dmg` from the [releases page](https://github.com/MUME/MMapper/releases).

Drag and drop the MMapper folder into the Applications folder.

## Linux
The easiest way to install MMapper on Linux is by installing [snapd](https://docs.snapcraft.io/installing-snapd).

You can follow these instructions to install MMapper on your distribution:
 * [Debian](https://snapcraft.io/install/mmapper/debian)
 * [Ubuntu](https://snapcraft.io/install/mmapper/ubuntu)
 * [Fedora](https://snapcraft.io/install/mmapper/fedora)
 * [Arch Linux](https://snapcraft.io/install/mmapper/arch)

## Chrome OS
Open up the Linux app and run the following commands:
```
sudo apt update
sudo apt install libsquashfuse0 squashfuse fuse
```

Now follow the [Debian](https://snapcraft.io/install/mmapper/debian) instructions to install MMapper.

If you have trouble installing `libsquashfuse0` and `squashfuse` it might be because they packages aren't available under stretch. You can try the following:
```
curl -o libsquashfuse0_0.1.103-1_amd64.deb http://ftp.us.debian.org/debian/pool/main/s/squashfuse/libsquashfuse0_0.1.103-1_amd64.deb
curl -o squashfuse_0.1.103-1_amd64.deb http://ftp.us.debian.org/debian/pool/main/s/squashfuse/squashfuse_0.1.103-1_amd64.deb
sudo apt install ./libsquashfuse0_0.1.103-1_amd64.deb
sudo apt install ./squashfuse_0.1.103-1_amd64.deb
sudo apt install fuse
```
Afterwards, follow the previous Debian instructions once again.