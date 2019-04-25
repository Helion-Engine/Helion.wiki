# Developer Frequently Asked Questions

* [Finding all the command line arguments](#Command-Line-Arguments)
* [Adding logging](#Adding-Logging)

### Command Line Arguments

The command line arguments are located in the utility folder within the CommandLineArgs class. All the fields are documented with what kind of options are available. The library currently in use will make the fields annotated by `[Option]` attribute use the lower case version of the field name. It will also print out every command line argument option if you pass something wrong to it, so that's another way to view all the options.

### Adding Logging

At the top of each class, you can add:

```cs
private static readonly Logger log = LogManager.GetCurrentClassLogger();
```

Which will enable logging with stuff like `log.Info("Path is {0}", path);` to be used.

In terms of logging levels, they are as follows:

| Logging type  | Description |
| ------------- | ------------- |
| Fatal  | Indicates that the application is terminating. |
| Error | For an error with a major operation that the user should be forcefully made aware about. An example of this is requesting a project to load and something fails. |
| Warn | For things that indicate problems that the user should know, but does not require action. An example of this would be a texture being malformed and unable to be loaded when playing in the engine in a world. |
| Info | Standard messages. |
| Debug | Things for debugging only. |
| Trace | Only should be used when doing a temporary debugging session and are planned to be removed at some point. |