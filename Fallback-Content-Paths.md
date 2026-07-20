In addition to [[Modding support]], EmptyEpsilon also supports adding content to certain fallback paths. These are typically employed in [[PXE netboot]] play but can also be useful in development or for quickly adding content locally.

EmptyEpsilon loads content in a specific order when launched, and prioritizes the first files it finds in each source.

1. EmptyEpsilon first loads assets from any specified `mod` paths (see [[Modding support]]).
1. It then loads content from three default subdirectories: `resources`, `scripts`, and `packs`.

   - On Linux, the locations of these directories are either relative to where the `EmptyEpsilon` binary is being run, or are defined by the packaging or container system used to install it.
   - On macOS, these directories typically either inside the `EmptyEpsilon.app` bundle, at `EmptyEpsilon.app/Contents/Resources`.
   - In Steam installs, these directories are typically relative to the location where Steam installed EmptyEpsilon.
1. EmptyEpsilon then attempts to load content from fallback content paths:

   - `~/.emptyepsilon/resources`, `~/.emptyepsilon/scripts`, and `~/.emptyepsilon/packs`, on operating systems where the `$HOME` environment variable is defined. For example, Linux and macOS define this by default, but Windows doesn't.
   - The `resources`, `scripts`, and `packs` subdirectories of the compile-time option `RESOURCE_BASE_DIR`, if it's defined

`packs` are handled differently from other resource types; see [[Model and texture paths in PACK files]].

If a file exists at an earlier step in this list, EmptyEpsilon ignores any other files of that name and location that it finds. This means:

- a file in a `mod` overrides the same file in EmptyEpsilon's default subdirectories, and all levels below it
- that file in the default contents overrides the first fallback contents of `~/.emptyepsilon/resources...` etc., and all levels below it
- that file in the second fallback of `RESOURCE_BASE_DIR/resources...` etc. is loaded only if it doesn't exist in any higher level

If EmptyEpsilon is launched and can't find its default content directories, you can use this behavior to define your own content directories. This can be useful in development, since [[Build]]ing EmptyEpsilon from source often creates an executable binary that needs to use assets in the repository or elsewhere to run. In those situations, you can copy or symlink assets to a fallback path to run EmptyEpsilon with those assets.