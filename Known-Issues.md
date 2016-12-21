* **The imported project "C:\Program Files (x86)\MSBuild\Microsoft\VisualStudio\v14.0\CodeSharing\Microsoft.CodeSharing.CSharp.targets" was not found...** 

_This issue has been fixed in Visual Studio 2015 Update 1._

As of version 1.3, Ultraviolet makes use of Shared Projects in order to share code between its Desktop and Android builds (and potentially a future iOS build). This error means that Visual Studio is not configured to understand this project type, and as a result, Ultraviolet will not load or compile correctly. If you encounter this error, please consult [this blog post] for potential workarounds.
If you're using Visual Studio 2013, make sure you're using the latest update. If you continue to have issues, try installing the [Shared Project Reference Manager] extension.

* **Building the Samples**

If you encounter errors when attempting to build Ultraviolet Framework Samples.sln, make sure that you've previously built the corresponding configuration (i.e. Debug, Release, or Signed) of TwistedLogik.Ultraviolet.sln. The first sample project runs a script which copies the latest versions of the Ultraviolet assemblies from the Binaries folder to the Ultraviolet Framework Samples\Dependencies folder, and this script will fail if they don't exist.

* **General Compatibility**

Ultraviolet is still in the early stages of its development, and as such it has not yet been fully tested on a wide range of hardware. If you encounter compatibility issues on your machine, please [register an issue on GitHub]() so we can try to address it!
