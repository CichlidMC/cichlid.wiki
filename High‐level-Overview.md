# About
Cichlid is a light-weight Java mod loader. It is designed to be self-contained and compatible.

It loads as a Java Agent, so it should be usable anywhere, but it's designed to target Minecraft (primarily modern versions).

# The Cichlid Directory
Cichlid contains itself to the `cichlid` directory inside of the working directory. For Minecraft, that's `.minecraft/cichlid`. Here is where logs, mods, plugins, and installs are found.

# Plugins
Cichlid first loads plugins, which are then responsible for loading mods. Plugins are loaded from `cichlid/plugins` and all subdirectories.

Plugins have the file extension `.clp`. For example, you might have a plugin file named `MyPlugin-1.0.0.clp`. These are just jars/zips, but they're renamed to avoid users trying to run them.

Plugins have their metadata stored in `cichlid.plugin.json` in their root.

To catch mistakes, every file in this directory must be a plugin. No stray files are allowed. An error will be thrown while loading if there are any.
There are two exceptions:
- files starting with a dot (ex. `.gitignore`)
- files ending with `.disabled` (ex. temporarily disabled plugins)

# Mods
All Cichlid mods are provided by plugins in one of two ways:
- loaded specially by the plugin
- loaded from a path in `cichlid/mods`

Plugins have full control over specially added mods, and they can be pretty much anything/anywhere.

The mods directory is special, and will be scanned by Cichlid. Both files and directories are potentially mods.

In both cases, the path is provided to all plugins, and they have the option to load it as a mod. If no plugin loads a given path, then an error is thrown, just like plugin loading. This is again done to avoid mistakes. An error will also be thrown if more than one plugin tries to load the same path.

There are exceptions to mod loading as well. A path will be ignored if:
- it starts with a dot
- it ends with `.disabled`
- it is a directory, and it contains a `cichlid.properties` file that changes its behavior
  - if `load_behavior` is set to `ignored`, the directory will be entirely skipped
  - if `load_behavior` is set to `scan`, then the directory will be further scanned for more mods

Cichlid comes with some plugins built-in. By default, it can load standard jar file mods.

# Standard mods
A standard Cichlid mod is a file ending with `.clm`. Just like plugins, these are just jars/zips, renamed to avoid users trying to run them. For example, a mod might be named `MyMod-1.0.0.clm`.

Mod metadata is found in `cichlid.mod.json` in the root of the file.