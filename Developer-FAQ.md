# Developer Frequently Asked Questions

* [Finding all the command line arguments](#Command-Line-Arguments)
* [Adding logging](#Adding-Logging)
* [How to get wads/pk3s loaded and indexed](#Getting-Archives-Loaded)
* [Getting specific entries in a project](#Getting-Entries-In-A-Project)
* [How to iterate over entries in an archive](#Archive-Entry-Iteration)
* [How do I get a map to load?](#Getting-Maps-To-Load)

## Command Line Arguments

The command line arguments are located in the utility folder within the CommandLineArgs class. All the fields are documented with what kind of options are available. The library currently in use will make the fields annotated by `[Option]` attribute use the lower case version of the field name. It will also print out every command line argument option if you pass something wrong to it, so that's another way to view all the options.

For example, a field like:

```cs
[Option]
public bool CompatMode { get; } = false;
```

will allow a user to have a command line argument of `--compatmode` which will be set to true if present in the current object.

## Adding Logging

At the top of each class, you can add:

```cs
private static readonly Logger log = LogManager.GetCurrentClassLogger();
```

Which will enable logging with stuff like `log.Info("Path is {0}", path);` to be used. You _must not_ do interpolation on the string like `log.Info($"Path is {path}");` because that will cause string building to occur at runtime. Instead if you use placeholders like in the first example, messages that aren't logged (ex: debug, trace) will not have redundant creation for something we won't even log anyways.

In terms of logging levels, they are as follows:

| Type  | Description |
| ------------- | ------------- |
| Fatal  | Indicates that the application is terminating. |
| Error | For an error with a major operation that the user should be forcefully made aware about. An example of this is requesting a project to load and something fails. |
| Warn | For things that indicate problems that the user should know, but does not require action. An example of this would be a texture being malformed and unable to be loaded when playing in the engine in a world. |
| Info | Standard messages. |
| Debug | Things for debugging only. |
| Trace | Only should be used when doing a temporary debugging session and are planned to be removed at some point. |

## Getting Archives Loaded

You can do one of two things:

**1. Load it as a standalone archive**

```cs
Expected<Wad, string> wad = Wad.FromFile(path);
if (wad)
    Wad loadedWad = wad.Value; // Use me!
else
    log.Error("Failed to load wad from {0}", path);
```

The above however is primitive in the sense that it will not do any entry indexing and you will instead just have a bunch of entries on your hands. It would be up to you to get everything you need. If you want the entries processed into a better form then you must do the second option.

**2. Load an archive (or archives) into a project**

A `Project` is an abstract class, and it's child implementations do different things depending on what you want. For the case of it being on your local machine, we can use a `LocalProject` for that.

```cs
List<string> archivesToLoad = { "C:\MyFiles\MYWAD.WAD", "C:\MyFiles\stuff.pk3" };
LocalProject project = new LocalProject();
if (project.Load(archivesToLoad))
    // They all loaded, do stuff now with the 'project' object (ex: project.Resources...)
```

A project gives you access to all of the project components, and the cached resources in the `Resources` field. This makes it easy to get all the indexed data since everything is usually available to you within 2-3 layers of object indirection.

## Getting Entries In A Project

There are a few ways you can do this. Ask yourself which of the following questions suit you.

_1. Do I want a specific entry by name (ex: `PLAYPAL`) which is going to get priority over all the other entries with the same name?_

You can look it up from a project with `project.FindEntry("PLAYPAL")` or `project.FindEntryAs<PaletteEntry>("PLAYPAL")`.

_2. Do I want an entry from an archive?_

If you want it from a specific archive instead of the entire project, you have to get the component that wraps the archive. If you are for example only loading one wad file, then it will be the first project component in the `Components` list for a project. You can access that with this unsafe code follows.

```cs
project.Components[0]
```

_3. Do I want something that is tracked in an archive? Like `DECORATE` or `SNDINFO`? I only want the latest version of them for some archive_

Similar to the above, some of these fields are tracked already so you don't have to go searching for it with `project.Components[0].FindEntry(...)`. One way of getting these are:

```cs
project.Components[0].ResourceCache.DefinitionEntries.Decorate
```

## Archive Entry Iteration

The `Archive` class implements `IEnumerable<Entry>` so you can use it in a `foreach` loop. It will skip directories and archives (but will not skip the entries in an archive, so you will get all of them recursively!) and only give you the entries for the archive.

```cs
foreach (Entry entry in archive)
    // Do stuff with entry
```

This will visit everything _recursively_ so it will go to all the entries inside nested archives and folders.

* _I can't tell when I enter archives because the `EntryPath` is no longer correct, it only is relative to the top of the archive it belongs to!_

This needs further discussion on if we want to append the full path to everything or not.

* _But I want access to the directories and archives, I need to visit every entry!_

`Archive` inherits from `DirectoryEntry`, which means it exposes the `Folders` field and the `Entries` field. You can also use a `foreach` loop over them. This will give you everything you want, but you will be responsible for recursion. An example of this might be:

```cs
Archive archive = ...;

foreach (Entry entry in archive.Entries)
    // All the top level entries in the archive
foreach (DirectoryEntry directoryEntry in archive.Folders)
    // Recurse on directoryEntry.Entries and directoryEntry.Folders
```

* _Why can't I just foreach and get dictionaries and archives in my iteration?_

You could write your own iterator and place it in the `Entries/Tree/Archive/Iterator/` folder. It'd probably be easy to write your own and place it in there if you want it to do this (and might be a good TODO task!)

## Getting Maps To Load

There's a few steps towards getting your maps to load. There's two ways of doing it.

_1. Open the archive with a project and grab the map you want from either the project, or a project component_

```cs
// Gets the most recent 'map01' map
Project project = new LocalProject(filesHere);
Optional<ValidMapEntryCollection> map = project.GetMap("MAP01");
if (map)
    // Map exists, you can use it now to get the LINEDEFS, SIDEDEFS, NODES, ...etc entries
```

_2. Find the raw map entry by archive iteration_

```cs
// Gets the most recent 'map01' map
Archive archive = ...;
foreach (MapEntryCollection mapEntryCollection in new ArchiveMapIterator(archive))
    // You have a raw map that may be corrupt! Use at your own risk!
```

Remember that this is a `MapEntryCollection`, not a `ValidMapEntryCollection` which means that there's no guarantee the data you get is valid. You will need to convert it to a valid map entry collection with:

```cs
Optional<ValidMapEntryCollection> map = ValidMapEntryCollection.From(mapEntryCollection);
if (map)
    // No corruption! Ready to use map.Value
```

This means that the map data is all valid and you can safely use it without running into exceptions. You should never use a `MapEntryCollection` unless you know exactly what you are doing because there are no invariants associated with it.