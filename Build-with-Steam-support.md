**UNSUPPORTABLE AND EXPERIMENTAL. Upstream controls the Steam store listing, which prevents a fully supportable implementation.**

Building EmptyEpsilon with Steam support enables [[Steam play]] via Steam peer-to-peer (P2P) networking, so players can connect to each other's servers without port forwarding; automatic detection of Steam friends running EmptyEpsilon; Steam Rich Presence showing the player's current status; and using the player's Steam persona name as their default username.

Without Steam support, EmptyEpsilon builds and runs normally but omits these features. Steam support is optional and must be explicitly enabled during compilation.

## Requirements

In addition to the standard [[Build]], building with Steam support requires:

- The **Steamworks SDK** from Valve, which contains the Steam API headers and the platform runtime libraries (`libsteam_api`).
- The **Steam client** installed and running on your system at build or run time, so the game can initialize the Steam API and reach the Steam network.

The Steamworks SDK is distributed by Valve as a free app in Steam named *Steamworks SDK* (AppID `1026340`). To install it through Steam, add that free app to your account and install it, or download it from the [Steamworks partner site](https://partner.steamgames.com/?goto=%2Fdownloads%2Flist).

When extracted, the SDK contains a `sdk/` directory with `public/` (the Steam API headers) and `redistributable_bin/` (the runtime libraries for each platform). Point the build at that `sdk/` directory.

## Configure the build

Add `-DSTEAMSDK=/path/to/steamworks_sdk/sdk` to the usual `cmake` configuration command, where the path points at the SDK directory containing `public/` and `redistributable_bin/`. For example, if the SDK is installed at `~/Downloads/steamworks_sdk/sdk`, run:

```sh
cmake \
  -S EmptyEpsilon \
  -B EmptyEpsilon/_build_steam \
  -G Ninja \
  -DSTEAMSDK=$HOME/Downloads/steamworks_sdk/sdk
```

A successful configuration prints `Using Steam SDK at <path>`. If `STEAMSDK` is omitted or empty, CMake prints `Not using Steam SDK` and builds without Steam support.

Build as usual:

```sh
cmake --build EmptyEpsilon/_build_steam
```

## Steam build differences

- **Steam API initialization**: The game initializes the Steam API at startup and runs Steam callbacks each frame.
- **P2P networking**: The game server opens a Steam P2P listen socket alongside its normal TCP socket, and clients can connect to friends' servers through Steam's relay network.
- **Steam friends scanning**: The server browser lists Steam friends who are currently running EmptyEpsilon.
- **Rich Presence**: The player's current callsign, ship type, and crew position appear on their Steam profile.
- **Username**: If the player hasn't set a username in EmptyEpsilon, the game defaults to their Steam persona name.
- **Configuration path**: Configuration files are stored in the player's Steam user data folder rather than the default location.
- **Resource paths**: Steam builds don't set the `RESOURCE_BASE_DIR` define on Unix, so resources must be available relative to the running binary (see [Run your build](#run-your-build)).

## Platform runtime libraries

The Steam API runtime library is automatically installed next to the game binary by the build system:

- **Windows**: `steam_api.dll` (32-bit) or `steam_api64.dll` (64-bit), copied next to `EmptyEpsilon.exe`.
- **Linux**: `libsteam_api.so`, copied next to the `EmptyEpsilon` binary.
- **macOS**: `libsteam_api.dylib`, copied into `EmptyEpsilon.app/Contents/MacOS/` and linked via `@loader_path`, so it loads from inside the app bundle.

## Run your build

### Launch through Steam

The Steam build expects to run through the Steam client. When launched outside Steam on platforms where the Steam app is installable, the game attempts to restart itself through Steam (`SteamAPI_RestartAppIfNecessary`). The Steam client must be running and logged in for the Steam API to initialize; otherwise the game exits with an error.

> **macOS:** The EmptyEpsilon Steam app (AppID `1907040`) only ships Windows and SteamOS/Linux builds, so it can't be installed or launched through the Steam client on macOS, where Steam reports **"An error occurred while launching this game: Invalid platform"**. macOS Steam builds are therefore launched directly, as described below.

### Launch without the Steam client (development)

For development and testing, you can run the Steam build directly without launching through the Steam client by placing a `steam_appid.txt` file containing only the EmptyEpsilon AppID next to the game binary:

```
1907040
```

> On macOS, this file must be located inside of the app bundle, at `EmptyEpsilon.app/Contents/MacOS/steam_appid.txt`, next to the binary.

With `steam_appid.txt` in place, the game won't attempt to restart through Steam, but the Steam client must still be running and logged in so the Steam API can initialize.

### Running from the build directory

On Windows and Linux, the Steam build installs its resources next to the binary, so you can run it from the build output directory. On macOS, run the app bundle from within the build output (`EmptyEpsilon.app`), which contains the resources and the Steam dylib.

## Building for native SteamOS (Steam Deck)

To run natively on SteamOS, the binary must link against a glibc version at or below the one SteamOS ships (2.41 on current stable). Building on a host with a newer glibc, such as from a Fedora `distrobox` / `toolbox` container, produces a binary that SteamOS cannot load:

```
./EmptyEpsilon: /usr/lib/libm.so.6: version `GLIBC_2.43' not found
```

Rebuild inside Valve's Steam Runtime SDK (`sniper`) container instead, which ships glibc 2.31 that SteamOS is fully backward-compatible with.

### Prerequisites

- A development container. SteamOS ships with `distrobox`, which can use the `sniper` image:

  ```sh
  distrobox create -i registry.gitlab.steamos.cloud/steamrt/sniper/sdk sniper
  distrobox enter sniper
  ```

  Alternatively, use **Podman** (rootless) with the Valve `sniper` SDK image pulled:

  ```sh
  podman pull registry.gitlab.steamos.cloud/steamrt/sniper/sdk:latest
  ```

  The `sniper` image contains gcc 10.3, cmake 3.25, ninja, and dev packages for freetype/openssl. SDL3 is fetched from git by CMake at configure time.
- The **Steamworks SDK** (see [Requirements](#requirements)).
- A **fresh build directory**. Do **not** reuse one created on a newer-glibc host, because its objects and SDL3 were built against that newer glibc.

### Configure

Mount the source tree into the container and configure. Run as `root` inside the container. (Rootless podman maps container root to the host user, the only mapping that can write to host-owned directories.)

```sh
podman run --rm \
  -v /home/deck/git/emptyepsilon-compile:/home/deck/git/emptyepsilon-compile \
  -w /home/deck/git/emptyepsilon-compile \
  registry.gitlab.steamos.cloud/steamrt/sniper/sdk:latest \
  cmake -S /home/deck/git/emptyepsilon-compile/EmptyEpsilon \
        -B /home/deck/git/emptyepsilon-compile/build_sniper \
        -G Ninja \
        -DCMAKE_BUILD_TYPE=Release \
        -DSERIOUS_PROTON_DIR=/home/deck/git/emptyepsilon-compile/SeriousProton \
        -DSTEAMSDK=/home/deck/git/emptyepsilon-compile/sdk
```

Do **not** pass `--user 1000:1000`. Run as container root, which rootless podman maps to the host user.

If using distrobox, copy the command starting with `cmake -S`... .

### Build

```sh
podman run --rm \
  -v /home/deck/git/emptyepsilon-compile:/home/deck/git/emptyepsilon-compile \
  -w /home/deck/git/emptyepsilon-compile \
  registry.gitlab.steamos.cloud/steamrt/sniper/sdk:latest \
  cmake --build /home/deck/git/emptyepsilon-compile/build_sniper
```

If using distrobox, copy the command starting with `cmake --build`... .

### Install

The install prefix must be a path that is **also a container mount**, or the files land in the container's own filesystem and disappear. Mount the destination and use `/out` as the prefix:

```sh
mkdir -p /home/deck/ee_steam_native
podman run --rm \
  -v /home/deck/git/emptyepsilon-compile:/home/deck/git/emptyepsilon-compile \
  -v /home/deck/ee_steam_native:/out \
  registry.gitlab.steamos.cloud/steamrt/sniper/sdk:latest \
  cmake --install /home/deck/git/emptyepsilon-compile/build_sniper --prefix /out
```

If using distrobox, you shouldn't need to worry about mounts or paths. Just run the `cmake --install` command:

```sh
cmake --install /home/deck/git/emptyepsilon-compile/build_sniper
```

### Post-install steps

Unlike a regular build, the container install doesn't place `libsteam_api.so` next to the binary, so copy it manually along with the AppID file. Both are required, otherwise the Steam API exits at startup:

```sh
cp /home/deck/git/emptyepsilon-compile/sdk/redistributable_bin/linux64/libsteam_api.so \
   /home/deck/ee_steam_native/libsteam_api.so
echo "1907040" > /home/deck/ee_steam_native/steam_appid.txt
```

The binary has no RPATH, so EmptyEpsilon finds `libsteam_api.so` only when it's on `LD_LIBRARY_PATH`. A `run.sh` launcher in the install dir handles this:

```bash
#!/bin/bash
DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
exec env LD_LIBRARY_PATH="$DIR:$LD_LIBRARY_PATH" "$DIR/EmptyEpsilon" "$@"
```

```sh
chmod +x /home/deck/ee_steam_native/run.sh
```

### Verify the glibc requirement

The new binary's glibc requirement must be at or below SteamOS's glibc (2.41):

```sh
readelf --version-info /home/deck/ee_steam_native/EmptyEpsilon |
  grep -oE "GLIBC_2\.[0-9]+" | sort -Vu | tail -1
# -> GLIBC_2.30
```

### Run

From a desktop session with a display:

```sh
/home/deck/ee_steam_native/run.sh
```

On first launch, the Steam client runtime update runs once, then the game initializes the Steam API and opens the window.

### Troubleshooting

- **`GLIBC_2.43 not found`**: The binary was built outside the `sniper` container. Rebuild per above.
- **`libsteam_api.so: cannot open shared object`**: The library isn't on the search path. Use `run.sh`, or set `LD_LIBRARY_PATH` to the install directory.
- **EmptyEpsilon exits right after `Initializing Steam API` (exit 1)**: `steam_appid.txt` is missing from the install directory.
- **Install appears empty**: The install prefix wasn't a mounted path, so files went into the container's filesystem. Mount the target dir and use `--prefix /out`.
- **`Permission denied` writing build dir**: Podman was passed `--user 1000:1000`. Run as the container root, which rootless podman maps to the host user.
- The SDL3 used is a fresh checkout built inside `sniper`. Don't reuse `_deps` from a newer glibc build dir.

## macOS-specific issues

The following issues are specific to building and running Steam builds of EmptyEpsilon on macOS.

### No macOS build in the Steam store app

The EmptyEpsilon Steam app (AppID `1907040`) publishes builds only for Windows and SteamOS/Linux. The Steam client therefore refuses to install or launch it on macOS with **"An error occurred while launching this game: Invalid platform"**. This is a store/build limitation, not an issue with the local build.

Workaround: Run a locally built Steam build directly using a `steam_appid.txt` file in the same path as the binary (see [Run your build](#run-your-build)). The Steam client must still be running and logged in so the game can initialize the Steam API and reach the Steam network.

### Steam app relaunch disabled on macOS

The game normally calls `SteamAPI_RestartAppIfNecessary(1907040)` at startup to relaunch itself through Steam when launched outside it. Because the Steam app has no macOS build, that relaunch always fails and would terminate the game before it can run. `initSteamAPI()` in `SeriousProton/src/engine.cpp` therefore skips the restart on `__APPLE__` and relies on `steam_appid.txt` instead. Other platforms keep the restart so store builds relaunch through Steam when launched outside it.

Workaround: Place `steam_appid.txt`, containing only the app ID `1907040`, in `EmptyEpsilon.app/Contents/MacOS/`.

### Configuration path in the Steam user data folder

With Steam initialized, `initConfiguration` stores configuration files in the Steam user data folder instead of `~/.emptyepsilon`. For example, on macOS that location is:

```
~/Library/Application Support/Steam/userdata/<Steam user ID>/1907040/local/
```

### Steam runtime dylib

On macOS the Steam API runtime is `libsteam_api.dylib`. The build links it via `@loader_path` and copies it into `EmptyEpsilon.app/Contents/MacOS/` (both from the build tree and at install time), so it loads from inside the app bundle. If you move or re-sign the app bundle, keep the dylib next to the binary.

## Related pages

- [[Steam play]] for how players connect to each other using Steam Networking.
- [[Discord Rich Presence integration]] for a similar optional integration with Discord.
