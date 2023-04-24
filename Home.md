Welcome to the DeafMan1983.Interop.SDL3 wiki!

If you downloaded from [nuget.org](https://www.nuget.org/packages/DeafMan1983.Interop.SDL3)
then you need download Conversion for `string` and `sbyte *` [click here](https://www.nuget.org/packages/DeafMan1983.Conversion/)

And you can develop your game launch:
```
namespace YourGame;

using System;

// string and sbyte * conversion functions:
using static DeafMan1983.ConvFunctions;

// SDL3 for C#
using DeafMan1983.Interop.SDL3;
using static DeafMan1983.Interop.SDL3.SDL3;

unsafe class Program
{
    // For variable

    // Add Startup or Run function

    static void Main()
    {
        // Add for Startup() or Run();
    }
}
```
And continue ...