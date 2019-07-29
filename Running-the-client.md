# Getting the .NET framework runtime.

You may need the [https://dotnet.microsoft.com/download/dotnet-framework/net48](.NET 4.8 runtime) to run the executable.

# Getting levels ready to play

After setting it up in the IDE, you need to do a few things _temporarily_ to run the game.

1. **Build GL nodes for the levels you want to run.** _This is temporary_ until the new BSP builder comes back online. Unfortunately you have to do this annoying step, which is to download [glBSP](http://glbsp.sourceforge.net/download.php), open it, run it on your wads that have maps (ex: use DOOM2.WAD) and write to a new file with the options (Build Mode) at the top left having the 'GL nodes only' button selected. Make sure to set the `Output` to something different, you don't want to overwrite your iwad (it'll warn you if you try to do that though). For example I would have my `Input` being _DOOM2.WAD_ and my `Output` being _DOOM2GL.WAD_. You will want to use the compiled GL version as your file.

2. **Choose the files you want to run** with `-f` (or `--file`), example:

```bash
Client.exe -f DOOM2GL.WAD something.wad
```

3. **Pick a level to warp to** (_temporary, when we have a console you can just type 'map MAP01'_)

```bash
Client.exe -f DOOM2GL.WAD something.wad --warp 1
```