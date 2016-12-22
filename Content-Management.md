## Overview

Most games use more than just simple geometry; they require content assets like textures, music, and sound effects to really bring them to life. This sample demonstrates how to use Ultraviolet's content pipeline to load these assets into an application. We will build upon the previous sample, replacing our spinning triangle's vertex colors with a loaded texture.

## Creating a Content Manager

The first thing we must do is create an instance of the `ContentManager` class. Ultraviolet's content managers are containers which are responsible for loading and managing a collection of related assets&mdash;for example, one content manager might contain the assets for a particular level, while another content manager might contain assets which are used globally. Once loaded, assets are stored in the content manager's cache. Disposing the content manager will dispose of any assets it contains.

As usual, we'll create our content manager inside of our `OnLoadingContent()` method.

```csharp
protected override void OnLoadingContent()
{
    this.content = ContentManager.Create("Content");

    // ...

    base.OnLoadingContent();
}

// ....

private ContentManager content;
```

The parameter given to `ContentManager.Create()` is the content manager's _root directory_. When assets are loaded through this content manager, their paths are relative to this directory. Here, we specify that everything loaded through our content manager will be held in a directory called `Content`.

Since we've decided that our assets will be stored in the `Content` directory, we need to be sure to add that directory to our project. While we're at it, we'll also add a `Textures` subdirectory under `Content` for storing our textures. This sample makes use of a texture called `Triangle.png`; it's available in the {{SamplesDownload|sample projects archive}}.

When we add any content file to a project, it's important to make sure that its file properties in Visual Studio are set such that **Build Action** is _None_ and **Copy to Output Directory** is _Copy if newer_. This will ensure that the file is copied to the application's bin folder so that it is available to load at runtime.

