> **TODO: Requires updates for SDL3**

> This guide assumes some knowledge of Visual Studio and Git under Windows.
> 
> MSVC is not an offically supported build method, and these instructions were community driven. See [[Build for Windows with MSVC Build Tools]] for a command-line build option.
> 
> To build EmptyEpsilon for Windows, the supported methods are cross-compilation in [[Build for Windows on Linux]] or [[Build for Windows on WSL]].

You can build EmptyEpsilon using Microsoft's [Visual Studio](https://visualstudio.microsoft.com/) C++ support.

## Prerequisites

- [Microsoft Visual Studio](https://visualstudio.microsoft.com/). The Community Edition is free.
- [CMake](https://cmake.org/download/) (`winget install Kitware.CMake`), at least 3.10.
- [OpenSSL for Windows](https://slproweb.com/products/Win32OpenSSL.html) to enable SSL/TLS support with `-DWITH_SSL=ON`.
- A flavor of git tool.

Clone both [`oznogon/EmptyEpsilon`](https://github.com/oznogon/EmptyEpsilon) and [`oznogon/SeriousProton`](https://github.com/oznogon/SeriousProton).

## Initial configuration

1. Run the CMake GUI (`cmake-gui`)
1. Click `Browse source...` and browse to your cloned `daid/EmptyEpsilon`
1. click `Browse build...` and select an appropriate location.
1. Click `Add Entry...`:
   - Name: `SERIOUS_PROTON_DIR`
   - Type: `PATH`
   - Value: Browse to your cloned `daid/SeriousProton`
1. Click `Configure`
   - Select your appropriate project versions and compiler arch. The defaults are a good choice.
   - You may get "Permission Denied" errors. If this happens, try running CMake as administrator.
1. Click `Generate`
1. Click `Open Project` or browse to the build directory you chose and open the sln from there.

## Building

As simple as building the project under Visual Studio, using build solution or right clicking the project.

Updates should get auto-picked up!
