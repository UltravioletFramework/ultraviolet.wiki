## Overview

The first sample project demonstrates how to create the simplest possible Ultraviolet application. It creates an Ultraviolet host by inheriting from the built-in ``UltravioletApplication`` class, then initializes a new Ultraviolet context using the standard OpenGL implementation of the Framework. The end result is a dedicated, single-screen application which will be built upon in future sample projects.

## Adding References

An Ultraviolet application requires a number of references, both managed and unmanaged, in order to compile and run correctly. If the Framework was installed using the MSI installer, all of the necessary references can be found at ``C:/Program Files (x86)/Ultraviolet Framework/v1.0/References``.

Assuming that you want to use the OpenGL implementation of Ultraviolet (which, at time of writing, is the ''only'' implementation of Ultraviolet), the following managed references are required:

* **Newtonsoft.Json.dll**: Used by the Nucleus library to load JSON files.
* **TwistedLogik.Gluon.dll**: Ultraviolet's OpenGL bindings.
* **TwistedLogik.Nucleus.dll**: The "core library" containing useful collection classes, extension methods, code contracts, etc.
* **TwistedLogik.Ultraviolet.dll**: The Ultraviolet Framework core library.
* **TwistedLogik.Ultraviolet.OpenGL.dll**: The OpenGL implementation of the Ultraviolet Framework.
* **TwistedLogik.Ultraviolet.BASS.dll**: The default audio subsystem, implemented using the [BASS audio library](lhttp://www.un4seen.comnk).
* **TwistedLogik.Ultraviolet.SDL2.dll**: Ultraviolet's SDL2 bindings.

Several of the assemblies listed above have dependencies on unmanaged libraries which can be found in the ``x86`` and ``x64`` subdirectories of the ``References`` folder. These are:

* **SDL2.dll**: Simple DirectMedia Layer
* **bass.dll**: BASS Audio Library
* **bass_fx.dll**: BASS_FX extension to BASS Audio

To add these references, create the following folder structure within your application's project:

* x86
  * win32nt
  * SDL2.dll
  * bass.dll
  * bass_fx.dll
* x64
  * win32nt
  * SDL2.dll
  * bass.dll
  * bass_fx.dll

Then, open the Properties window in Visual Studio and make sure that all of the above unmanaged libraries have their '''Build Action''' set to ''None'' and '''Copy to Output Directory''' set to ''Copy if newer''. 

The Ultraviolet Framework will automatically load whichever set of libraries is required depending on whether the application is running in 32-bit mode or 64-bit mode. This means that an Ultraviolet-based game can be compiled into an AnyCPU binary that will work on either 64-bit or 32-bit systems, so long as the necessary native libraries are packaged alongside the executable.

## Creating the Ultraviolet Host

Every Ultraviolet-based application requires an Ultraviolet host, which is the object responsible for creating and managing the Ultraviolet context. Ultraviolet provides a standard host for game development, the ``UltravioletApplication`` class in the ``TwistedLogik.Ultraviolet`` namespace. This host creates a single, dedicated window for your application, and it is the simplest way to get up and running with Ultraviolet.

This sample creates an Ultraviolet host by inheriting from the aforementioned ``UltravioletApplication`` class and instantiating the derived class within the program's ``Main()`` function:

```csharp
public class Game : UltravioletApplication
{
    public Game() : base("TwistedLogik", "Ultraviolet Sample 1") { }

    public static void Main(string[] args)
    {
        using (var game = new Game())
        {
            game.Run();
        }
    }
}
```

There are several things to take note of in the above code. First, take a look at the class' constructor.

```csharp
public Game() : base("TwistedLogik", "Ultraviolet Sample 1") { }
```

The ``UltravioletApplication`` class requires two parameters for its constructor: your company or organization name, and the name of your application. These values are used to determine where Ultraviolet should save the application's engine settings, such as the window size and state. In this example, they will be stored in the ``%LocalAppData%\TwistedLogik\Ultraviolet Sample 1`` folder.

Now let's examine the ``Main()`` method.

```csharp
public static void Main(string[] args)
{
    using (var game = new Game())
    {
        game.Run();
    }
}
```

The ``UltravioletApplication`` class implements ``IDisposable``, so we instantiate our instance inside of a ``using`` statement to ensure that it is properly cleaned up when the application exits. Then we call the ``Run()`` method to enter the game's main loop. This method will block until the game exits, and cleanup is handled within ``UltravioletApplication`` itself, so no additional code is required here.

## Creating the Ultraviolet Context

The above code will not compile, however, because we are missing a critical piece: the Ultraviolet context. Instantiating this context is the Ultraviolet host's most important job, and it is done within the abstract ``OnCreatingUltravioletContext()`` method of the ``UltravioletApplication`` class.

```csharp
protected override UltravioletContext OnCreatingUltravioletContext()
{
    return new OpenGLUltravioletContext(this);
}
```

Because we wish to use the OpenGL implementation of Ultraviolet, we return an instance of the ``OpenGLUltravioletContext`` class, found in the ``TwistedLogik.Ultraviolet.OpenGL`` namespace. We pass in a reference to the Ultraviolet host, our application object, as the sole argument to the context's constructor.

If we wished to do so, this would also be where we would specify the Ultraviolet Framework's configuration settings:

```csharp
protected override UltravioletContext OnCreatingUltravioletContext()
{
    var configuration = new OpenGLUltravioletConfiguration();
    /* set up configuration */
    return new OpenGLUltravioletContext(this, configuration);
}
```

## Result

With our Ultraviolet host complete and our context properly created, we can now compile and run our application. Doing so will display the following screen:

![Figure1](http://wiki.ultraviolet.tl/images/3/3c/Sample1_Figure1.jpg)

The cornflower blue background is an indication that our context has been properly instantiated and that the graphics subsystem is working correctly.
