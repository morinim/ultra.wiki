## Build requirements

Ultra is designed to have minimal requirements for building and use with your projects, though some are necessary. Currently, we support Linux and Windows. We will also make our best effort to support other platforms (e.g. Mac OS X, BSD). However, since core members of the Ultra project have no access to these platforms, Ultra may have outstanding issues there. If you notice any problems on your platform, please use the [issue tracking system](https://github.com/morinim/ultra/issues); patches for fixing them are even more welcome!

### Mandatory

- A C++20-standard-compliant compiler
- [CMake](https://cmake.org/)

### Optional

- [Python v3](https://www.python.org/) for additional functionalities


## Setting up the build

Usually 

```Shell
cd ultra
cmake -B build/ src/
```

is enough. Take a look at [platform specific details](#platform-specific-details) for additional information.

You're now ready to build using the underlying system tool:

- everything: `cmake --build build/`
- kernel library (`libultra.a`): `cmake --build build/ --target ultra`
- the ABC example: `cmake --build build/ --target ABC`
- for a list of valid targets: `cmake --build build/ --target help`

The output files are stored in sub-directories of `build/` (out-of-source build).


## Platform specific details

### Unix

To suggest a specific compiler, you can write:

```Shell
CXX=clang++ cmake -B build/ src/
```

### Windows

#### Prerequisites

There are many possibilities:

- [Visual Studio + CMake](#visual-studio-2022-or-newer-and-cmake)
- [Windows Subsystem for Linux](#windows-subsystem-for-linux)
- [MinGW + CMake](#mingw-and-cmake)

##### Visual Studio 2022 (or newer) and CMake

This is the way we build and test the framework under Windows.

Visual Studio doesn't require special tricks. See the general instructions for setting up the build.

##### Windows Subsystem for Linux

1. [Install][3] the [Windows Subsystem for Linux][5]. Choose the Ubuntu distribution and install only the command-line.
2. Update your WSL environment to make sure it's pointing to the latest catalog of software:
   
     ```Shell
     sudo apt update
     sudo apt upgrade
     ```

3. Install the developer tools:

     ```Shell
     sudo apt install build-essential g++
     sudo apt install cmake
     ```

4. Clone Ultra:

     ```Shell
     git clone https://github.com/morinim/ultra.git
     ```

Now see the general instructions for setting up the build.

##### MinGW and CMake

1. [Download][1] the full distribution of MinGW. Install MinGW in a non-system folder (e.g. `C:\MinGW\`).
2. Download and install [CMake][2] (when asked select the checkbox to add CMake to the system path).
3. Download and install [Git][6].
4. Run CMake:

     ```Shell
     cd C:\ultra
     cmake -G "MinGW Makefiles" -B build/ src/
     ```

     The default generator for Windows is set to `NMake`. The `"MinGW Makefiles"` generator produces makefiles that use `cmd.exe` as shell and don't require a Unix shell (see [cmake command line `-G` option][cmake_g]).

Some additional information:

- the MinGW distribution available at *nuwens.net* is the suggested one because it's easy to install and always up to date. It's not mandatory: any **recent** distribution *should* be enough.
- if you're [experiencing long delays][4] after the `make` command, try `make -r` (avoids implicit rules).

##### WinLibs

1. [Download][7] the full distribution of Winlibs. Install Winlibs in a non-system folder (e.g. `C:\WinLibs\`).
2. Download and install [CMake][2] (when asked select the checkbox to add CMake to the system path).
3. Download and install [Git][6].
4. Run `cmake` as for the general case:

     ```Shell
     cd ultra
     cmake -B build/ src/
     cmake --build build/
     ```


[1]: https://nuwen.net/mingw.html
[2]: https://cmake.org/download/
[3]: https://msdn.microsoft.com/commandline/wsl/install_guide
[4]: http://stackoverflow.com/q/8571657/3235496
[5]: https://learn.microsoft.com/en-us/windows/wsl/about
[6]: https://git-scm.com/downloads/win
[7]: https://winlibs.com
[cmake_g]: https://cmake.org/cmake/help/latest/guide/user-interaction/index.html#command-line-g-option
[setting_up_build]: https://github.com/morinim/ultra#setting-up-the-build