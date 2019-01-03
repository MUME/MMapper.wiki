You need to have a C++ compiler, CMake, and Qt development packages installed.

Change the directory to the unpackaged source tree, and run:
```
./build.sh
```

### Ubuntu 18.04

```
sudo apt-get install -y build-essential qt5-qmake libqt5opengl5-dev zlib1g-dev libssl-dev cmake libminiupnpc-dev
```

### Fedora Core 28

```
sudo dnf install gcc-c++ qt5-qtbase-devel openssl-devel miniupnpc-devel
```

### Apple
```
brew install qt5 cmake openssl@1.1
brew link qt5 --force
```
Rather than compiling using `build.sh` you should instead do:
```
mkdir build
cd build
cmake .. -DOPENSSL_ROOT_DIR=/usr/local/opt/openssl\@1.1/ -DOPENSSL_USE_STATIC_LIBS=TRUE -DCMAKE_PREFIX_PATH=/usr/local/opt/qt5/bin/ -DMINIUPNPC_PREFER_STATIC_LIB=1
make
```

### Windows
1. Download and install the following
   1. [Qt Open Source for Windows](https://www.qt.io/download) with MinGW and Git
   1. [CMake](https://cmake.org/download/)
   1. [NSIS](http://nsis.sourceforge.net/Download)
   1. [7-zip](http://www.7-zip.org/download.html)
1. Run
```
winbuild.bat
```