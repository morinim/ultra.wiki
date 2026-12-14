## Build requirements

Ultra is designed to have minimal requirements for building and integrating it into your projects, though some dependencies are necessary. Currently, we support **Linux** and **Windows**. We will make every effort to support other platforms (e.g. **macOS**, **BSD**). However, since core members of the Ultra project have no access to these platforms, there may be unresolved issues. If you encounter problems on your platform, please report them via the [issue tracker](https://github.com/morinim/ultra/issues); patches to fix them are especially welcome!

### Mandatory

- A C++23-standard-compliant compiler
- [CMake](https://cmake.org/)
- [Python 3](https://www.python.org/) (used during the build to generate the single-include header and by auxiliary tools)

### Optional

- [GJS](https://gjs.guide/) (required only to run the full `wopr` test suite)


## Setting up the build

In most cases, simply run:

```Shell
cd ultra
cmake -B build/ src/
```

is sufficient. For more information, refer to the [platform-specific details](#platform-specific-details) sections below.

You can now build the project using the underlying build tool:

- everything: `cmake --build build/`
- kernel library (`libultra.a`): `cmake --build build/ --target ultra`
- the ABC example: `cmake --build build/ --target ABC`
- for a list of valid targets: `cmake --build build/ --target help`

The output files are stored in sub-directories of `build/` (out-of-source build).


## Platform specific details

### Unix

To specify a compiler explicitly, run:

```Shell
CXX=clang++ cmake -B build/ src/
```

### Windows

#### Prerequisites

There are many possibilities:

- [Visual Studio + CMake](#visual-studio-2022-or-newer-and-cmake)
- [Windows Subsystem for Linux](#windows-subsystem-for-linux)
- [MinGW + CMake](#mingw-and-cmake)
- [WinLibs + CMake](#winlibs-and-cmake)

##### Visual Studio 2022 (or newer) and CMake

This is the preferred method for building and testing Ultra on Windows.

Visual Studio does not require any special setup beyond the general instructions above.

##### Windows Subsystem for Linux

1. [Install][3] the [Windows Subsystem for Linux][5], preferably with the Ubuntu distribution.
2. Update your WSL environment:
   
     ```Shell
     sudo apt update
     sudo apt upgrade
     ```

3. Install the development tools:

     ```Shell
     sudo apt install build-essential g++
     sudo apt install cmake
     ```

4. Clone the Ultra repository:

     ```Shell
     git clone https://github.com/morinim/ultra.git
     ```

Follow the general instructions for building the project.

##### MinGW and CMake

1. [Download][1] and install a full MinGW. Install it in a non-system folder (e.g. `C:\MinGW\`).
2. Download and install [CMake][2]. During installation, ensure you check the option to add CMake to the system PATH.
3. Download and install [Git][6] (if not already installed).
4. Run CMake:

     ```Shell
     cd C:\ultra
     cmake -G "MinGW Makefiles" -B build/ src/
     ```

     **Note**: the default generator for Windows is set to `NMake`. The `"MinGW Makefiles"` generator produces makefiles that use `cmd.exe` as shell and don't require a Unix shell (see [cmake command line `-G` option][cmake_g]).

Additional tips:

- we recommend the MinGW distribution available at *nuwens.net*, which is easy to install and kept up to date. However, any _recent_ MinGW distribution _should_ work.
- if you [experience long delays][4] when running `make`, try `make -r` (avoids implicit rules).

##### WinLibs and CMake

1. [Download][7] the full distribution of Winlibs and install it in a non-system folder (e.g. `C:\WinLibs\`).
2. Download and install [CMake][2]. make sure to enable the option to add CMake to the system PATH.
3. Download and install [Git][6] (if not already installed).
4. Run the standard build setup:

     ```Shell
     cd ultra
     cmake -B build/ src/
     cmake --build build/
     ```

     **Note**: this method works similarly to the general instructions and does not require special generators or Unix shells.


[1]: https://nuwen.net/mingw.html
[2]: https://cmake.org/download/
[3]: https://msdn.microsoft.com/commandline/wsl/install_guide
[4]: http://stackoverflow.com/q/8571657/3235496
[5]: https://learn.microsoft.com/en-us/windows/wsl/about
[6]: https://git-scm.com/downloads/win
[7]: https://winlibs.com
[cmake_g]: https://cmake.org/cmake/help/latest/guide/user-interaction/index.html#command-line-g-option
[setting_up_build]: https://github.com/morinim/ultra#setting-up-the-build