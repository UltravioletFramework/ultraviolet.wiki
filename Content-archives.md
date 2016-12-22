## Overview

A _content archive_ is a single binary file which contains a collection of content assets. Creating these archives is necessary on some platforms, like Android, but they can be used on any platform which Ultraviolet supports.

Content archives ensure that the directory structure of your content files remains intact on platforms which otherwise do not support such hierarchies, and in general ensure that content files can be accessed in a consistent manner regardless of the capabilities and limitations of the underlying operating system and file IO APIs.

## Generating Archives

A content archive can be generated from a content directory using the `uvarchive` command line utility. This utility is found at `Program Files (x86)\Ultraviolet Framework\v1.1\Tools` when the Framework is installed on Windows; the installer should automatically add this directory to your `PATH` variable.

To generate an archive file `Output.uvarc` from a content directory `Content`, use the `-pack` command:

    uvarchive -pack Output Content

To list the files contained in an archive, use the -list command:

    uvarchive -list Archive

## Using Archives

Once you've generated a `.uvarc` file, you need to load it into your application as an instance of the `ContentArchive` class, then set it as the Framework's file source using the `FileSource` property of the `FileSystemService` class.

An easier way to do this is to use the methods provided by `UltravioletApplication` and `UltravioletActivity` which load the file source from a manifest resource stream. Set the archive file's Build Action to ''Embedded Resource'', then call `SetFileSourceFromManifestIfExists()`:

```csharp
protected override void OnInitialized()
{
    SetFileSourceFromManifestIfExists("MyDefaultNamespace.MyContentArchive.uvarc");

    base.OnInitialized();
}
```