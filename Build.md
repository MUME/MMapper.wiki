You need to have a C++ compiler, CMake, and Qt development packages installed.

Change the directory to the unpackaged source tree, and run:
```
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(getconf _NPROCESSORS_ONLN)
make test
make install
```

### Ubuntu 16.04

```
sudo apt-get install -y build-essential qt5-qmake qt5-default qttools5-dev-tools libqt5opengl5-dev libqt5svg5-dev zlib1g-dev qtcreator cmake
```

### Apple
```
brew install qt5 qt-creator cmake
brew link qt-creator
brew link qt5 --force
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