# Architecture

The following is a high level overview of the major components that make up each folder in the source tree.

A key theme is that there are no global variable dependencies. The only exception is the logger (which is the only exception that is made to this rule). Everything else must be passed in to the constructor or provided as an argument to a function/constructor.

## BSP

Contains all the code that is needed for the BSP builder to run. The BSP builder is broken into the following core parts:

##### The geometry and node definitions

For cache awareness and preventing duplicates, segments and vertices are allocated by a `SegmentAllocator` and `VertexAllocator`. This way, only one vertex ID exists for each endpoint on a BSP segment. We also 'fuse' together vertices that end up being close together, so if they're within some very small delta of each other then creating a vertex instead will yield an existing vertex from the allocator (rather than creating a whole new one).

The BSP builder is responsible for creating a binary partition tree full of convex subsectors, and this is handled by the nodes.

##### BSP builder state machine

To be able to debug the BSP tree *without* using print statements (as that is very painful and lacking context without printing a large amount of text) is an important requirement. Each step of the BSP partitioning algorithm is broken into a 'major state', and each major state has a series of one or more 'minor states'. Every time we want to advance through the BSP tree, we advance the state by one 'step' which advances the minor state forward by one step. If the state is complete, then the major state is moved forward by one step. Eventually the BSP will resolve to a finished state and BSP building is done.

The BSP builder also provides an 'optimize' option which causes it to skip setting a lot of state. The entire state machine is designed so that renderers can plug into it and render information as needed when we're trying to visually debug. For the purposes of the engine, it just wants it to be built as fast as possible (and operates on the assumption it is working perfectly).

## Console

The console should be standalone (implying it is not tied to a graphical UI at all), where it receives log messages and sends out 'console commands' upon input being "submitted". Listeners can register for a console command, and then handle it as needed. The console also hooks into the global logger so it can display messages (and color their log level for any graphical UIs).

## Graphics

Graphical components are separate from rendering, as they are the data that makes up the pixels, fonts, and colors. A renderer is designed to operate on graphical components. Because of this, it is a bit of a lightweight set of data but is focused purely around pixel and color representation, fonts, and colored string data structures.

## Input

Input is designed to augment the `Layer` concept discussed in the engine, while also abstracting away key types from the developers.

The `InputManager` is a special case. It is designed to accept input from any event emitter, but allows different 'pools' of input collections to be created and polled. This allows us to have multiple input types that operate on different time scales. For the purposes of this engine, we have two:

1. The gametick input collection
2. The frame input collection

It works by having inputs polled from the system being pushed into each input collection it owns. For example, if the key 'D' was pressed and the mouse was moved along the X axis, then both the 'gametick input collection' and 'frame input collection' would have their appropriate fields updated with the new information. This allows us to compile inputs that should be bundled together for a 'rendered frame', and to bundle input for a 'gametick'. 

For example, between 0ms and 28ms for one tick, we might press 'D' to strafe right at 14ms, and then press 'W' to go forward at 22ms. These two should be bundled together, we don't want to force each underlying implementation (like the world, renderers, etc) to each have to cache inputs until a tick happens. This way anything that wants to process input for each frame (ex: moving a mouse on a map editor) is also not tied to anything related to gameticks (ex: worlds).

As soon as a collection is polled, its state is cleared and is ready to start collecting a new batch of input events.

## Map

All the shared map components that the engine and editor can use go here. Unfortunately each has its own very specific needs which are difficult to share between each other and can actively impede each other, so not as much gets into this area. For example, an editor will want to cache as much as possible and have all the information available for all the map components. For a world, we want to minimize any information we don't want so that we get as much into the caches to avoid cache misses and give world simulation absolute maximum speed.

Also the maps created by users can sometimes be invalid or corrupt. We provide a `ValidMapEntryCollection` which can only be constructed from proper map components. This allows anything that accepts a `ValidMapEntryCollection` to know that it is guaranteed to have only a proper map, and therefore does not require extra validation.

## Math

All the mathematical components (math operations, geometry, grids, etc) are handled here. These are designed to be very abstract and use templates to allow us to support many variations of data. It also contains fixed point arithmetic which drives the engine, and abstracts itself over existing standard implementations to account for fixed point classes.

We have a fixed point class which allows us to wrap a 16.16 integer inside a struct and provide overloaded operators so our code reads cleanly. For example, it's much nicer to see:

```cpp
Fixed f = (m * (a + b)) / c;
```

compared to

```cpp
fixed_t f = FixedDiv(FixedMul(m, a + b), c);
```

