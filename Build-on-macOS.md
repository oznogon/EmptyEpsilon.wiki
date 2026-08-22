# Build ‐ macOS

Be sure to check [[Build]] for generic instructions.

EmptyEpsilon supports building on both Intel and M-series ARM (M1, M2, etc.) architectures.

If you're building and running EmptyEpsilon locally for development purposes, follow the instructions in the ["Basic app target"](#basic-app-target) section.

If you intend to build a DMG for distribution to players that includes all necessary dependencies, follow the instructions in the ["DMG packaging"](#dmg-packaging) section.

## Basic app target

The result of these steps builds a standard macOS `.app`, but might require external dependencies.

1. Install XCode:

   ```sh
   xcode-select --install
   ```
1. Install the [Homebrew](http://brew.sh/) package manager to install some dependencies before compiling EmptyEpsilon.
1. Install `cmake` to compile your code. You can also install `git` via `brew` if necessary, and `openssl` if optionally building `WITH_SSL=ON`, for instance for Philips Hue V2 support.

   ```sh
   brew install cmake openssl
   ```
1. Create a new directory named `emptyepsilon-compile` where the game sources will be fetched, and download SeriousProton (game engine) and EmptyEpsilon (the actual game).

   ```sh
   mkdir -p emptyepsilon-compile && cd emptyepsilon-compile
   git clone https://github.com/oznogon/SeriousProton.git
   git clone https://github.com/oznogon/EmptyEpsilon.git
   ```

   If you're building a specific release of EmptyEpsilon, remember to checkout the correct tag in _both_ repositories as mentioned in the generic [[Build]] instructions!
1. Configure the build.

   ```sh
   cmake -S EmptyEpsilon -B EmptyEpsilon/_build -G Ninja \
       -DCMAKE_INSTALL_PREFIX=. \
       -DCMAKE_POLICY_VERSION_MINIMUM=3.5 \
       -DCPACK_GENERATOR=DragNDrop \
       -DWITH_SSL=ON
   ```
1. Build the game with the `install` target, which copies necessary assets into the `.app` bundle.

   ```sh
   cmake --build EmptyEpsilon/_build --target install
   ```
1. Sign the game's code:

   ```sh
   codesign --force --deep --sign - EmptyEpsilon/_build/EmptyEpsilon.app
   ```

Once it's built, you can open the game by:

- Double-clicking the app bundle from Finder
- Running it from the terminal:

  ```sh
  EmptyEpsilon.app
  ```
- Using `open` to run it with arguments:

  ```sh
  open EmptyEpsilon/_build/EmptyEpsilon.app --args server_scenario=scenario_00_basic.lua
  ```

To output log information to a terminal window, run the executable from within the bundle:

```sh
cd EmptyEpsilon.app/Contents &&
MacOS/EmptyEpsilon
```

Game assets, including models, scripts, and music, are stored within the bundle at `EmptyEpsilon.app/Contents/Resources/`. The [[Preferences file]] is saved to `~/.emptyepsilon/options.ini`.

> **NOTE:** The compiled app still requires SDL3 libraries, such as the Homebrew `sdl3` package, to be installed locally. See [DMG packaging](#dmg-packaging) to add SDL3 to the app bundle.

If using the VSCode IDE, intellisense can be achieved for most files using the following `.vscode/settings.json` file:

```json
{
  "editor.formatOnSave": false,
  "C_Cpp.default.includePath": [
    "${workspaceFolder}/src",
    "${workspaceFolder}/src/**",
    "${workspaceFolder}/../SeriousProton/src",
    "${workspaceFolder}/../SeriousProton/src/**",
    "${workspaceFolder}/_build/_deps/glm-src"
    ],
}
```

### Targeting a minimum OS X/macOS version (optional)

To aid compatibility with specific older versions of OS X/macOS, use the `MACOSX_DEPLOYMENT_TARGET` environment variable to set a minimum Mac OS X/macOS target version. Setting this lower than 10.15 (EE's default since may 2021) might cause problems when compiling with newer versions of XCode, and SDL3 does not support targeting OS X 10.5 and older.

You can also set this in EmptyEpsilon's `CMakeLists.txt`, around the top:

```cmake
set(ENV{MACOSX_DEPLOYMENT_TARGET} "11.0")
```

## DMG packaging

> TODO: SDL image bundling might no longer be necessary now that it's vendored.

> TODO: If necessary, replace `hdiutil` with `diskutil image` for macOS 27. https://lapcatsoftware.com/articles/2026/8/7.html

Since May 2021, EE supports packaging a DMG directly through CMake that contains all necessary dependencies for distribution to players.

1. Install the [Homebrew](http://brew.sh/) package manager to install some dependencies before compiling EmptyEpsilon.
1. Install `cmake` and `ninja` to be installed, which you can do via homebrew:

   ```sh
   brew install cmake ninja
   ```
1. Create a folder to put all of your EmptyEpsilon files. For example, `~/Documents/emptyepsilon-compile`
1. Download SDL3
   - To generate a DMG package, you *cannot use the sdl3 package from homebrew!*. Relocatable packages require Frameworks, which homebrew does not install.

   > **NOTE:** Frameworks and homebrew-installed libraries for SDL3 should not be installed simultaneously. However, brew's `sdl3` package might be installed as a dependency of other homebrew packages, particularly `ffmpeg`. If you have issues building EmptyEpsilon, you might need to remove all such homebrew package dependencies so you can remove the `sdl3` package.

   1. Create a folder to put your SDL3 `.dmg` file. For example, `~/Documents/emptyepsilon-compile/SDL3-dmg`
   1. [Download the official SDL3 DMG release](https://github.com/libsdl-org/SDL/releases) and save it in `~/Documents/emptyepsilon-compile/SDL3-dmg`.
1. Open a terminal and change directories to `~/Documents/emptyepsilon-compile/SDL3-dmg`
1. Run the following:

   ```sh
   # Update the following version number to the version you downloaded
   cd ~/Documents/emptyepsilon-compile/SDL3-dmg
   export SDL3_VERSION=3.4.12
   hdiutil attach SDL3-${SDL3_VERSION}.dmg
   ```
1. Clone a copy of the [EmptyEpsilon](https://github.com/oznogon/EmptyEpsilon) and [SeriousProton](https://github.com/oznogon/SeriousProton) source code in `~/Documents/emptyepsilon-compile`:

   ```sh
   cd ~/Documents/emptyepsilon-compile
   git clone https://github.com/oznogon/SeriousProton
   git clone https://github.com/oznogon/EmptyEpsilon
   ```
1. Decide which version of EmptyEpsilon you'd like to compile. Check out the appropriate git tag:

   ```sh
   cd ~/Documents/emptyepsilon-compile/SeriousProton
   git checkout EE-2024.12.04
   cd ~/Documents/emptyepsilon-compile/EmptyEpsilon
   git checkout EE-2024.12.04
   ```
1.  Create a `sdl3-config.cmake` file which targets the framework. Save it as `~/Documents/emptyepsilon-compile/sdl3-config.cmake`
    - ```sh
      # sdl2-config.cmake

      # By default, hdiutil will attach to /Volumes/SDL3
      set(_SDL3_mountpoint /Volumes/SDL3)
      find_library(SDL3_LIBRARIES SDL3 PATHS "${_SDL3_mountpoint}")
      find_path(SDL3_INCLUDE_DIRS SDL.h PATHS "${SDL2_LIBRARIES}" PATH_SUFFIXES Headers)
      se3(SDL3_FRAMEWORK_PATH "${_SDL3_mountpoint}/SDL3.framework")
      set(SDL3_INCLUDE_DIR  "${SDL3_FRAMEWORK_PATH}/Headers")
      set(SDL3_INCLUDE_DIRS "${SDL3_INCLUDE_DIR};${SDL3_FRAMEWORK_PATH}")
      ```
10. Change directories to your EmptyEpsilon source code directory:
    - ```sh
      cd ~/Documents/emptyepsilon-compile/EmptyEpsilon
      ```
11. Run the following commands:
      1. ```sh
         # Run this from your EmptyEpsilon source code directory: ~/Documents/emptyepsilon-compile/EmptyEpsilon

         SDL3_CONFIG_DIR=..
         ```
      2. ```sh
         # Run this from your EmptyEpsilon source code directory: ~/Documents/emptyepsilon-compile/EmptyEpsilon
         
         # Be sure to update `DCPACK_PACKAGE_VERSION_MAJOR`, `DCPACK_PACKAGE_VERSION_MINOR`,
         # and `DCPACK_PACKAGE_VERSION_PATCH` to match the version number you've selected to compile

         cmake -G Ninja \
            -DCMAKE_BUILD_TYPE:STRING=RelWithDebInfo \
            -DCPACK_GENERATOR:STRING=DragNDrop \
            -DSDL3_DIR:PATH=$SDL3_CONFIG_DIR \
            -DSERIOUS_PROTON_DIR=../SeriousProton \
            -DWITH_SSL=ON \
            -DCPACK_PACKAGE_VERSION_MAJOR=2024 \
            -DCPACK_PACKAGE_VERSION_MINOR=08 \
            -DCPACK_PACKAGE_VERSION_PATCH=09 \
            -B _build
         ```  

      3. ```sh
         # Run this from your EmptyEpsilon source code directory: ~/Documents/emptyepsilon-compile/EmptyEpsilon

         cmake --build _build --target package --parallel
         ```
12. If compilation finishes successfully, you should have an EmptyEpsilon `.dmg` in your `~/Documents/emptyepsilon-compile/EmptyEpsilon/_build/` directory, that can be used to install the game or shared with others.

# Troubleshooting

If you're building a Steam variant (with `-DSTEAMSDK`), see [[Build with Steam support]] for macOS-specific issues, including the "Invalid platform" launch error, the `steam_appid.txt` requirement, and Steam API initialization and shutdown ordering.

If the build fails with an error about the freetype framework being missing:

```
CMake Error at /usr/local/Cellar/cmake/3.22.1/share/cmake/Modules/BundleUtilities.cmake:458 (message):
  otool -l failed: 1

  error: /Library/Developer/CommandLineTools/usr/bin/otool-classic: can't
  open file: @rpath/../Frameworks/freetype.framework/Versions/A/freetype (No
  such file or directory)
```

You may need to install it using homebrew, and also manually link it to a path being searched during the build:

```sh
brew install freetype
ln -s /usr/local/lib/freetype.framework /Library/Frameworks/
```

If this still doesn't work, you may need to specify the homebrew path as a `CMAKE_PREFIX_PATH` when running the `cmake --build` command:

```sh
CMAKE_PREFIX_PATH=/usr/local/lib/freetype.framework cmake --build _build --target package --parallel
```

This might build the DMG, but the resulting app might still fail with a missing freetype library error, in which case ?? please help
