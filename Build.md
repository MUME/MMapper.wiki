# Building MMapper

## Get the code
Enter a directory that you want to build in and check out the code
```
git clone https://github.com/MUME/MMapper.git
cd MMapper
```

## Linux
You need to have a C++ compiler, CMake, and Qt development packages installed for your distribution:

| Distro | Command |
|---|:---|
| Debian/Ubuntu  | `sudo apt-get install -y build-essential qt5-qmake libqt5opengl5-dev zlib1g-dev libssl-dev cmake libminiupnpc-dev` |
| Fedora | `sudo dnf install gcc-c++ qt5-qtbase-devel zlib-devel  openssl-devel miniupnpc-devel` |

Make sure you are in the directory of the unpackaged source code and run:
```
mkdir build
cd build
cmake -S ..
make -j$(getconf _NPROCESSORS_ONLN)
ctest
cpack
```

## Mac OS X
Utilize [brew](https://brew.sh/) to install the dependencies:
```
brew install qt@5 cmake openssl\@1.1
brew link qt@5 --force
```

Homebrew may not link some important bits of the qt5 library, so you'll need manually symlink them in:
```
ln -s /usr/local/Cellar/qt/5.14.1/mkspecs /usr/local/mkspecs
ln -s /usr/local/Cellar/qt/5.14.1/plugins /usr/local/plugins
```

Change the directory to the unpackaged source tree, and run:
```
mkdir build
cd build
cmake -DCMAKE_PREFIX_PATH=/usr/local/opt/qt@5/bin/ -DOPENSSL_ROOT_DIR=/usr/local/opt/openssl\@1.1 -S ..
make -j$(getconf _NPROCESSORS_ONLN)
ctest
cpack
```

## Windows

### MingW64

Download and install the following:
   1. [Qt Open Source for Windows](https://www.qt.io/download) with MinGW and Git
   1. [CMake](https://cmake.org/download/)
   1. [NSIS](http://nsis.sourceforge.net/Download)
   1. [7-zip](http://www.7-zip.org/download.html)

Reference the following script to figure out how to build everything:
https://github.com/MUME/MMapper/blob/master/.appveyor.yml#L178

### MSVC

   1. Install [Visual Studio Community 2019](https://visualstudio.microsoft.com/downloads/) with the ``Desktop development with C++`` workload option
   1. Install [Qt Visual Studio Tools](https://marketplace.visualstudio.com/items?itemName=TheQtCompany.QtVisualStudioTools2019)
   1. Install [Qt Open Source for Windows](https://www.qt.io/download) for MSVC 2019 64bit along with the 64bit OpenSSL toolkit
   1. Clone the repository and edit your CMakeSettings.json accordingly:
```
{
  "configurations": [
    {
      "name": "x64-Debug",
      "generator": "Ninja",
      "configurationType": "Debug",
      "inheritEnvironments": [ "msvc_x64_x64" ],
      "buildRoot": "${projectDir}\\out\\build\\${name}",
      "installRoot": "${projectDir}\\out\\install\\${name}",
      "cmakeCommandArgs": "",
      "buildCommandArgs": "",
      "ctestCommandArgs": "",
      "variables": [
        {
          "name": "Qt5_DIR",
          "value": "C:/Qt/5.15.1/msvc2019_64/"
        },
        {
          "name": "QTDIR",
          "value": "C:/Qt/5.15.1/msvc2019_64/"
        },
        {
          "name": "OPENSSL_ROOT_DIR",
          "value": "C:/Qt/Tools/OpenSSL/Win_x64"
        }
      ],
      "cmakeToolchain": ""
    }
  ]
}
```