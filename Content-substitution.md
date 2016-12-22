## Overview

As part of its support for cross-platform development, version 1.1 of the Ultraviolet Framework introduces _content substitution_, which allows an instance of `ContentManager` to automatically substitute one asset for another depending on the properties of the runtime operating environment.

## DPI Substitution

Currently, the only variable which Ultraviolet cares about when performing content substitution is the current platform's pixel density, measured in dots per inch (DPI). Following the conventions set by Android, Ultraviolet places the current environment into one of a number of "density buckets" which represent a range of DPI values. These buckets are exposed by the `ScreenDensityBucket` enumeration:

```csharp
public enum ScreenDensityBucket
{
    Desktop,
    Low,
    Medium,
    High,
    ExtraHigh,
    ExtraExtraHigh,
    ExtraExtraExtraHigh,
}
```

For the time being, all desktop platforms always report the same pixel density, regardless of the display's actual DPI. This may change in the future!

As mentioned previously, these buckets match those used by Android; see the [Android documentation](http://developer.android.com/guide/practices/screens_support.html) for more information on the DPI ranges that they encompass.

Each of the above density buckets has a corresponding "short name" which is used when performing content substitution. These are:

* pcdpi
* ldpi
* mdpi
* hdpi
* xhdpi
* xxhdpi
* xxxhdpi

When Ultraviolet loads a content asset, it will now check to see if there are any possible alternative versions of that asset which are a better match for the current DPI. It does this by looking for copies of the asset which have the same name, but which are also suffixed with a DPI name.

As an example, consider an asset called `Example.png`:

* Textures
 * Example.png
 * Example-hdpi.png
 * Example-xhdpi.png

Assume that we are loading the asset on an device in the `ExtraExtraHigh` density bucket. When we call `content.Load<Texture2D>("Textures/Example")`, Ultraviolet will first check to see whether there is an asset called `Example-xxhdpi`. In this case, there is none, so it moves to the next highest density bucket, `ExtraHigh`. It sees that there is an asset called `Example-xhdpi` and decides that this is the best match for what was requested.

If we run this same code on a desktop platform, then Ultraviolet will determine that there are no matches for the `pcdpi` density bucket, and since `pcdpi` is the smallest possible bucket, it will decide that no substitution is possible and simply load `Example.png`.

Note that substitution is only performed if no file extension is specified in `Load<T>()`; specifying a fully-qualified file name will always retrieve exactly the file that was specified.
