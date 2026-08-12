> This page covers building EmptyEpsilon to target SteamOS systems. To build EmptyEpsilon with Steam-specific features regardless of operating system, see [[Build with Steam support]].

To run natively on SteamOS, the EmptyEpsilon binary must link against a `glibc` version at or below the one SteamOS ships. For example, as of 11 August 2026, the current stable version of SteamOS ships with `glibc` v2.41. Building on a host or in a container with a newer version of `glibc`, such as from a Fedora `distrobox`/`toolbox` container, produces a binary that SteamOS cannot load:

```
./EmptyEpsilon: /usr/lib/libm.so.6: version `GLIBC_2.43' not found
```

If you're building EmptyEpsilon on SteamOS with the goal of running natively on SteamOS, you can build EmptyEpsilon using Valve's [Steam Runtime 3 SDK](https://github.com/ValveSoftware/steam-runtime/blob/master/README.md) (`sniper`) or [Steam Runtime 4 SDK](https://gitlab.steamos.cloud/steamrt/steamrt4/sdk/-/blob/steamrt/steamrt4/README.md) (`steamrt4`) containers instead, which ship with SteamOS-compatible libraries, including `glibc`.

The v3 `sniper` container ships with the same libraries as Debian 11 (`bullseye`), while the v4 `steamrt4` container ships with the sasme libraries as Debian 13 (`trixie`). For example, the `sniper` image contains gcc 10.3, cmake 3.25, ninja, and dev packages for freetype and openssl.

These instructions assume use of `steamrt4`, which is the current version as of 11 August 2026.

## Prerequisites

- A development container. SteamOS ships with `distrobox`, which can use the `sniper` image:

  ```sh
  distrobox create --image registry.gitlab.steamos.cloud/steamrt/sniper/sdk --name sniper
  distrobox enter sniper
  ```

  or the `steamrt4` image:

  ```sh
  distrobox create --image registry.gitlab.steamos.cloud/steamrt/steamrt4/sdk --name steamrt4
  distrobox enter steamrt4
  ```

  Alternatively, use **Podman** (rootless) with the Valve `sniper` SDK image pulled:

  ```sh
  podman pull registry.gitlab.steamos.cloud/steamrt/sniper/sdk:latest
  ```

  or `steamrt4`:

  ```sh
  podman pull registry.gitlab.steamos.cloud/steamrt/steamrt4/sdk:latest
  ```
- A **fresh build directory**. Do **not** reuse one created on a host with a newer `glibc` version, because its objects and SDL3 were built against that newer glibc.
- Optional: The **Steamworks SDK** from Valve, which contains the Steam API headers and the platform runtime libraries (`libsteam_api`). Use this if also attempting to [[Build with Steam features]].

  The Steamworks SDK is distributed by Valve as a free app in Steam named *Steamworks SDK* (AppID `1026340`). To install it through Steam, add that free app to your account and install it, or download it from the [Steamworks partner site](https://partner.steamgames.com/?goto=%2Fdownloads%2Flist).

  When extracted, the SDK contains a `sdk/` directory with `public/` (the Steam API headers) and `redistributable_bin/` (the runtime libraries for each platform). Point the build at that `sdk/` directory. These instructions assume you've extracted the SDK to the path `/home/deck/git/emptyepsilon-compile/sdk`.

## Configure

If attempting to [[Build with Steam features]], append `-DSTEAMSDK=/home/deck/git/emptyepsilon-compile/sdk` to the `cmake` commands in the following sections.

### Distrobox

If using `distrobox`, enter the image and run `cmake` to configure the build environment:

```sh
cmake -S /home/deck/git/emptyepsilon-compile/EmptyEpsilon \
    -B /home/deck/git/emptyepsilon-compile/EmptyEpsilon/_build_steamos \
    -G Ninja \
    -DCMAKE_BUILD_TYPE=RelWithDebInfo \
    -DSERIOUS_PROTON_DIR=/home/deck/git/emptyepsilon-compile/SeriousProton
```

### Podman

Mount the source tree into the container and configure. Run as `root` inside the container. (Rootless podman maps container root to the host user, the only mapping that can write to host-owned directories.)

```sh
podman run --rm \
    -v /home/deck/git/emptyepsilon-compile:/home/deck/git/emptyepsilon-compile \
    -w /home/deck/git/emptyepsilon-compile \
    registry.gitlab.steamos.cloud/steamrt/steamrt4/sdk:latest \
    cmake -S /home/deck/git/emptyepsilon-compile/EmptyEpsilon \
        -B /home/deck/git/emptyepsilon-compile/EmptyEpsilon/_build_steamos \
        -G Ninja \
        -DCMAKE_BUILD_TYPE=RelWithDebInfo \
        -DSERIOUS_PROTON_DIR=/home/deck/git/emptyepsilon-compile/SeriousProton
```

Do **not** pass `--user 1000:1000`. Run as the container `root`, which rootless `podman` maps to the host user.

## Build

### Distrobox

Enter the container, then run:

```sh
cmake --build /home/deck/git/emptyepsilon-compile/EmptyEpsilon/_build_steamos
```

### Podman

Run:

```sh
podman run --rm \
    -v /home/deck/git/emptyepsilon-compile:/home/deck/git/emptyepsilon-compile \
    -w /home/deck/git/emptyepsilon-compile \
    registry.gitlab.steamos.cloud/steamrt/steamrt4/sdk:latest \
    cmake --build /home/deck/git/emptyepsilon-compile/EmptyEpsilon/_build_steamos
```

## Install

### Distrobox

You can exit the distrobox and move the game from `_build_steamos` to your desired path. You can also run the `cmake --install` command:

```sh
cmake --install /home/emptyepsilon
```

### Podman

The install prefix must be a path that is also a container mount, or the files land in the container's own filesystem and disappear. Mount the destination and use `/out` as the prefix:

```sh
mkdir -p /home/deck/ee_steam_native
podman run --rm \
    -v /home/deck/git/emptyepsilon-compile:/home/deck/git/emptyepsilon-compile \
    -v /home/deck/ee_steam_native:/out \
    registry.gitlab.steamos.cloud/steamrt/steamrt4/sdk:latest \
    cmake --install /home/deck/git/emptyepsilon-compile/EmptyEpsilon/_build_steamos --prefix /out
```

## Troubleshooting

- **`GLIBC_2.43 not found`**: The EmptyEpsilon binary was likely built outside the Steam Runtime container. Rebuild per above.

  To confirm the build's `glibc` version, run:

  ```sh
  readelf --version-info /home/deck/git/emptyepsilon-compile/EmptyEpsilon/_build_steamos/EmptyEpsilon |
      grep -oE "GLIBC_2\.[0-9]+" | sort -Vu | tail -1
  # outputs GLIBC_2.38 if built on steamrt4 v4.0
  ```
- **Install appears empty**: If using podman, the install prefix wasn't a mounted path, so files went into the container's filesystem. Mount the target dir and use `--prefix /out`.
- **`Permission denied` writing build dir**: Podman was passed `--user 1000:1000`. Run as the container root, which rootless podman maps to the host user.
