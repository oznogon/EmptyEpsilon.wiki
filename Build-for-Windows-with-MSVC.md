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
- [SDL2 VC development libraries](https://libsdl.org/release/SDL2-devel-2.32.10-VC.zip).
- A flavor of git tool.

Clone both [`oznogon/EmptyEpsilon`](https://github.com/oznogon/EmptyEpsilon) and [`oznogon/SeriousProton`](https://github.com/oznogon/SeriousProton).

Extract the SDL2 archive somewhere.

## Initial configuration

Create a `sdl2-config.cmake` at the root of where you extracted the SDL2 archive with the following content:

```cmake
# Tweak these to fit your need.
set(_SDL2_version 2.0.16)
# Assumes the sdl2-config.cmake is located at the root
# of where the development libraries were extracted:
# - <root>/
# | - sdl2-config.cmake
# | - SDL2-2.0.16/
#   | - (include, docs, lib...)
#    
set(_SDL2_prefix "${CMAKE_CURRENT_LIST_DIR}/SDL2-${_SDL2_version}")

set(flavor x86)
if(CMAKE_SIZEOF_VOID_P EQUAL 8)
    set(flavor x64)
endif()

add_library(SDL2::SDL2main STATIC IMPORTED)
set_target_properties(SDL2::SDL2main PROPERTIES
    IMPORTED_LOCATION "${_SDL2_prefix}/lib/${flavor}/SDL2main.lib"
)
add_library(SDL2::SDL2 SHARED IMPORTED)
set_target_properties(SDL2::SDL2 PROPERTIES
    IMPORTED_LOCATION "${_SDL2_prefix}/lib/${flavor}/SDL2.dll"
    IMPORTED_IMPLIB "${_SDL2_prefix}/lib/${flavor}/SDL2.lib"
    INTERFACE_INCLUDE_DIRECTORIES "${_SDL2_prefix}/include"
)
target_link_libraries(SDL2::SDL2 INTERFACE SDL2::SDL2main)
```

1. Run the CMake GUI (`cmake-gui`)
1. Click `Browse source...` and browse to your cloned `daid/EmptyEpsilon`
1. click `Browse build...` and select an appropriate location.
1. Click `Add Entry...`:
   - Name: `SERIOUS_PROTON_DIR`
   - Type: `PATH`
   - Value: Browse to your cloned `daid/SeriousProton`
1. Click `Add Entry...` (again):
   - Name: `SDL2_DIR`
   - Type: `PATH`
   - Value: Browse to where you created the `sdl2-config.cmake`file.
1. Click `Configure`
   - Select your appropriate project versions and compiler arch. The defaults are a good choice.
   - You may get "Permission Denied" errors. If this happens, try running CMake as administrator.
1. Click `Generate`
1. Click `Open Project` or browse to the build directory you chose and open the sln from there.

## Building

As simple as building the project under Visual Studio, using build solution or right clicking the project.

Updates should get auto-picked up!