Using disassemblers, we see that compilers emit code that makes the struct completely transparent, so we gain code clarity and get the exact same performance without having to litter fixed functions everywhere. There was only one case where the compiler wasn't smart enough to convert uniform grid power of two division into bit shifting, but the class supports shift operators so in the event that it didn't optimize, we can do so ourselves.

It also allows us to write templated code that accepts floating point or fixed point, and does the right thing in each case.

## Render

The renderer is unfortunately a very active component which changes frequenetly. We use OpenGL as the main driver for the engine (and will be adding Vulkan in the near future to evaluate performance gains since framebuffer implementations may have a fair amount of state changes), and provide a default simple software renderer for those who don't have the ability to run modern OpenGL versions (3.3+).

To support all the multiple renders, there is a custom abstraction created which is called the `Framebuffer`, which is designed to be an opaque handle to a bunch of draw commands. The framebuffer is was designed this way so that all the code that is not rendering specific can be abstracted out and run completely agnostic of whatever renderer is present.

What this means is that console rendering, hud rendering, automap rendering...etc, does not need to be implemented for each renderer. At a high level, some object will call a set of functions on the framebuffer interface which will then properly render it for each framebuffer implementation. For example, the 'console render' will be given a framebuffer, and it will request the title picture to be drawn, then it will draw the input text in green, and then draw all the console messages. Regardless of what framebuffer implementation is present, each framebuffer will draw the console correctly as long as all of the methods (like fillRect, drawImage, drawText, etc) are all implemented correctly for each renderer.

## Resources

Contains all the implementations of each resource that exists. This means any image trackers, sprite trackers, decorate, actor definitions, etc, they all have their data structures here. This is the catch-all for all the data that makes up the media for a the editor or the world/client.

Since the resources are a large collection of disjoint pieces, we have a `ResourceManager` which manages all of the resources that are loaded. Right now this is used primarily for the engine since we need *something* that will collect all of the files we've loaded and do any post-processing. For example, wads are usually full of palette images which need to get into RGBA format. A resource manager will load all the files and then after they've all been processed, it will do the final processing such as converting them into image format so we can render with them, or compiling all the decorate definitions so we have everything we need to bring entities into existence.

The `ResourceManager` is a high level component made up of `ResourceModule`s, which these modules are wrappers around a single file. For example, if we are loading fileA.wad, fileB.pk3, and fileC.wad, then there will be three resource modules for each of those files, and all 3 of them will be contained under the main resource manager. Resource modules function similarly to how resource managers work, except resource modules are a collection of all the important parts of that one specific resource file. This means that resource modules can't do some things that the resource manager can because it has imperfect information (such as being able to compile images because a palette entry from a previous module affects all the ones after it).

##### Entry

The entry is the atomic building block. It is a data container which consists of the raw data, the path inside the container it belongs to (such as a PK3, wad, etc), and the namespace it is located. All the entries that exist derive from `Entry`, and implement their own functionality on top of it.

For example, a `PaletteEntry` adds on the functionality of having a Palette that can be used.

Because an entry has to be the atomic unit, it needs to track some additional information like whether it is corrupt or if it has been changed. A corruption flag is necessary to tell any users that the resource should not be used (for example, a Palette not having 256 rgb colors). A changed flag is necessary for optimizations on choosing what needs to be re-compiled when a user needs to write their project to the disk.

## Subsystem

All the subsystems that can vary based on what implementations are used for various components are held here. For example, we may have different TTF font renders, various image reading libraries that we can plug in dynamically at runtime, and window management.

## Util

The utility package contains a lot of core classes that drive the engine and help us create clean code. While a lot of these are straight forward, these are the core components which strongly influence the engine cleanliness:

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

#### Stream API

One of the largest increases in code cleanliness was modelled after Java's Stream API that was released in Java 8. It provides a functional way of treating data structures which allows us to write much more condensed code.

The primary gain from this is significantly neater code. For example, suppose we had a list of objects and wanted to extract a value from some field and then multiply it by two and only take numbers greater than 100, the code looks like:

```cpp
myStructs.map(&MyStruct::num)
         .map(mulByTwo)
         .filter([](int n) { return n > 100; });
```

The above example shows how we can take an `ArrayList` of `MyStruct` objects, then map them to a member variable, then pass in a function to multiply them by two, and then filter out any variables with a lambda that are not greater than one hundred.

While the example is simple, its real power shines through when you need to do many complex things and want them to be abstracted away. For simple examples it might just be better to do a simple for-each loop if it writes less code. However for the cases where there's a lot of steps and intermediates, code can be made significantly cleaner by using this API.

As per everything in the codebase, if streams are more verbose than a simpler method then you should never use streams. If streams gives you less code and cleaner logic, you should use them.
