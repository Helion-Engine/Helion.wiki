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

## Project

#### Entries

#### Archives

#### Local Project

#### Remote Project

#### Project Component

## Render

#### OpenGL

#### Vulkan

#### Rendering Commands

## Resources

## Utilities

#### Aliases

#### Optional<> and Expected<>

#### Streams

#### String

## World