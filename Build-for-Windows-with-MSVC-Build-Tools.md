**Tested as of 23 June 2026 on Windows 11 x86 64-bit with Visual Studio Build Tools 2026**

> Microsoft C++ (MSVC) is not a supported build tool for EmptyEpsilon. To build EmptyEpsilon for Windows, the supported methods are cross-compilation in [[Build for Windows on Linux]] or [[Build for Windows on WSL]].
>
> See [[Build for Windows with MSVC]] for a GUI build option.

As an alternative to [[Build for Windows with MSVC]], you can also build EmptyEpsilon using Microsoft's [Build Tools for Visual Studio](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2026). This installs only the compiler and libraries and allows you to build EmptyEpsilon entirely from the Windows command line.

## Initial configuration

1. Download and install [Git for Windows](https://git-scm.com/install/windows) (`winget install Git.Git` or `winget install Microsoft.Git`).
1. Download and install Ninja for Windows (`winget install Ninja-build.Ninja`).
1. Optional: Download and install [Windows Terminal](https://github.com/microsoft/terminal) (`winget install Microsoft.WindowsTerminal`).
1. Download and install [Build Tools for Visual Studio](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2026) (`winget install Microsoft.VisualStudio.BuildTools`).

   This installs the Visual Studio Installer.
1. Open the Visual Studio Installer, click **Modify** in Visual Studio Build Tools 2026, and check **Desktop development with C++**.
1. In the "Installation details" sidebar, make sure that at least these optional items are checked (they should be by default):
   - MSVC Build Tools for x64/x86 (Latest)
   - Windows 11 SDK
   - C++ CMake tools for Windows
1. Optional: Also check **C++ Tools for Linux and Mac Development**.
1. Click **Install** to download and install the tools.

   This installs several Developer Command Prompt for Visual Studio shortcuts to open a command-line development environment for various architectures and cross-compilation scenarios. If you installed Windows Terminal, this also adds a "Developer PowerShell for VS" profile that automatically includes the necessary development environment.
1. Clone the [EmptyEpsilon](https://github.com/oznogon/EmptyEpsilon) and [SeriousProton](https://github.com/oznogon/SeriousProton) repositories, preferably as siblings under the same parent directory.
1. Optional: Download and install OpenSSL development libraries for Windows. You can either:
   - Install [Win64 OpenSSL](https://slproweb.com/products/Win32OpenSSL.html) (`winget install ShiningLight.OpenSSL.Dev`) or
   - Install OpenSSL via [vcpkg](https://vcpkg.io/): `vcpkg install openssl:x64-windows`

## Set up the build environment

1. From the command line, go to the EmptyEpsilon repository's directory.
1. Create and enter a build directory:

   ```pwsh
   mkdir _build
   cd _build
   ```
1. Run `cmake` to configure the build:

   ```pwsh
   cmake .. -G Ninja
   ```

   To enable SSL/TLS support, also add `-DWITH_SSL=ON`. For this to work, CMake must be able to locate your OpenSSL installation. If you installed OpenSSL to a non-default location, also define `-DOPENSSL_ROOT_DIR="C:/path/to/OpenSSL"`.

   Optionally include other build settings as described in [[Build]], such as:

   - `-DSERIOUS_PROTON_DIR=../../SeriousProton`, where `../../SeriousProton` is the path to the SP repository if CMake is unable to locate it
   - `-DCMAKE_BUILD_TYPE=RelWithDebInfo` for a build you intend to distribute, or `-DCMAKE_BUILD_TYPE=Debug` for a debug build
1. Run `ninja EmptyEpsilon` to build EmptyEpsilon.

   If successful, this produces an `EmptyEpsilon.exe` executable.

## Run the build

To run the build against the repository's scripts and resources:

1. Go to the EmptyEpsilon repository root directory.
1. Run `_build/EmptyEpsilon.exe`.

## Package the build

To package EmptyEpsilon into a ZIP file with the required libraries, scripts, and resources, run `ninja package` from the `_build` directory.

## Troubleshooting

To specify a compiler version or location, use these flags in your `cmake` command:

```pwsh
-DCMAKE_C_COMPILER="C:\Program Files (x86)\Microsoft Visual Studio\18\BuildTools\VC\Tools\MSVC\14.50.35717\bin\Hostx64\x64\cl.exe" `
-DCMAKE_CXX_COMPILER="C:\Program Files (x86)\Microsoft Visual Studio\18\BuildTools\VC\Tools\MSVC\14.50.35717\bin\Hostx64\x64\cl.exe" `
```
