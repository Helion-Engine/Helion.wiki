# Windows
For installation of the components needed for the engine (at the time of writing), you need:

1. [Visual Studio 2019](https://visualstudio.microsoft.com/downloads/)
2. [NuGet](https://www.nuget.org/downloads), and put it on your Path (NuGet version as of writing: v5.1.0, is used but if it doesn't work with the latest version, that is a bug)

Then open up the project in Visual Studio as a CMake project (this is usually just opening the repository on folder mode) and build/run.

# Linux

Pick any IDE of your choice that supports `cmake`. To get the packages, you will want the following:

**Ubuntu:**

In addition to one of `build-essential` or `clang`, as either GCC or Clang work as compilers, you will also want:

```bash
make cmake git zip libglew-dev libglm-dev libsdl2-dev libsdl2-ttf-dev libsdl2-mixer-dev libsdl2-image-dev zlib1g-dev
```

Build as you would normally for cmake:

```bash
mkdir build
cd build
cmake ..
make
```