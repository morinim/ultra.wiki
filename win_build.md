# Walkthrough: compiling Ultra under Windows

## Prerequisites

There are many possibilities:

- [Visual Studio + CMake](#visual-studio-2019-or-newer-and-cmake)
- [Windows Subsystem for Linux](#windows-subsystem-for-linux)
- [MinGW + CMake](#mingw-and-cmake)

## Visual Studio 2019 (or newer) and CMake

This is the way we build and test the framework.

Visual Studio doesn't require special tricks. See the general instructions for [setting up the build][setting_up_build].

## Windows Subsystem for Linux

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

Now see the general instructions for [setting up the build][setting_up_build].


## MinGW and CMake

1. [Download][1] the full distribution (including `git`) of MinGW .
   Install MinGW in a non-system folder (e.g. `C:\MinGW\`).
3. Download and install [CMake][2] (when asked select the checkbox to add CMake to the system path).
4. Clone Ultra:
   ```PowerShell
   git clone https://github.com/morinim/ultra.git
   ```
5. Run CMake:
   ```PowerShell
   cd C:\ultra
   mkdir build
   cd build
   cmake -G "MinGW Makefiles" ..\src
   ```
   The default generator for Windows is set to `NMake`. The `"MinGW Makefiles"` generator produces makefiles that use `cmd.exe` as shell and don't require a Unix shell (see [cmake command line `-G` option][cmake_g]).
6. Make what you need (e.g. ```make ultra```) or make all (just ```make```).

### Notes

- The MinGW distribution available at *nuwens.net* is the suggested one because it's easy to install and always up to date. It's not mandatory: any **recent** distribution *should* be enough.
- If you're [experiencing long delays][4] after the `make` command, try `make -r` (avoids implicit rules).


[1]: https://nuwen.net/mingw.html
[2]: https://cmake.org/download/
[3]: https://msdn.microsoft.com/commandline/wsl/install_guide
[4]: http://stackoverflow.com/q/8571657/3235496
[5]: https://learn.microsoft.com/en-us/windows/wsl/about
[cmake_g]: https://cmake.org/cmake/help/latest/guide/user-interaction/index.html#command-line-g-option
[setting_up_build]: https://github.com/morinim/ultra#setting-up-the-build