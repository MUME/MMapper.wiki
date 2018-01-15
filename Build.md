You need to have a C++ compiler, CMake, and Qt and zlib development packages installed.

Change the directory to the unpackage source tree, and run:
```
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j4
sudo make install
```

Alternatively, you can use one of the wrappers:
```
winbuild.bat
./build.sh
```

### Ubuntu 16.04
```
sudo apt-get install build-essential qt5-qmake qt5-default qttools5-dev-tools libqt5opengl5-dev libqt5svg5-dev qtcreator cmake
```

### Apple
```
brew install qt5 qt-creator cmake
brew link qt-creator
brew link qt5 --force
```