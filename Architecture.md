The following is a high level overview of the major components that make up each folder in the source tree.

A key theme is that there are no global variable dependencies. The only exception is the logger (which is the only exception that is made to this rule). Everything else must be passed in to the constructor or provided as an argument to a function/constructor.

## Event Propagation

One of the biggest challenges in this project is that we are managing many components with significant amounts of crossover, and we also want to do it in a sane, robust, and especially clean way. To make it so updates are correctly propagated throughout the components, the observer pattern is implemented in the form of events. The following image sums up the current event flows in the application (note this may not be exactly up to date but is a good enough picture):

![Event diagram](https://github.com/WChrisK/Helion/blob/master/docs/wiki/resources/event-diagram.png)

_(Black lines are some kind of connection by reference/owning the object, red lines are event flows)_

## BSP

Due to the lack of permissive licensed software that build fully polygonized subsectors, our own BSP builder has to be implemented. The goal of our BSP builder is different to the ones that exist currently, as we want to support efficient building that can scale. Right now no BSP builder supports scaling, which gives us a unique opportunity to get significant performance enhancements. We also want to have as optimized of a BSP tree as possible and be able to dynamically build sections of a map without having to rebuild the entire tree.

Such tasks are far beyond the scope of existing node builders, and therefore our own custom one has to be developed. When complete, it should outperform all other implementations, and also be able to be visually debugged.

#### GLBSP Support

Since the custom node builder requires debugging components that require a UI implementation (either Qt or rendering directly to a framebuffer via rendering commands), we have a temporary solution where we can read in GLBSP components and populate a BSP tree from that information. This is intended to be temporary and will eventually be considered legacy support when the custom node builder is operational.

It is unsure right now if any wads out there employ GL node components that GLBSP built. If scraping of web data for all the wads in existence show that effectively no wads use it, this will likely be removed.

## Console

The console is intended to be standalone and have no dependency on any renderer or client. It functions based on event dispatching, whereby when it receives input it will generate console commands and emit them to any listeners. It also hooks into the loggers to store text and colorize them so any renderers can choose to draw the console trivially.

## Graphics

In the context of this software project, graphics does not mean rendering. This is specifically for the actual color of various components like colored strings, images, fonts, etc.

#### Colored Strings

Support for colored strings in other ports is poor at best. There are limits on how long the colored strings can be, and they are hardcoded to be a certain length. It also is stuck with a cryptic set of color codes like knowing to type `\cg` for red. Ours instead supports a full color range, which can be accessed like:

```bash
\c[rrr,ggg,bbb]Text Here

# Example:
\c[0,128,128]This is purple! \c[255,255,255]This is white!
```

while also allowing us to support other types as well, like:

```bash
# Very lazy typing, not optimal though because of the extra work to look up color matches due to lack of delimiters
\credText

# Brackets make it more verbose, but clearer to read and not screw up with
\c[red]Text
```

## Input

Input is designed to augment the `Layer` concept discussed in the engine, while also abstracting away key types from the developers. It is also designed to support multiple input sinks, and multiple collections that support multiple input sinks. This will be made much clearer what is meant by the previous terms in the following sections:

#### Input Collection

An input collection resembles a container that holds a collection of input events that are created during the lifetime of the program. For example: when the user presses a key, that key event will end up (after polling) in some input collection. The collection will amass many different kinds of input, such as keyboards/mouse input/joysticks/etc. As new event data comes in, it will fuse it all together into one snapshot that can be consumed later on by some event consumer.

This means if the user presses the 'A' key, and then slightly later presses the 'A' key again, the collection will only know that the 'A' key was pressed (and not that it was pressed twice). The reason it is implemented like this will become clear in the `ConsumableInput` section.

#### Consumable Collection

After a bunch of input events are read from the application window, we want to do something with it. When we take an input collection, we create a `ConsumableInput` from the `InputCollection`, which is a container that has all the information collected from the input collection but can be consumed by some other 'input consumer' elsewhere in the application.

Consumption here means that once the consumable collection is read, that data is lost. For example, suppose we have an `InputCollection` is the mouse being moved along the X axis to the right by 5 screen pixels, and the key 'A' and 'B' were pressed. The resulting `ConsumableInput` collection we make from the `InputCollection`
would have all of these data points inside of it. Now later on we pass the consumable input to the console, and then the world simulator. Suppose the console only checks for 'A's status. In checking, it will be told "yes it was pressed", and then it's up to the console to do what is needed with that input. After this check, the consumable input collection deletes the status of 'A' (what we consider 'consumed'). The other data is untouched because it was not checked. This means when we pass this consumable input object to the world simulator, if it asks for key 'A' it will be told it was never pressed (but 'B' and 'X axis move right by 5' will still be present and checkable).

The reason for this is that we don't want input events to leak through multiple layers. There are bugs in most ports whereby your input when the console is open will be processed by the console, but then also processed by the world as well. This is obviously not what we want, and the consumable input collection solves this. It begins to shine strongly when we have multiple layers of elements available by the engine. For example, imagine we have a console layer, then a few menu layers, then some other layer, and then a world layer. Making sure events don't leak all the way through to the other layers is a combinatorics issue, since maybe one layer wants to only read certain keys, and another layer only cares about inputs. By approaching this in an object oriented way, we can solve it while running multiple layers and multiple engines at the same time if ever needed. It also scales to any size of `n` layers with a runtime complexity of `O(n)` instead of `O(n!)`.

#### Input Manager

The input manager is intended to be the master accumulator of input events from different sources. When it detects input from some input provider (ex: a window), it will then fill that input into all the `InputCollection`s that have been created. This is it's only task, but there is an important reason why it channels them into one or more input collections.

We have different components that operate on different input results. For example, we have data that we want to collect every 28ms or so for a 'tick collection', and we want a very rapid input collection that collects data every frame we render (which can be on the order of 0.25ms or less). The input that we handle for every frame is something we do not want interfering with the 'tick collection'. This means we have two collections:

1. The gametick input collection
2. The frame input collection

It works by having inputs polled from the system being pushed into each input collection it owns. For example, if the key 'D' was pressed and the mouse was moved along the X axis, then both the 'gametick input collection' and 'frame input collection' would have their appropriate fields updated with the new information. This allows us to compile inputs that should be bundled together for a 'rendered frame', and to bundle input for a 'gametick'. 

For example, between 0ms and 28ms for one tick, we might press 'D' to strafe right at 14ms, and then press 'W' to go forward at 22ms. These two should be bundled together, we don't want to force each underlying implementation (like the world, renderers, etc) to each have to cache inputs until a tick happens. This way anything that wants to process input for each frame (ex: moving a mouse on a map editor) is also not tied to anything related to gameticks (ex: worlds).

As soon as a collection is polled, its state is cleared and is ready to start collecting a new batch of input events.

This becomes useful if someone presses two keys in very rapid succession and you don't want to have to implement your own 'pruning' of input. For example, when ticking a world you want to only evaluate movement if some movement/strafe key was pressed. If the user presses the key 5x during the period of one gametick (not saying this is physically possible but let's pretend it is) then you only want to know whether or not they pressed it that gametick. The `InputCollection` for the tick collection will only know that a press has occurred, and then can forward that information as needed.

