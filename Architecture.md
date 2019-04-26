# Architecture

* [Main Goals](#Main-Goals)
* [No Nulls Returned Anywhere](#Null-Never-To-Be-Returned)
* [Optional/Expected](#Optional-And-Expected)
* [UpperString Class](#UpperString-Class)
* [Archive And Entries](#Archive-And-Entries)
* [Entry Classification](#Entry-Classification)
* [Project And Components](#Project-And-Components)
* [Online Collaboration](#Online-Collaboration)
* [Config Callbacks](#Config-Callbacks)
* [What Every Folder Is Responsible For](#What-Every-Folder-Is-Responsible-For)

## Main Goals

Every topic listed here has had great thought put into it and almost certainly has been redone anywhere from 3-6x over the past 2-3 years. All of them some a particular problem or are a great way to modularize the application so that each class follows the [SOLID principles](https://en.wikipedia.org/wiki/SOLID).

## Null Never To Be Returned

Nulls are explicitly banned from being returned **and** passed to parameters, unless an argument makes an optional argument have a default value of null. All code should assume that every object is properly allocated. Having to do null pointer checks everywhere adds a significant amount of noise to the code and for no gain. As of C# 8.0, we will move to no-nullable types to make this an enforced rule.

However in the mean time, nulls are not allowed anywhere except the one place above. To represent an element that is missing, you should use either `Optional` or `Expected` as seen below.

## Optional And Expected

#### Optional

While it is a ['Maybe monad' from category theory](https://en.wikipedia.org/wiki/Monad_(functional_programming)#The_Maybe_monad) which comes up in functional programming, modern OOP/procedural languages have started adding the `Optional` class to their standard library. As of writing it doesn't appear to be in the C# standard library (but is in many other languages right now!), so two classes were created to fill in this wrapper type. These are `Optional<>` and `Expected<,>`.

**Optional** is a generic class that either holds a value or does not. It's purpose is to signify explicitly that an operation can fail, and if it does then the reasoning is obvious. For example, getting a value from a map that returns an empty optional means that the key is not present. This replaces the need for using null as a return value and also helps avoid making constructors that are 'half complete'.

This has effectively stopped `NullPointerException`s and odd crashes in code when a value is not present in a library by forcing the author to check the result. The consequence of this is more robust code and clearer intent.

Usage is simple:

```cs
Optional<int> result = SomeCalculationThatCanFail();
if (result)
    DoSomethingWith(result.Value);
```

Which is also equal to the following

```cs
if (result.HasValue)
    // ...
```

but typing that out all the time would be very annoying, so the implicit bool operator was overloaded. Because of this, it is highly frowned upon to write the latter one above.

To create an empty result, you would call

```cs
Optional<int>.Empty()
```

but _preferably_ you'd use the non-generic helper class like so:

```cs
Optional.Empty
```

and it will generate an empty optional for the generic type. Sometimes you can't use the shorter version (in particular, when ternary is involved) so the explicit generic version of `Empty()` exists to help you there.

Further, to facilitate functional programming and allowing some really neat things to be done or chained, there is the ability to map it from one optional to another. Suppose an integer was returned and you wanted to convert it into an optional string and return that. Your code would look like:

```cs
Optional<String> Func()
{
    Optional<int> result = SomeCalculationThatCanFail();
    if (result)
        return new Optional<string>(AnotherFunc(result.Value));
    else
        return Optional.Empty;
}
```

However we can instead do this:

```cs
Optional<String> Func()
{
    return SomeCalculationThatCanFail().Map(AnotherFunc);
}
```

A lot of the methods on the `Optional` class allow for chaining, which means if anything fails along the way it'll keep passing the empty optional result along to the end, but if you have the result then it'll continue processing it. This significantly reduces the amount of code, for example:

```cs
Optional<Obj> someObj = MakeSomeExpensiveObject();
if (!someObj)
    return Optional.Empty;

Optional<string> someName = SomethingWithObject(someObj.Value);
if (!someName)
    return Optional.Empty;

Optional<int> result = OneMore(someName.Value);
return result ? result.Value : 0;
```

becomes

```cs
return MakeSomeExpensiveObject().Map(SomethingWithObject).Map(OneMore).ValueOr(0);
```

There are a lot of very useful methods in `Optional`, of which these are some:

- `Map<V>(func)` takes a function that converts the optional to another type (ex: `Optional<A> -> Optional<B>`), or if the value is missing in the optional then it'll return an empty optional.
- `MapValueOr(func, defaultVal)` converts an optional with a value into another value of another type, or returns the default value if the optional is empty. This is for converting it into a concrete value.
- `Then(func, elseFunc)` calls `func` if the optional has a value, or else calls `elseFunc` if empty. If no `elseFunc` is provided, then it does nothing if the optional is empty.
- `ValueOr(value)` returns either the value in the optional, or the argument if the optional is empty.
- `ValueOr(func)` returns either the value in the optional, or calls the function provided to get a new value. This will be lazily called, so you don't have to worry about the function being invoked if the optional has a value.

Also as a convenience, you can return values without needing to construct an optional (to save you typing):

```cs
Optional<int> Func()
{
    return 5;
}
```

The above does allow you to return `null` and it will create an empty optional, but we use the explicit `Optional<Class>.Empty()` (or better, `Optional.Empty`) because if the function is ever changed to an a non-optional type (like the return type goes from `Optional<T>` to just `T`), compilation will fail and the developer will be alerted to this... but if we started using `return null;` everywhere then the compiler would not catch this and would allow `null` to sneak into the codebase. This may not be an issue though when we migrate to C# 8.

#### Expected

There are times when you want to return something as an 'error' result. This is what `Expected` is for. For probably all of the code so far, the error type that is returned is a `string`, similar to:

```cs
Expected<Map, string> = GetMap("MAP01");
```

There is not much more that needs to be said because `Optional` above covers all of the methods that are on this class as well. The only thing you need to know is that you can return by either error type or result type, so this is fair game:

```cs
Expected<int, string> Something()
{
    if (someVar == 2)
        return 5;
    else
        return "oh no!";
}
```

This means you should not be using the same error type as the result type. There is not a known use case right now where the error type is the same as the return type, and it likely would be the case that the above would be a compilation error without it being able to resolve which implicit constructor to call.

For usages, since this is essentially `Optional` with a reason for failure, the result tends to almost always be a string that is logged. To access the error value (if it exists), you use `expected.Error`. The class also has the `expected.HasValue` property. Accessing the wrong value will probably give a null value and cause something very bad to happen if you try using that.

## UpperString Class

A lot of references are made through strings that need to be upper case. Having an invariant that makes sure the strings being passed around are upper case helps avoid a ton of "need to .ToUpper()" this to be safe. From the C++ codebase, there were a significant amount of upper string safety nets built in which have been able to be eliminated. By this I mean there were many redundant upper string conversions calls to stuff that was already an uppercased string, but for safe programming practice it had to be assumed it could accidentally be lower. This did in fact show up in the profiler a little bit, so I carried the fix with me to C#.

This class allows easy assignment of a string and passing it around without ever needing to call ToUpper:

```cs
string s = "some string";
UpperString upper = s;
UpperString literal = "hello";
```

This becomes a big help with respect to the renderer where a lot of string references are made that now use `UpperString`.

A primary reason this was created as well is that there are mistakes in certain core archives that have all upper case texture names, but sometimes a map has a lower case texture name as a mistake. This has led to some frustrating bug hunting only to find it was because the engine code didn't sanitize the strings. After using this class, there will be no need to worry about this anymore as all lump names are set to `UpperString`.

## Archive And Entries

For the purposes of this software, an `Entry` is a lump in a wad file, or a zip entry inside of a zip file (or PK3 file). 

For software purposes, an `Entry` is also an abstract wrapper around a byte array but offers more functionality than just being a glorified data container. Entries contain more information like what namespace they are in (ex: Global, Textures, Sprite, etc), the `EntryPath` to their location (which is a folder list, name, and extension container), and a series of other helpful methods for safe data transformation and compilation into wad/pk3's when writing to the hard drive.

The `Entry` class is an abstract base class for every other entry type in existence. The inheritance tree however is almost always 1 layer deep, so there's no massive hierarchies to traverse.

The only exception to this rule is the `DirectoryEntry`, which is the only entry type that contains child directories and other entries. This makes a directory equivalent to a node in an directed acyclic n-ary tree. A directory entry does not contain any data, its only role is to represent a folder in a PK3 hierarchy.

Finally, an `Archive` is what a PK3 or wad file is. It inherits from `DirectoryEntry` because it is a directory. This makes the Archive a 'top level' root node in any entry tree. However archives can be children to other archives, but for the purposes of this project we will have every entry tree always be rooted by an `Archive` object.

The hierarchy is as follows:

```
 +-------+
 | Entry |
 +-------+
     |
     +----------------+------------+------------+------... etc
     |                |            |            |
 +-----------+   +---------+   +-------+   +---------+
 | Directory |   | Palette |   | Image |   | Sndinfo |
 |   Entry   |   |  Entry  |   | Entry |   |  Entry  |
 +-----------+   +---------+   +-------+   +---------+
     |
 +---------+
 | Archive |
 +---------+
     |
     +---------+
     |         |
  +-----+   +-----+
  | Wad |   | PK3 |
  +-----+   +-----+
```

Every entry in an `Archive` needs to have their own entry type. In the event that we cannot figure out what type it is, it is created as an `UnknownEntry`, which is our catch-all when we don't know.

#### Archives are considered an 'entry' instead of a 'directory'

Since archives in other resource editors are treated as an entry instead of a directory, that means that they will be placed under the `directoryEntry.Entries` list instead of the `directoryEntry.Folders` list. Unfortunately this means that if you want to recursively traverse all the child entries, you need to go through all the child directory entries for a directory, and also scan through the child entries as well in case there are any archives.

Finally, it is an error for a wad to have one or more `DirectoryEntry` elements in it. Nothing strictly enforces this right now, but any saving/compilation of a wad file with any directory entries will have to alert the user that it cannot properly save, and will lose data in doing so (or flatten any child directories into the main wad directory).

## Entry Classification

When an `Archive` is created (which is done from `Wad.FromFile(...)` or `Wad.FromData(...)`, same for `Pk3`) it has to have its entries classified. These are done through an `EntryClassifier` which has a job of going through every lump/zip-entry and figuring out exactly what type it is and then creating the appropriate entry type for it. This means when it comes across a chunk of data that is a SIDEDEFS lump, it spits out a `SidedefsEntry`, or if it runs into a png image, it returns an `ImageEntry`.

Classification is pretty simple, it just checks some common resource namespaces, then looks up common names, then extensions, and then tries some final few tricks to see if it can pin it to a known type before settling on an unknown type.

However in the future we will likely need multiple entry classifiers. Right now we only have one implementation of the entry classifier, but when we get around to server support we will not want to classify everything. For example, a server does not need to decode the image because it never renders anything. It is a complete waste of time to even bother with anything image related. In the future we'd rather have a second implementation that skips entries and classifies them as an `UnknownEntry` so that it isn't read by the constructor implementation. Zandronum did something like this for file loading and it made the processing time of wad/pk3 files almost instant for a server!

## Project And Components

It is required to have read and understand the [Archive And Entries](#Archive-And-Entries) section before reading this, as it is both the most critical part of the software application, and also built on top of archives and entries.

In an attempt to keep the code modular and follow the [single responsibility principle](https://en.wikipedia.org/wiki/Single_responsibility_principle), there needed to be _something_ that cached all the data inside of an `Archive`. Bundling all of this cached information into the `Archive` class made it do way too much, so that needed to be extracted out and put into its own class. We also wanted some way to track metadata with an `Archive`, like who is the author of the file and when they made it and a bunch of other things that will be described soon. This led to the idea of a `Project` and a `ProjectComponent`.

In short, a `Project` is a collection of `Archive`s. More informally, a `Project` is a glorified collection of PK3/wad files. It's more complex than that but seeing it as a structurally ordered series of archives is its primary purpose.

In the paragraph earlier we were talking about the concept of all this cached data and version information that we didn't put inside of an `Archive` because it bloated the class definition. All of this extra stuff and the archive itself belong to what is called a `ProjectComponent`.

Each `Project` is made up of zero or more `ProjectComponent`s. To make this visual, lets assume we're going to make a project from A.wad, B.pk3, and C.pk3. Loading all of them would look like this:

```
Project
|
+-------------------+----------------------+
|                   |                      |
ProjectComponent    ProjectComponent       ProjectComponent
|                   |                      |
Archive (A.wad)     Archive (B.pk3)        Archive (C.pk3)
|                   |                      |
+LUMPA              +Maps----+MAP01.WAD    +LICENSE.TXT
+LUMPB              +hi.txt  +MAP02.WAD
+LUMPC              +yes.txt +MAP03.WAD
+LUMPD                       +MAP04.WAD
```

The project is more than just a collection of archives, it also tracks the data and caches them for easy access, and allows listeners to register for events. There is a lot of things that are managed by a `Project` object, and it has to manage them without becoming a hyper-inflated god object. For this reason, a project object has a series of managers under it (like an ImageManager, SpriteRotationManager, etc) for the lack of a better suffix. All of these are responsible for maintaining the most recent state when new entries are added or entries are deleted. In summary, a project needs to also be a manager of all of its resources under it so any consumers of data (such as an engine, map editor, and resource editor) are able to do things with the most up to date information, and _not_ have to write code to go dumpster diving through all of the archives to find something.

A `ProjectComponent` in some ways is very similar to a `Project`, except it doesn't index as much information. Its goal is to collect things that the parent project is going to use, but do no post-processing any of the data. For example, a project component that wraps around a wad will not be taking palette images and converting them into RGBA images. That is a job for the `ImageManager` inside of the project object.

In terms of adding and removing entries into an archive, we can't just grab the archive inside of a project component, insert the entry, and be done with it. Our cached data in the `Project` and `ProjectComponent` will go out of date. Since we have performance to care about and want to update in real time when an engine or map editor is running, all 3 layers (project, project component, and the archive) need to update when we add a new object. This means it will have to be implemented in one of two ways. At the time of writing, neither of these options has been decided on yet but it will almost certainly be one of them:

1. We only expose entry addition/deletion in the `Project` class, to which we perform via some `EntryId` handle. It is the job of the `Archive` to update its data structures, and then request its parent `ProjectComponent` to update its cache, and then that project component will request its parent `Project` to update as well.

or

2. We will allow someone to directly add it to an archive, but then will provide some callback mechanism that will be invoked to let the owning project component know, and then have the project component let the owning archive know about the update.

The most critical and important part of this project is making sure that cached values do not go stale. We also need to make sure there is a robust 'entry priority' system in place which can quickly determine when one entry is newer than another. 

For example, suppose we have a project with A.WAD, then B.WAD (so B.WAD comes after and any conflicting names are resolved by picking entries from B.WAD). Now suppose that someone updates an image in A.WAD that has the same name as an image in B.WAD. This update is effectively useless because the map editor/engine will never need to render it since the entry with the same name in B.WAD is going to always get priority over it. We therefore need to have the project know when a 'shadowed' entry is updated and not propagate changes to any listeners. This is what is meant by 'entry priority'.

Finally due to how things are set up, everything will be based around a `Project`. When an engine wants to play a single wad then it will load a project with the wad it wants to play. The engine will hook into the `Project` object and render/generate the world from the data it contains. This allows the engine to avoid a ton of work by using all the heavy lifting done by the `Project` class, essentially making the engine a thin layer that adds world simulation and physics around a project.

#### Why Versioning Exists On Project and Project Components

The vision of a project is to be able to allow people to quickly share work online and update to new versions without having to constantly rename their files. Versioning is a mechanism to facilitate this, and very similar to how software language package managers deploy libraries.

**Use case:** Suppose you are making a duel wad. You might have 10 maps in it for version 1.0, and then add 2 more maps and want to bump the version to 1.1. Now you'd like to get all the hosts of your duel wad to update to the newest version, so you bump the version and then click a single button to publish your new wad to the 'cloud' infrastructure that we will have set up for users. Upon doing so, map hosts can then update to v1.1 for you without you having to ask anyone to do so. Clients also will then pull the new map version from the cloud in a very seamless way. This was (or, is) an irritating problem that came up on Zandronum in the past because certain clusters would do updates in a jagged way where one cluster would be on version `N + 1` while another would be on `N` and bouncing between a fixed and old version led to a bit of a jarring experience as all the fixed bugs from a version effectively returned until the old cluster was updated.

There is another benefit to this too. Each project component also has a version, which is important for large wads nowadays because there usually is a gigantic resource wad, and only the actor definitions are updated every so often. A painful thing in the past is when wad authors made users download the same 300mb wad over and over again for a a simple 1kb update. Versioning of project components will solve this because only the archives in the project components that are updated would require a version bump. This way, the archive manager that keeps your files up to date only needs to pull the elements that get updated.

For example, suppose you have CORE.WAD and Decorate.pk3. If you make changes to Decorate.pk3, you publish it with a version bump. This will also bump the project version as well. All the server hosts and clients will update to the new version, but they will detect that CORE.WAD never updated since the version is the same. Therefore they will only download the small Decorate.pk3 file, which avoids pulling in the big bulky CORE.WAD file.

#### Entry IDs, Project IDs, and Project Component IDs

Unfortunately we cannot use a path to uniquely identify an entry, since wads have multiple resources with the same name. This means there needs to be some other way of identifying it. The current way that has been settled on this is to use an `EntryId`, which is a very thin struct that acts like a UUID. Right now it just implements a `ulong` as the identifier but its internals can change in the future.

When we want to uniquely reference an entry, it will have to be done by the `EntryID`.

Right now there isn't much done in the way of entry ID generation, it's just a simple number that gets incremented every time a new ID is requested from an `EntryIdAllocator`. However in the future when we have client/server collaborative projects, it will be the server's job to allocate the IDs and send them over the network to the client (meaning the client will never allocate IDs).

Projects also will have their own ID which will uniquely identify a project. This way we don't have to limit projects to having unique names either, as that may be an issue for existing wads in the idgames archive or the TSPG/dogsoft/whatever massive wad repositories that exist.

## Config Callbacks

Avoiding global variables is really important. This includes the config file! However one of the big problems is that we'd like to cache the results of the config file so that we don't have to keep re-checking it every time. For example, we'll most likely have a `Dictionary` of some sort that maps keys to input. However that dictionary would go out of date if the config was updated, so this makes it a problem for us.

What about changing rendering values? Suppose we want to go from "nearest" filtering to "bilinear", what then? Right now every other competing port has the config being a global variable that has a function which will intrusively go into the renderer and change/invalidate things. This means that their implementation requires the renderer to be a single object because their config implementation needs to be able to go into the renderer and update it.

This is bad for us because we will need multiple rendering instances. We can't do it the way that other ports do it without resigning ourselves to singletons, and not only is that bad from a modular software design point of view since it's effectively a global variable, but it greatly ruins the modularity of multiple renderers that will be instantiated for both the engine and map editor.

The solution to this is to have each field in a config have a callback that can be registered from.

For example, suppose we have a renderer that wants to update its texture filters when updated from some config. All we do is have the config get passed into the renderer constructor, and register on the filtering field to be notified when it updates. This means if the user changes their filtering variable, it will invoke some callback method on the renderer which will get the new value and can then update appropriately. Finally on destruction of the renderer object, it will unregister itself from the console.

This assumes the config file outlives all of the objects it is attached to (which right now it does). If needed, it would not be hard to make a config upon destruction to notify all of its registered callers that it is terminating and to manually unhook.

## What Every Folder Is Responsible For

* **Entries**: Houses the top level components for entries, such as the Entry class, EntryID, EntryClassifier, EntryIdAllocators, EntryPath, and anything else that is core to an `Entry`.
  * **Tree**: Contains the entries that make up the node structure of the tree, which include the `DirectoryEntry` and its children data structures which contain the entries and other directories.
    * **Archive**: Contains the Archive abstraction and the Wad/Pk3 implementations
	  * **Iterator**: Where all the archive entry iterators go (ex: generic entry iterator, map iterator, etc).
	  * **Locator** Implementations that locate archives. Right now there is only the file system one, but in the future we'll need a locator that connects to servers and pulls resources for collaborion
  * **Types**: The folder for all of the `Entry` specialization types
* **Graphics**: Anything that has to do with images, but _not_ rendering.
  * **Fonts**: Self explanatory name. Note that the fonts and glyphs are our own implementation.
  * **Palette**: Anything related to the palette indices from classic games.
  * **String**: All the data structures for having colored strings in games, and custom parsers of strings to support this.
* **Map**: Contains map related data structures. This is intended primarily for the editor, with the exception of the Entries folder.
  * **Entries**: The folder that contains entry specific conversions (ex: collections of VERTEXES/SEGS/NODES/etc).
  * **Enums**: All the different enumerated information for maps, like thing flags, line flags, action specials... etc.
* **Project**: Contains the implementations of a project and it's abstractions.
  * **Component**: Contains the implementations of a project component.
  * **Impl**: Short for 'implementation', this is where all the different project implementations go. We will have at least 3, which are 'local' for purely offline, 'client' for a client that connects to a server for collaboration, and a 'server' which hosts collaboration.
    * **Local**: The implementation of a project that is purely offline and never connects. It grabs all its archive data from the hard drive.
  * **Resources**: Contain the resource trackers that manage all the resources for a project (the _actual_ resources are found in the top level Resources/ folder).
* **Resources**: Where all the resources go that make up entries. This is for things like sndinfo, decorate, pnames, etc.
  * **Definitions**: A definition file is either a binary or text-based entry that makes up some dynamic component of a game. An example of this would be things like decorate.
  * **Images**: Contains the image manager for all image resources.
  * **Sprites**: Contains a sprite rotation manager which indexes all the sprite rotations safely.
* **Util**: All utility things which don't have a well defined home elsewhere go in here. This includes - but is not limited to - things like assertions, exceptions, and math.
  * **Container**: Anything that is a custom data structure for containing things. By data structure we mean the actual formal definition, things like a hash table, skiplist, Fibonacci heap, and so on.
  * **Extensions**: All implementations that extend classes go in here.
  * **Geometry**: For all math related stuff, which primarily are geometric components.