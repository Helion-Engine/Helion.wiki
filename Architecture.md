# Architecture

The following is a high level overview of the major components that make up each folder in the source tree.

A key theme is that there are no global variable dependencies. The only exception is the logger (which is the only exception that is made to this rule). Everything else must be passed in to the constructor or provided as an argument to a function/constructor.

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

## Layer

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