## Layer

The engine has multiple components to render. It might be rendering multiple viewpoints (window in window, similar to ZDaemon's duel PIP viewer), it can be rendering a console on top of everything, or rendering a stack of windows, or all of the above. There needs to be some way to manage this, and it is done through a stack-based data structure called a `Layer`.

A `Layer` handles three things:

1. It is placed on a stack that has a recursive definition, so order is controlled based on where we want it to appear and stacks may be recursively nested in other stacks

2. Input handling order, whereby consumable input collections are consumed from the top of the stack downwards

3. Rendering order, so lower layers at the bottom of the stack are rendered first so other rendering events occur over them

For example, suppose someone was in a game and then they went to the main menu, and then opened up a sub menu for setting sound, and then they opened the console. The stack would look as follows:

```
+                +
|    Console     |
+----------------+
| +            + |
| | Sound menu | |
| +------------+ |
| | Main menu  | |
| +------------+ |
+----------------+
|     World      |
+----------------+
```

In this case each stack will be traversed in a top down order and handled recursively (in the case of input) or the reverse direction in rendering.

This allows us to scale to an effectively unlimited amount of elements and also add in very dynamic components without needing to worry about the overhead of ordering such components. For example, suppose we wanted to add an aim training mode. Instead of worrying about which order to draw it in, we just make sure it comes after the menu and before the world in the above diagram. This is achieved with a floating point ordering value that each stack must implement (the stacks will be sorted based on this value). This may make the definition of a 'stack' possibly not as correct since it's more of an ordered list, but it can be treated like a stack since pressing `Esc` or some other action will pop off the top.

## Map

The map is a shared construct that powers both the engine, and the map editor. The C# version was abandoned so we could have one shared codebase and use the code between both the engine and map editor. As such, this class contains the base elements shared between both.

#### Creation

An important invariant about a `Map` object is that if it exists, all its data is valid. It is possible that a mod may have corrupt data, and creating a map from it would likely lead to problems. To get around this, a map can only be created through a static helper function. No map can be brought into existence if its data is corrupt. As such, there is a multi-phase construction.

1. The user creates some kind of project that populates all the files

2. The entries for the project can be iterated over with a `ArchiveMapIterator` which generates `MapEntryCollection`s (this step is taken care of for you however with the `Project` class).

3. A `Map` is created from a `MapEntryCollection`

There is no guarantee that a `MapEntryCollection` is valid, but there is a guarantee that a `Map` is valid.

## Project

The `Project` is the heart of the program, as it's the collection of data for one or more wad/pk3 files. Its intent is to be a high level abstraction around a collection of archive files, which orchestrates all events for updating and creating maps, worlds, and editing the entries that belong to it. A `Project` can be seen as an actual project you release to the community.

Each project is made up of one or more `ProjectComponent`s, which are simple wrapper and data cachers around a single archive (wad/pk3). There is an inherent order to these, so the first project components will have their resources overridden by resources in a later project component.

As a metadata aggregator, it knows which 'project component's are yours and which ones are not, and will be able to retrieve one from the internet or some external source if it's missing. This way you don't need to bundle dependent wads with your program. This acts very similar to package managers like `Maven`, `NuGet`, `node`, `cargo`, etc.

#### Entries

The entry is the atomic building block of a project component and also an archive. It is a data container which consists of the raw data, the path inside the container it belongs to (such as a PK3, wad, etc), and the namespace it is located. All the entries that exist derive from `Entry`, and implement their own functionality on top of it.

For example, a `PaletteEntry` adds on the functionality of having a Palette that can be used.

Because an entry has to be the atomic unit, it needs to track some additional information like whether it is corrupt or if it has been changed. A corruption flag is necessary to tell any users that the resource should not be used (for example, a Palette not having 256 rgb colors). A changed flag is necessary for optimizations on choosing what needs to be re-compiled when a user needs to write their project to the disk.

#### Archives

A simple wrapper around a wad or pk3 file. This is a recursive structure, so archives can exist within archives.

#### Project types

There are three different project types that are to be supported.

1. **Local Project**: Something specifically for offline use, primarily for running single player games or testing things offline, or connecting to a server with when no collaborative elements are involved.

2. **Remote Project**: A project that receives and sends updates to a remote server, which is primarily for collaboration on a map or project.

3. **Hosted Project**: A project that acts as a server for (2) to connect to.

#### Hierarchy

Below is a simple hierarchy of a project that is made up of three files as an example, one of which is `DOOM2.WAD`. Notice how each file that is loaded is both its own project component and an archive. The reason the `ProjectComponent` exists is to be a wrapper for an `Archive` while also caching data that we will want to have quick access to. Being able to look up data in `O(1)` time instead of `O(n)` for `n` entries in an archive is very important to making the application run fast. As we can also see, each archive is made up of the lumps in the wad file. While there is no PK3 example in the following, it would have potentially a nested structure similar to a file tree view you see in operating system window implementations.

```
                Project
               /   |   \
              /    |    \
             /     |     \
            /      |      \
      Project   Project   Project
    Component  Component  Component
        |          |          |
     Archive      ...        ...      <---- DOOM2.WAD is an archive
        |
        +[PLAYPAL]                    <---- These are all entries
        +[COLORMAP]
        +[MAP01]
        +[THINGS]
        +[SIDEDEFS]
        +...
```

## Render

We support multiple renderer types, with a primary focus on hardware rendering using the fastest techniques possible when utilizing the cutting edge Vulkan renderer. Every other renderer is around for legacy reasons.

#### Software

At some point a vanilla software renderer will be done. This may or may not be done similar to how QZDoom would do it (multithreaded renderer). The implementation is up in the air right now and as of writing this document, hasn't been started.

#### OpenGL

Designed to be a legacy implementation which supports OpenGL 3.0+, this is not meant to run fast. It will render the same way vanilla doom and (pretty much) all other ports render: via BSP traversal. This is slow and it sucks, but this renderer is designed to be fast and support older hardware from 2008 onwards.

#### Vulkan

In preliminary tests, a new hyper-optimized renderer crushed every other port in existence in terms of efficiency. We were running at many thousands of FPS where others struggle to get up to 300 FPS. It was originally written in modern OpenGL (4.4+) but maintaining a Vulkan branch and a modern OpenGL branch is too much work, so the modern OpenGL renderer has been abandoned and will be replaced with a Vulkan implementation.

Reason being that anyone who could run OpenGL 4.4+ can run Vulkan, so there's no point in maintaining the same codebase. This may also allow us to exploit some of Vulkan's extra power that OpenGL hides from us.

#### Rendering Commands

To facilitate code that runs on all renderers and is agnostic of the renderer implementation, a rendering command queue is a series of rendering events that can be passed to any renderer and the exact same scene (minus the smoothing details, among other intricacies) should result. This also makes the code much more readable for us because we can do stuff like the following

```cpp
commands.drawImage("CONSOLE", 64, 64);
commands.drawImage("CONSOLE", 64, 64);
commands.drawString("Hello", "MyFont", 0, 32);
commands.drawWorld(world, camera);
/// etc...
```

and to which we can pass this into the renderer and it will do the right thing. This makes our rendering completely agnostic of the implementation and allows new renderers to be brought into existence very quickly as they will operate off of rendering commands.

## Resources

This is a collection of all the different data structures for raw resources inside of an archive. This includes (but is not limited to) sounds, various content managers, resource namespaces, etc. It is designed to augment the `Entry` class and provide helper classes for collecting and managing resources in archive files.

## Subsystems

All the subsystems that can vary based on what implementations are used for various components are held here. For example, we may have different TTF font renders, various image reading libraries that we can plug in dynamically at runtime, and window management.

## Utilities

The utility package contains a lot of core classes that drive the engine and help us create clean code. While a lot of these are straight forward, these are the core components which strongly influence the engine cleanliness.

#### Assertions

There are four kinds of assertions, which check for a condition at runtime and throw an exception if it fails. These are intended to be for developer error only.

1. **fail()**: When a code path should never be reached

2. **precondition()**: When some value passed into the function/constructor is invalid

3. **invariant()**: Some condition during the middle of the operation that should hold

4. **postcondition()**: Checking that we're returning a valid object or the state upon exiting the function is correct

These are only triggered in debug mode, and will be compiled out in release mode. Further, the way it accepts arguments prevents it from creating a temporary string as well which should help performance when a logging event is below a threshold for some log level.

The above should be used everywhere you can, as it's much better to error out early in debug mode than let some bug sneak through. This is particularly important for complex things like the BSP builder where it's much easier for things to go south quickly due to the nature of the code required.

For 2 - 4 above, the parameters are handled in a way where the first argument is the boolean condition that should be true (if false, it throws), and the sequence of arguments after it will be compiled into a string if the assertion is triggered. For example:

```cpp
precondition(map.isValid(), "Map ", mapName, " is not valid!");
```

If `mapName` is a struct/class object, then it will invoke the `toString()` method on that object. If it is a primitive type, it will invoke the `std::to_string()` function to get the appropriate value.

#### Aliases

We want to be able to swap out various implementations as needed. For example, by default we use the standard library for things like `std::vector` for our array lists, `std::unordered_map` for our hashmaps, etc.

However swapping out a better data structure at a later point would require us to do a significant amount of replacing to make that work. As a real example, Google's Abseil library has a better hash map implementation that we would like to use. By using type aliases, we're able to swap them out without any problems.

This also allows us to name them better and follow naming conventions. For example, we have

```cpp
template <typename K, typename V>
using HashMap = std::unordered_map<K, V>;
```

and when we want to update this to say Abseil's hashmap, we just change the above to

```cpp
template <typename K, typename V>
using HashMap = absl::flat_hash_map<K, V>;
```

thus giving all our implementations a nice speed up.

Finally it allows us to rename some common names to more modern-language names. You will see collection names like `ArrayList`, `HashMap`, etc provided. Anyone familiar with modern static typed languages will immediately know what these data structures do.

#### Container

Any custom containers that do more specialized work than what is provided by libraries go here. This also will contain extensions of the standard library classes that provide helper methods sorely missing from such implementations. In languages like Java, C#, Python, JavaScript, etc, they all have much stronger core libraries than C++ does. Convenience methods that allow us to write better code are present in these implementations.

#### Optional<> and Expected<>

A rule of this project is that we don't throw exceptions unless it's a fatal circumstance that should never happen (ex: a renderer not being present). To get around error statuses which are sometimes very inconvenient and unclear, we have two classes: `Optional<T>` and `Expected<T>` (and `Expected<T, E>`).

The `Optional` class represents a possibly missing value. The missing value also should be extremely obvious as to why such a value would be missing. For example, checking for an element in a map has an extremely obvious reason for an empty optional being returned. If you want to return some kind of 'error' value on failure, then you should use `Expected<>`.

The `Expected` class contains a value, or an error (and not both). This is for when you want to pass on error information to the caller. The second template parameter (the error type) is optional, as it defaults to `String` since thus far 100% of the cases being used in this project have all used the String type as the error propagation, but if you find the need for something other than a string to be returned you can use that instead.

There is one catch with using these classes. When you are making an optional, you can either do:

```cpp
Optional<int> emptyOptional = {};
Optional<int> optionalWithValue = { 1 };

Optional<String> getSomething() {
    return "Will be constructed into a String! Less code/symbols to write!";
}
```

However for an `Expected`, using `{}` will try to generate the value which is very likely not what you want. For example:

```cpp
Expected<int, String> getSomething() {
    // This will return an expected with an integer value, probably some undefined
    // value as well. This will not be an error-based expected value!
    return {};
}
```

The proper way to return an unexpected value is:

```cpp
Expected<int, String> getSomething() {
    return make_unexpected("Error result");
}
```

Note that as discussed earlier, the `String` error type is not needed as that's the default type value. It is just shown here for completeness reasons.

Checking for the presence should be done with the value in an `if` statement as follows:

```cpp
Optional<int> someValue = func();
if (someValue)
    // ...

// Do not do this unless you have no choice, the following is verbose
// if (someValue.has_value())
//    // ...
```

The same works for expected where the implicit boolean cast checks for whether the value exists, and it's false if it contains an error value.

#### Streams

One of the largest increases in code cleanliness was modeled after Java's Stream API that was released in Java 8. It provides a functional way of treating data structures which allows us to write much more condensed code.

The primary gain from this is significantly neater code. For example, suppose we had a list of objects and wanted to extract a value from some field and then multiply it by two and only take numbers greater than 100, the code looks like:

```cpp
myStructs.map(&MyStruct::num)
         .map(mulByTwo)
         .filter([](int n) { return n > 100; });
```

The above example shows how we can take an `ArrayList` of `MyStruct` objects, then map them to a member variable, then pass in a function to multiply them by two, and then filter out any variables with a lambda that are not greater than one hundred.

While the example is simple, its real power shines through when you need to do many complex things and want them to be abstracted away. For simple examples it might just be better to do a simple for-each loop if it writes less code. However for the cases where there's a lot of steps and intermediates, code can be made significantly cleaner by using this API.

As per everything in the codebase, if streams are more verbose than a simpler method then you should never use streams. If streams gives you less code and cleaner logic, you should use them.

For a final note, there is a slight performance penalty right now since every mutating step creates a new map. In the future, a good implementation would be a sequence of functions that are applied to each value so we use `O(n)` space most (or `O(1)` at least if there's no map/filter invocations). This would be a good feature to implement, or possibly we should move to `ranges-v3`.

#### String

The custom string class we have built in is designed to operate very similarly to how C# and Java handle their strings. It also allows us to switch to UTF-8 support later on when the time is right.

There are some useful functions in the string class, one of which is `String::from(...)`, which takes a list of arguments and casts them to a string and compiles the string for you. It will convert primitives properly to a string, and if it is an object then it will call the `toString()` member function on that class. There will be a compile time error if the mentioned member function does not exist.

#### UpperString

This is the same as the String class, but it holds an invariant whereby it contains only upper case characters. There are times where we want to only operate on upper case strings, and this class takes care of that. It's easy to convert from one to the other as well:

```cpp
String str = "hello";
UpperString upperStr = str;
String newStr = upperStr.toString();
```

This is particularly useful when dealing with map entry components and entry names since there are bugs where some of them are lower case when they should be upper case.

## World

This is the world simulation, or the level that is played. It contains all the physics, collision detection, and other rendering structures needed to allow you to play the game. Because of the nature of the different world types that can exist, we have a few:

1. **SinglePlayerWorld**: A world dedicated to offline play

2. **ClientWorld**: Responsible for connecting to a server and populating itself with the appropriate data, while also handling things like clientside prediction

3. **ServerWorld**: A world that runs only on a server, and communicates with connected clients while enforcing a final say in any matter

4. **DemoWorld**: Similar to (1) but operates off of demo input