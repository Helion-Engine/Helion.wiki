Recent versions of the .NET SDK support [trimming for self-contained deployments](https://learn.microsoft.com/en-us/dotnet/core/deploying/trimming/trim-self-contained).  At the cost of longer compile times and some restrictions discussed below, trimming allows developers to ship .NET executables that are smaller and start more quickly.  However, not all code is "trimmable" and there are numerous patterns that need to be addressed to support trimming.

Trim-compliant code can also be published using [Native AOT](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/).  This generates fully native code, with only a minimal runtime (CoreRT) compiled into the executable to provide support for basic .NET functionality such as memory management/garbage collection.  Native AOT imposes a few additional requirements on top of trimming (mostly related to native type marshaling and file paths in compiled assemblies), but starting with an executable that supports trimming is a necessary first step and typically covers most (or sometimes even all) of the AOT requirements.  AOT executables are not necessarily any faster than ones that are just trimmed (and may even be slower in cases that use a lot of Linq, since AOT is incapable of code generation at runtime).  The main benefits are typically:

1.  Smaller file size compared to an executable with a self-contained runtime (at least, unless the self-contained file is also compressed, which slows startup)
2.  Instant startup
3.  Absolutely no JIT compilation

Note that AOT also requires a native toolchain (LLVM on Linux, the VS C/C++ compiler on Windows), and cannot generate cross-platform executables.  Trimming alone does not impose these requirements.

This document focuses on coding pattern accommodations for trimmed and AOT deployment.  For documentation on enabling trimming, trim analyzers, or AOT, please see the Microsoft documentation.

## Serialization and Deserialization
The popular `Newtonsoft.Json` library includes many features, such as support for .NET DataTables, that are not amenable to trimming.  Using this library will produce a large volume of trim warnings.  We recommend using `System.Text.Json` instead, as this provides trim-friendly methods for serialization and deserialization.

All types must be known at compile time.  System.Text.Json recommends the use of a "serialization context" so that the compiler can generate the necessary code for the types you expect to see.

