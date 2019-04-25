# Developer Frequently Asked Questions

* [Finding all the command line arguments](#Command-Line-Arguments)
* [Adding logging](#Adding-Logging)
* [How to get wads/pk3s loaded and indexed](#Getting-Archives-Loaded)

## Command Line Arguments

The command line arguments are located in the utility folder within the CommandLineArgs class. All the fields are documented with what kind of options are available. The library currently in use will make the fields annotated by `[Option]` attribute use the lower case version of the field name. It will also print out every command line argument option if you pass something wrong to it, so that's another way to view all the options.

## Adding Logging

At the top of each class, you can add:

```cs
private static readonly Logger log = LogManager.GetCurrentClassLogger();
```

Which will enable logging with stuff like `log.Info("Path is {0}", path);` to be used.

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
    Wad loadedWad = wad.Value;
    // Use me!
else
    log.Error("Failed to load wad from {0}", path);
```

The above however is primitive in the sense that it will not do any entry indexing and you will instead just have a bunch of entries on your hands. It would be up to you to get everything you need. If you want the entries processed into a better form then you must do the second option.

**2. Load an archive (or archives) into a project**

A `Project` is an abstract class, and it's child implementations do different things depending on what you want. For the case of it being on your local machine, we can use a `LocalProject` for that.

```cs
List<string> archivesToLoad = { ... };
LocalProject project = new LocalProject();
if (project.Load(archivesToLoad))
    // They all loaded, do stuff now with the 'project' object (ex: project.Resources...)
```

A project gives you access to all of the project components, and the cached resources in the `Resources` field. This makes it easy to get all the indexed data since everything is usually available to you within 2-3 layers of object indirection.