Assets can be loaded by passing their path (relative to the content manager's root directory) to the `Load<T>()` method on our content manager, as below:

```csharp
var texture = content.Load<Texture2D>("path/to/my/texture");
```

However, this sample will not load its assets in this way. Instead, it will make use of Ultraviolet's _content manifests_.

## Content Manifests

A content manifest is a listing of related assets. Using content manifests provides a number of benefits:
* Content can be managed in a centralized data file, making it easier to maintain.
* Content can be preloaded into the content manager in a single call, simplifying loading code.
* Content is loaded in a deterministic order, allowing it to be referenced by its integer index (useful when, for example, game clients are communicating over a network).
* Content can be given a "friendly name" which makes it easy to reference through Ultraviolet's object loader.

To add a content manifest to our application, we first create a folder to contain it: `Content/Manifests`. Then we just need to add a new XML file to the project. We'll call this one `Global.manifest`, in order to signify that it contains our globally-available content assets. 

Again, make sure that the manifest's file properties are set so that it will be output to the application's bin directory.

Content manifests are straightforward XML files. The one we're going to use for this sample looks like this:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<ContentManifest Name="Global">
  <ContentGroup Name="Textures" Directory="Textures" Type="TwistedLogik.Ultraviolet.Graphics.Texture2D">
    <Asset Name="Triangle">Triangle</Asset>
  </ContentGroup>
</ContentManifest>
```

A content manifest can contain multiple content groups, each of which contains a single type of asset. In this case, we have a single content group, _Textures_, which contains our global texture assets. Each content group can be given a different root directory, which is relative to the root directory of the content manager which loads the manifest. In our case, this means that the root directory of the _Textures_ group will be `Content/Textures`.

Within each group, we define a list of `<Asset>` elements. The `Name` attribute specifies the asset's "friendly name," which we will use later. The element value is the path to the asset file to load, relative to the group's root directory.

Note that we do not specify the asset file's extension here. You can specify a file extension if necessary&mdash;for example, if you have multiple files with the same name, but different extensions&mdash;but generally, it's best to give your assets unique names and let Ultraviolet figure out the extensions. Doing so will make [[content preprocessing]] easier to manage.

Once we've created our manifest file, we can load it into our content manager. We'll do this by creating a new method, called `LoadContentManifests()`, and calling it in `OnLoadingContent()`.

```csharp
this.content = ContentManager.Create("Content");
LoadContentManifests();
```

This new method will examine the `Content/Manifests` directory and load anything it finds there into our content manager.

```csharp
private void LoadContentManifests()
{
    var uvContent = Ultraviolet.GetContent();

    var contentManifestFiles = this.content.GetAssetFilePathsInDirectory("Manifests");
    uvContent.Manifests.Load(contentManifestFiles);
}
```

## Loading a Texture

Now that we've loaded our content manifest, we can use it to load our texture. The first thing we'll do is add an _asset library_ to our application. An asset library provides a way for us to easily and efficiently reference a particular content asset from within our codebase.

We start by adding a new file `GlobalTextureID.cs` under a new folder `Assets`. For now, its content is very simple:

```csharp
using TwistedLogik.Ultraviolet.Content;

namespace UltravioletSample.Assets
{
    public static class GlobalTextureID
    {
        public static readonly AssetID Triangle;
    }
}
```

The `GlobalTextureID` class is our asset library, containing asset identifiers for our manifest's texture assets. 

We populate this library using the `PopulateAssetLibrary()` method provided by the `ContentManifestGroup` class, which we'll add to `LoadContentManifests()`.

```csharp
private void LoadContentManifests()
{
    var uvContent = Ultraviolet.GetContent();

    var contentManifestFiles = this.content.GetAssetFilePathsInDirectory("Manifests");
    uvContent.Manifests.Load(contentManifestFiles);

    uvContent.Manifests["Global"]["Textures"].PopulateAssetLibrary(typeof(GlobalTextureID));
}
```

Here, we specify that the _Textures_ group of the _Global_ manifest should be used to populate the asset identifiers of `GlobalTextureID`. Ultraviolet will match each field on `GlobalTextureID` with the asset that has the same "friendly name," if one exists. From this point on, we can use the value of `GlobalTextureID.Triangle` to reference that particular asset without needing to specify the asset path.

Let's do so now by retrieving our texture.

```csharp
protected override void OnLoadingContent()
{
    // ...

    this.texture = this.content.Load<Texture2D>(GlobalTextureID.Triangle);

    // ...

    base.OnLoadingContent();
}

// ...

private Texture2D texture;
```

## Rendering the Texture

Now that we've loaded our texture, we can render it by making some minor changes to our `OnDrawing()` method from Sample 3. Where we initialize our `BasicEffect` instance, we disable vertex colors and instead enable texturing:

```csharp
effect.World              = Matrix.CreateRotationY((float)(2.0 * Math.PI * time.TotalTime.TotalSeconds));
effect.View               = Matrix.CreateLookAt(new Vector3(0, 0, 5), Vector3.Zero, Vector3.Up);
effect.Projection         = Matrix.CreatePerspectiveFieldOfView((float)Math.PI / 4f, aspectRatio, 1f, 1000f);
effect.TextureEnabled     = true;
effect.Texture            = texture;
effect.VertexColorEnabled = false;
```

We also need to make a slight modification to the vertex buffer which we used in the previous sample. Whereas before we were using the `VertexPositionColor` vertex structure, we now want to use the `VertexPositionColorTexture` structure. This will allow us to specify texture coordinates for each of the rendered triangle's vertices.

```csharp
protected override void OnLoadingContent()
{
    // etc.

    this.vbuffer = VertexBuffer.Create<VertexPositionColorTexture>(3);
    this.vbuffer.SetData<VertexPositionColorTexture>(new[]
    {
        new VertexPositionColorTexture(new Vector3(0, 1, 0), Color.Lime, new Vector2(0, 1)),
        new VertexPositionColorTexture(new Vector3(1, -1, 0), Color.Blue, new Vector2(1, 1)),
        new VertexPositionColorTexture(new Vector3(-1, -1, 0), Color.Red, new Vector2(0, 0))
    });

    // etc.
}
```

## Result

With our changes in place, running the sample application will produce the same spinning triangle as before, but this time it will be textured with the image we loaded through our content manager.

![Figure 1](http://wiki.ultraviolet.tl/images/Sample4_Figure1.jpg)