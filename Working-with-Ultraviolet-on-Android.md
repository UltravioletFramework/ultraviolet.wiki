## Overview

Version 1.1 of the Ultraviolet Framework brings with it support for the Android operating system. This article details the steps needed to get an Ultraviolet project working on this platform.

## The Basics

Due to the requirements of the SDL2 library, Ultraviolet-based applications require Android 3.1 (SDK Version 12). Furthermore, because Ultraviolet is a .NET project, you will need to install the [Xamarin](http://xamarin.com/) framework in order to build and deploy Ultraviolet-based applications which target Android.

Ultraviolet now provides Android-targeted copies of all of its core libraries, which can be found in the `Program Files (x86)\Ultraviolet Framework\v1.1\References\Android` directory. In addition to the core libraries, the `TwistedLogik.Ultraviolet.Android.dll` compatibility shim must also be included as a reference in any project which targets Android. This assembly is responsible for providing Ultraviolet with services that provide platform-specific functionality.

Ultraviolet also provides Android-targeted binaries for all of its native dependencies; these can be found at `Program Files (x86)\Ultraviolet Framework\v1.1\Dependencies\Android`. Add them to the root of your project with the following directory structure, **making sure that each `.so` file has its Build Action set to `AndroidNativeLibrary`:**

* (project root)
 * lib
  * armeabi
    * libSDL2.so
    * libSDL2main.so
    * libbass.so
    * libbass_fx.so
  * armeabi-v7a
    * libSDL2.so
    * libSDL2main.so
    * libbass.so
    * libbass_fx.so
  * x86
    * libSDL2.so
    * libSDL2main.so
    * libbass.so
    * libbass_fx.so

This will ensure that your Android package works correctly on all supported Android platforms.

Your code should be mostly compatible between platforms, with the exception of the Ultraviolet host. If you are using the built-in `UltravioletApplication` host, you will need to replace it with `UltravioletActivity`. If you're sharing code between platforms, you can do this with a simple `#ifdef`:

```csharp
#if ANDROID
    [Android.App.Activity(Label = "GameActivity", MainLauncher = true, ConfigurationChanges = 
        Android.Content.PM.ConfigChanges.Orientation | 
        Android.Content.PM.ConfigChanges.ScreenSize | 
        Android.Content.PM.ConfigChanges.KeyboardHidden)]
    public class Game : UltravioletActivity
#else
    public class Game : UltravioletApplication
#endif
```

## Content

Ultraviolet applications must package their content assets into an ''Ultraviolet content archive'' file. This can be done using a new utility called `uvarchive`, like so:

    uvarchive -pack ContentOutput ContentInput

The above command will pack the contents of the `ContentInput` directory into an archive called `ContentOutput.uvarc`. Once the content archive has been generated, add the resulting `.uvarc` file to your Android project and change the file properties so that it is an ''Embedded Resource''. Then you can specify that this archive is the source of your content files by calling the `SetFileSourceFromManifestIfExists()` method:

```csharp
protected override void OnInitialized()
{
    SetFileSourceFromManifestIfExists("YourDefaultNamespace.YourContentArchive.uvarc");

    base.OnInitialized();
}
```

The `uvarchive` utility is installed at `Program Files (x86)\Ultraviolet Framework\v1.1\Tools`, which should be added to your `PATH` variable by the installer.

## Linking

When using Xamarin's linker to reduce the size of your Android package, you must add `System.Core` to the linker's skip list. This is due to the fact that Ultraviolet's Gluon library relies on the use of expression trees to construct the delegates which it uses to represent OpenGL function calls.