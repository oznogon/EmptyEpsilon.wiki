> TODO: Update fo rthi sfork

**Current as of 2026-06-23 on Fedora 44.**

You can build EmptyEpsilon for Linux on Fedora systems. Cross-compilation of Windows builds is not supported on Fedora; see [[Build for Windows on Linux]] for instructions compatible with and tested on Debian and Ubuntu.

For generic build instructions and additional options, see [[Build]].

## Table of contents

- [Prerequisites](#prerequisites)
- [Build EmptyEpsilon from the master branch](#build-emptyepsilon-from-the-master-branch)
- [Build a distributable package of a specific EmptyEpsilon version](#build-a-distributable-package-of-a-specific-emptyepsilon-version)
- [On older distributions](#on-older-distributions)
- [For old versions of EmptyEpsilon](#for-old-versions-of-emptyepsilon)

## Prerequisites

Install the required packages for compiling EmptyEpsilon from source:

```sh
sudo dnf install git gcc gcc-c++ cmake python3 ninja-build \
    rpm-build openssl-devel
```

`openssl-devel` provides the OpenSSL development libraries required for TLS/SSL networking support, which is required if using Philips Hue V2 lights with EmptyEpsilon's hardware integrations.

### Vendored SDL3

SeriousProton vendors SDL3 via CMake FetchContent, which automatically downloads and builds it from source while building EmptyEpsilon. You typically shouldn't need to install SDL3 separately.

You might need to install SDL3 dependencies to ensure that it has access to all necessary SDL features. See [the SDL wiki](https://wiki.libsdl.org/SDL3/README-linux).

For example, to enable all SDL3 features on Fedora, install:

```sh
sudo apt-get install gcc git-core make cmake \
    alsa-lib-devel fribidi-devel pulseaudio-libs-devel pipewire-devel \
    libX11-devel libXext-devel libXrandr-devel libXcursor-devel libXfixes-devel \
    libXi-devel libXScrnSaver-devel libXtst-devel dbus-devel ibus-devel \
    systemd-devel mesa-libGL-devel libxkbcommon-devel mesa-libGLES-devel \
    mesa-libEGL-devel vulkan-devel wayland-devel wayland-protocols-devel \
    libdrm-devel mesa-libgbm-devel libusb1-devel libdecor-devel \
    pipewire-jack-audio-connection-kit-devel libthai-devel \
    liburing-devel zlib-ng-compat-static 
```

To override the vendored SDL3 and instead use a system-installed (`SDL3-devel`) or custom build, define `SDL3_DIR` with the location of `SDL3Config.cmake` or `sdl3-config.cmake`.

## Build EmptyEpsilon from the master branch

Create a working directory, then from within it run:

```sh
git clone https://github.com/oznogon/SeriousProton.git
git clone https://github.com/oznogon/EmptyEpsilon.git
cmake -S EmptyEpsilon -B EmptyEpsilon/_build -G Ninja -DCPACK_GENERATOR=RPM -DWITH_SSL=ON
cmake --build EmptyEpsilon/_build
```

To launch the build without installing, run:

```sh
(cd EmptyEpsilon && _build/EmptyEpsilon)
```

To install this build globally on your local system, run:

```sh
sudo cmake --build EmptyEpsilon/_build --target install
```

The `-DCPACK_GENERATOR=RPM` option allows you to build a distributable `.rpm` package by running:

```sh
cmake --build EmptyEpsilon/_build --target package
```

### Build script

<details>
<summary>A script executing the steps to build a Fedora package of EmptyEpsilon's master branch from scratch on a newly installed Fedora 43 system:</summary>

```sh
sudo dnf install git gcc gcc-c++ cmake python3 ninja-build \
    rpm-build openssl-devel &&
mkdir -p emptyepsilon-compile &&
cd emptyepsilon-compile &&
git clone https://github.com/oznogon/EmptyEpsilon.git &&
git clone https://github.com/oznogon/SeriousProton.git &&
cmake -S EmptyEpsilon -B EmptyEpsilon/_build -G Ninja \
    -DCPACK_GENERATOR=RPM \
    -DWITH_SSL=ON &&
cmake --build EmptyEpsilon/_build --target package
```

The result should be an `EmptyEpsilon.rpm` package located at `emptyepsilon-compile/EmptyEpsilon/_build`.

</details>

## Build a distributable package of a specific EmptyEpsilon version

See [[Build]] for details on downloading a specific release's source or using a repository release tag, and for specifying a version number.

Download or clone the repository for a specific version. Given the 2024.12.08 official release as an example:

```sh
git clone -b EE-2024.12.08 https://github.com/oznogon/EmptyEpsilon.git &&
git clone -b EE-2024.12.08 https://github.com/oznogon/SeriousProton.git
```

Create a `version.cmake` file for that version in the EmptyEpsilon repository root directory. Note the `CPACK_RPM_PACKAGE_VERSION` line; without it, the package version will be today's date instead of the expected EmptyEpsilon version.

<!-- Remove the CPACK_RPM_PACKAGE_VERSION line from version.cmake if https://github.com/daid/EmptyEpsilon/issues/2689 is resolved -->

```sh
cat <<EOF > EmptyEpsilon/version.cmake
set(PROJECT_VERSION 2024.12.08)
set(PROJECT_VERSION_MAJOR 2024)
set(PROJECT_VERSION_MINOR 12)
set(PROJECT_VERSION_PATCH 8)
set(CPACK_RPM_PACKAGE_VERSION 2024.12.08)
EOF
```

Provide `version.cmake` as a project include file:

```sh
cmake -S EmptyEpsilon -B EmptyEpsilon/_build -G Ninja \
  -DCPACK_GENERATOR=RPM \
  -DCMAKE_PROJECT_EmptyEpsilon_INCLUDE=version.cmake \
  -DWITH_SSL=ON &&
cmake --build EmptyEpsilon/_build --target package
```

Confirm the package with `rpm -q`:

```sh
rpm -qip EmptyEpsilon/_build/EmptyEpsilon.rpm
```

`rpm -qip` should output something similar to the following, depending on your architecture and the version you defined:

```
Name        : emptyepsilon
Version     : 2026.1.8
Release     : 1
Architecture: x86_64
Install Date: (not installed)
Group       : unknown
Size        : 349576176
License     : unknown
Signature   : (none)
Source RPM  : emptyepsilon-2026.1.8-1.src.rpm
Build Date  : Thu 08 Jan 2026 01:33:11 PM PST
Build Host  : hostname
Relocations : /usr/local
Vendor      : Humanity
Summary     : EmptyEpsilon built using CMake
Description :
DESCRIPTION
===========

This is an installer created using CPack (https://cmake.org). No additional installation instructions provided.
```

### Build script

<details>
<summary>A script executing the steps to build a Fedora package of an EmptyEpsilon release tag from scratch on a newly installed Fedora 43 system:</summary>

For example, save this script as `build-fedora.sh` and run it as `build-fedora.sh 2024.12.08` to build the EE-2024.12.08 release.

```sh
#!/bin/bash

# Capture version from first command-line argument
if [ $# -eq 0 ]; then
    echo "Error: Version number is required"
    echo "Usage: $0 <version>"
    exit 1
fi

VERSION="$1"

# Validate YYYY.MM.DD format
if [[ ! "$VERSION" =~ ^[0-9]{4}\.[0-9]{2}\.[0-9]{2}$ ]]; then
    echo "Error: Invalid version format. Use YYYY.MM.DD"
    exit 1
fi

sudo dnf install git gcc gcc-c++ cmake python3 ninja-build rpm-build openssl-devel &&
mkdir -p emptyepsilon-compile &&
cd emptyepsilon-compile &&
git clone --branch EE-${VERSION} --depth 1 https://github.com/oznogon/EmptyEpsilon.git &&
git clone --branch EE-${VERSION} --depth 1 https://github.com/oznogon/SeriousProton.git &&
{
  cat <<EOF > EmptyEpsilon/version.cmake
set(PROJECT_VERSION ${VERSION})
set(PROJECT_VERSION_MAJOR $(echo ${VERSION} | cut -d. -f1))
set(PROJECT_VERSION_MINOR $(echo ${VERSION} | cut -d. -f2 | sed 's/^0*//'))
set(PROJECT_VERSION_PATCH $(echo ${VERSION} | cut -d. -f3 | sed 's/^0*//'))
set(CPACK_RPM_PACKAGE_VERSION ${VERSION})
EOF
} &&
cmake -S EmptyEpsilon -B EmptyEpsilon/_build -G Ninja \
  -DCPACK_GENERATOR=RPM \
  -DCMAKE_PROJECT_EmptyEpsilon_INCLUDE=version.cmake \
  -DWITH_SSL=ON &&
cmake --build EmptyEpsilon/_build --target package &&
rpm -qip EmptyEpsilon/_build/EmptyEpsilon.rpm
```

The result should be an `EmptyEpsilon.rpm` package located at `emptyepsilon-compile/EmptyEpsilon/_build`.

</details>

## Build with additional options

See [[Build]] for additional options, such as building releases with debugging symbols.

## Troubleshooting

### Ninja support for RPATH

If the `cmake` command fails with a message about Ninja support for `RPATH`, add the `-DCMAKE_MAKE_PROGRAM=ninja -DCMAKE_BUILD_WITH_INSTALL_RPATH=true` flags:

```sh
cmake -S EmptyEpsilon -B EmptyEpsilon/_build -G Ninja \
  -DCMAKE_MAKE_PROGRAM=ninja \
  -DCMAKE_BUILD_WITH_INSTALL_RPATH=true
```
