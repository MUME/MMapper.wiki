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
| Debian/Ubuntu  | `sudo apt-get install -y build-essential zlib1g-dev libssl-dev libglm-dev cmake ninja-build qt6-base-dev qt6-base-dev-tools libqt6opengl6-dev libqt6websockets6-dev qtkeychain-qt6-dev` |
| Fedora | `sudo dnf install -y @development-tools zlib-devel openssl-devel glm-devel cmake ninja-build qt6-qtbase-devel qt6-qttools-devel qt6-qtdeclarative-devel qt6-qtwebsockets-devel qt6-qtkeychain-devel` |

Make sure you are in the directory of the source tree and run:
```
mkdir build
cd build
cmake -G Ninja -S ..
cmake --build . --parallel
ctest
cpack
```

## Mac OS X
Utilize [brew](https://brew.sh/) and [aqtinstall](https://github.com/miurahr/aqtinstall) to install the dependencies:
```
brew install cmake ninja aqtinstall
aqt install-qt mac desktop 6.5.3 clang_64 -m qtwebsockets
```

Make sure you have installed the X-code install the Command Line Tools package:
```
xcode-select --install
```

Add aqtinstall's Qt installation dir to your path:
```
echo 'export PATH="~/6.5.3/macos/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Change the directory to the source tree, and run:
```
mkdir build
cd build
cmake -G Ninja -S ..
cmake --build . --parallel
ctest
cpack
```

## Windows

1.  **Python:** Install Python from [python.org](https://www.python.org/downloads/windows/) (check "Add Python to PATH").
2.  **aqtinstall:** Install [aqtinstall](https://github.com/miurahr/aqtinstall) using `pip install aqtinstall`
3.  **Build Tools:**
    * [CMake](https://cmake.org/download/)
    * [Ninja](https://github.com/ninja-build/ninja/releases) (add to PATH)
    * [NSIS](http://nsis.sourceforge.net/Download)
    * [7-zip](http://www.7-zip.org/download.html)

### MSVC (Recommended)

1.  **Install Visual Studio:** Get [Visual Studio Community 2019/2022](https://visualstudio.microsoft.com/downloads/) with the **"Desktop development with C++"** workload.
2.  **Install Qt:** From a **Developer Command Prompt for VS**, use `aqtinstall`:
    ```bash
    aqt install-qt windows desktop 6.5.3 win64_msvc2019_64 -m qtwebsockets
    ```
3.  **Set PATH:** Add your `aqtinstall` Qt `bin` directory (e.g., `C:\Users\YourUser\Qt\6.5.3\msvc2019_64\bin`) to your system's PATH.

### MingW64 (Alternative)

1.  **Install Qt & MingW:** From a regular Command Prompt or PowerShell, use `aqtinstall` to get Qt and the MingW compiler tools:
    ```bash
    aqt install-qt windows desktop 6.5.3 win64_mingw -m qtwebsockets
    aqt install-tool windows desktop tools_mingw1310
    ```
2.  **Set PATH:** Add your `aqtinstall` Qt `bin` directory (e.g., `C:\Users\YourUser\Qt\6.5.3\mingw_64\bin`) and the MingW tools `bin` directory (e.g., `C:\Users\YourUser\Qt\Tools\mingw1310_64\bin`) to your system's PATH.

# Code Style

You can run a code style check with the following Docker command:
```
docker run \
        --rm \
        --platform linux/amd64 \
		--volume "$(pwd)":"$(pwd)" \
		--workdir "$(pwd)" \
		ghcr.io/jidicula/clang-format:"14" \
		--dry-run \
		--Werror \
		--style=file \
		$(find src tests -iname *.h -o -iname *.c -o -iname *.cpp -o -iname *.hpp)
```