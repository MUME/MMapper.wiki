## Dependencies
You need to have a C++ compiler, CMake, and Qt development packages installed for your distribution:

### Ubuntu 18.04
```
sudo apt-get install -y build-essential qt5-qmake libqt5opengl5-dev zlib1g-dev libssl-dev cmake libminiupnpc-dev
```

### Fedora Core 28

```
sudo dnf install gcc-c++ qt5-qtbase-devel openssl-devel miniupnpc-devel
```

### Mac OS X
```
brew install qt5 cmake
brew link qt5 --force
```
### Windows
Download and install the following
   1. [Qt Open Source for Windows](https://www.qt.io/download) with MinGW and Git
   1. [CMake](https://cmake.org/download/)
   1. [NSIS](http://nsis.sourceforge.net/Download)
   1. [7-zip](http://www.7-zip.org/download.html)

## Build

### Linux
Change the directory to the unpackaged source tree, and run:
```
mkdir build
cd build
cmake ..
make
```

### Mac OS X
Change the directory to the unpackaged source tree, and run:
```
mkdir build
cd build
cmake .. -DCMAKE_PREFIX_PATH=/usr/local/opt/qt5/bin/ -DOPENSSL_ROOT_DIR=/usr/lib
make
```

### Windows
Run:
```
winbuild.bat
```