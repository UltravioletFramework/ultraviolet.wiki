Ultraviolet 2018.04 extends the Framework's text rendering functionality by adding support for the FreeType2 font library. This allows your application to make use of traditional vector-based font formats, such as TrueType (`.ttf`) and OpenType (`.otf`), rather than relying on manually-created bitmap font textures.

## Enabling FreeType2 Fonts
Due to its reliance on several additional native dependencies, Ultraviolet's FreeType2 functionality is implemented as an optional plugin. This plugin is implemented by the `Ultraviolet.FreeType2` library, which is available through NuGet.

Once you have added a reference to this library, configuration is simple: during context configuration, add an instance of the `Ultraviolet.FreeType2.FreeTypePlugin` class to the `Plugins` collection exposed by the `UltravioletConfiguration` object.

```csharp
protected override UltravioletContext OnCreatingUltravioletContext()
{
    var configuration = new OpenGLUltravioletConfiguration();
    configuration.Plugins.Add(new Ultraviolet.FreeType2.FreeTypeFontPlugin());

    return new OpenGLUltravioletContext(this, configuration);
}
``` 

When this plugin is initialized, it will register the content importers and processors necessary to load the new font formats.

## Using FreeType2 Fonts
The new `UltravioletFont` abstract class represents any renderable font, including both the old `SpriteFont` class and the new `FreeTypeFont` class. If you use `ContentManager` to load an asset as an instance of `UltravioletFont`, it will create either an instance of `SpriteFont` or an instance of `FreeTypeFont` depending on the type of file being loaded. 

Generally speaking, your code should avoid direct references to either of the implementing classes, and reference `UltravioletFont` exclusively; this will make the choice of font format largely irrelevant to your code. The one place where you need to be explicit about what kind of font you're loading is in content manifests, where instances of `SpriteFont` and instances of `FreeTypeFont` must be declared as separate content groups:

```xml
<ContentGroup Name="Fonts" Directory="Fonts" Type="Ultraviolet.Graphics.Graphics2D.SpriteFont">
  <Asset Name="SegoeUI">SegoeUI</Asset>
</ContentGroup>
<ContentGroup Name="FreeTypeFonts" Directory="Fonts" Type="Ultraviolet.FreeType2.FreeTypeFont, Ultraviolet.FreeType2">
  <Asset Name="Inconsolata">Inconsolata</Asset>
</ContentGroup>
```

All of the text rendering systems have been updated to accept `UltravioletFont` where they previously accepted `SpriteFont`, so once the font is loaded everything else should work exactly as it did before.