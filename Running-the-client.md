# Getting the .NET framework runtime

You may need the [.NET 4.8 runtime](https://dotnet.microsoft.com/download/dotnet-framework/net48) to run the binaries.

# Getting levels ready to play

After setting it up in the IDE, you need to do a few things _temporarily_ to run the game.

1. **Choose the files you want to run** with `-f` (or `--file`), example:

```bash
Client.exe -f DOOM2.WAD C:\MyWads\something.wad
```

_Note:_ If you get a permission denied, make sure `Read-Only` is not set on the file permissions if you are on Windows. This will be fixed soon and is at the time of writing a tracked issue on this repository.

2. **Pick a level to warp to** (_temporary, when we have a console you can just type 'map MAP01'_)

```bash
Client.exe -f DOOM2GL.WAD C:\MyWads\something.wad --warp 1
```

As of writing there is no console for warping, that will be fixed likely within 7-8 days of writing this entry