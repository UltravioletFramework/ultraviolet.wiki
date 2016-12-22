## Overview

The ability to efficiently render large amounts of text is essential for any game, especially those which have complex user interfaces. This sample describes how to use Ultraviolet's `TextFormatter` and `SpriteFont` classes to format, lay out, and render text.

## Sprite Fonts

Ultraviolet uses the `SpriteFont` class to represent a bitmap font. Every `SpriteFont` consists of four instances of `SpriteFontFace`, one for each supported font style: regular, italic, bold, and bold/italic. A `SpriteFontFace` encapsulates a texture containing the font's glyphs, plus any kerning information which is necessary to correctly display those glyphs.

For this sample, we'll create a new folder under `Content` called `Fonts`, which will hold both our font definition files and our font face textures. This sample uses two fonts: Garamond (represented by `Garamond.xml` and `GaramondTexture.png`) and Segoe UI (represented by `SegoeUI.xml` and `SegoeUITexture.png`). As always, after adding the relevant files to our project, we must ensure that their file properties are correctly set to ensure that they are copied to our output directory.

The following XML is the content of `Garamond.xml`:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<SpriteFont>
  <Face Style="Regular">
    <Texture>GaramondTexture</Texture>
    <TextureRegion>0 0 386 188</TextureRegion>
    <Kernings DefaultAdjustment="-2">
      <Kerning Pair="av">-3</Kerning>
      <Kerning Pair="an">-3</Kerning>
      <Kerning Pair="fo">-4</Kerning>
      <Kerning Pair="vi">-3</Kerning>
    </Kernings>
  </Face>
  <Face Style="Bold">
    <Texture>GaramondTexture</Texture>
    <TextureRegion>0 188 386 188</TextureRegion>
    <Kernings DefaultAdjustment="-2">
      <Kerning Pair="ld">-3</Kerning>
    </Kernings>
  </Face>
  <Face Style="Italic">
    <Texture>GaramondTexture</Texture>
    <TextureRegion>0 376 386 188</TextureRegion>
    <Kernings DefaultAdjustment="-2">
      <Kerning Pair="it">-1</Kerning>
      <Kerning Pair="li">-3</Kerning>
      <Kerning Pair="re">-3</Kerning>
    </Kernings>
  </Face>
  <Face Style="BoldItalic">
    <Texture>GaramondTexture</Texture>
    <TextureRegion>0 564 386 188</TextureRegion>
    <Kernings DefaultAdjustment="-3">
      <Kerning Pair="it">-2</Kerning>
      <Kerning Pair="li">-4</Kerning>
      <Kerning Pair="ld">-4</Kerning>
    </Kernings>
  </Face>
</SpriteFont>
```

This XML specifies that each of the font's four faces comes from a different region of a single texture, `GaramondTexture`. Note that if a font fails to define any of its four faces, attempting to use the missing face will cause the Ultraviolet Framework to fall back to using whichever remaining face is the closest match. For example, attempting to use a missing bold italic face will use the bold face instead, if bold is defined.

Also of note in this file is the kerning information defined by the `<Kernings>` element of each face. Kerning specifies how specific pairs of glyphs are aligned relative to each other. If kerning is zero, then characters come one after the other, with no space in between. However, this sometimes produces visually undesirable results, which is why tweaking individual character pairs is sometimes necessary. The `DefaultAdjustment` attribute specifies kerning for all character pairs in the face; the `<Kerning>` elements allow kerning to be set for specific character pairs.

As in our previous samples, we'll load these fonts by creating an asset library and modifying our global content manifest. In addition to our fonts, we'll also load some simple sprites, which will be used later.

_GlobalFontID.cs_

```csharp
public static class GlobalFontID
{
    public static readonly AssetID Garamond;
    public static readonly AssetID SegoeUI;
}
```

_GlobalSpriteID.cs_

```csharp
public static class GlobalSpriteID
{
    public static readonly AssetID OK;
    public static readonly AssetID Cancel;
}
```

_Global.manifest_

```xml
<?xml version="1.0" encoding="utf-8" ?>
<ContentManifest Name="Global">
  <ContentGroup Name="Fonts" Directory="Fonts" Type="TwistedLogik.Ultraviolet.Graphics.Graphics2D.SpriteFont">
    <Asset Name="Garamond">Garamond</Asset>
    <Asset Name="SegoeUI">SegoeUI</Asset>
  </ContentGroup>
  <ContentGroup Name="Sprites" Directory="Sprites" Type="TwistedLogik.Ultraviolet.Graphics.Graphics2D.Sprite">
    <Asset Name="OK">OK</Asset>
    <Asset Name="Cancel">Cancel</Asset>
  </ContentGroup>
</ContentManifest>
```

_Game.cs_

```csharp
protected override void OnLoadingContent()
{
    // ...

    this.spriteFontGaramond = this.content.Load<SpriteFont>(GlobalFontID.Garamond);
    this.spriteFontSegoe    = this.content.Load<SpriteFont>(GlobalFontID.SegoeUI);

    // ...
}

private void LoadContentManifests()
{
    var uvContent = Ultraviolet.GetContent();

    var contentManifestFiles = this.content.GetAssetFilePathsInDirectory("Manifests");
    uvContent.Manifests.Load(contentManifestFiles);

    uvContent.Manifests["Global"]["Fonts"].PopulateAssetLibrary(typeof(GlobalFontID));
    uvContent.Manifests["Global"]["Sprites"].PopulateAssetLibrary(typeof(GlobalSpriteID));
}

// ...

private SpriteFont spriteFontGaramond;
private SpriteFont spriteFontSegoe;
```

## The TextRenderer Class

Ultraviolet's `TwistedLogik.Ultraviolet.Graphics.Graphics2D.Text` namespace provides a number of classes for manipulating strings of text. Perhaps the most powerful of these is `TextRenderer`, which can parse, format, align, lay out, and render text using Ultraviolet's inline formatting commands. 

To get started with Ultraviolet's text rendering engine, we'll create a new instance of `TextRenderer` in `OnLoadingContent()`, as well as an instance of `SpriteBatch`.

```csharp
protected override void OnLoadingContent()
{
    // ...

    this.spriteBatch        = SpriteBatch.Create();
    this.textRenderer       = new TextRenderer();

    // ...
}

// ...

private SpriteBatch spriteBatch;
private TextRenderer textRenderer;
```

This is all you need to begin using `TextRenderer` for simple rendering scenarios. You can immediately begin using it inside `OnDrawing()`:

```csharp
protected override void OnDrawing(UltravioletTime time)
{
    spriteBatch.Begin(SpriteSortMode.Deferred, BlendState.AlphaBlend);

    var settings = new TextLayoutSettings(spriteFontGaramond, null, null, TextFlags.Standard);
    textRenderer.Draw(spriteBatch, "Hello, world!", Vector2.Zero, Color.White, settings);

    spriteBatch.End();

    base.OnDrawing(time);
}
```

However, this sample is going to delve into some of the more advanced functionality of `TextRenderer`, so we'll remove this code from `OnDrawing()` for now.

## Text Alignment

To demonstrate the `TextRenderer` class' ability to align text, we're going to create a new method, `DrawAlignedText()`, and call it from `OnDrawing()`.

```csharp

protected override void OnDrawing(UltravioletTime time)
{
    spriteBatch.Begin(SpriteSortMode.Deferred, BlendState.AlphaBlend);

    DrawAlignedText();

    spriteBatch.End();

    base.OnDrawing(time);
}

private void DrawAlignedText()
{
    var window = Ultraviolet.GetPlatform().Windows.GetPrimary();
    var width  = window.ClientSize.Width;
    var height = window.ClientSize.Height;

    var settingsTopLeft = new TextLayoutSettings(spriteFontSegoe, width, height, TextFlags.AlignTop | TextFlags.AlignLeft);
    textRenderer.Draw(spriteBatch, "Aligned top left", Vector2.Zero, Color.White, settingsTopLeft);

    var settingsTopCenter = new TextLayoutSettings(spriteFontSegoe, width, height, TextFlags.AlignTop | TextFlags.AlignCenter);
    textRenderer.Draw(spriteBatch, "Aligned top center", Vector2.Zero, Color.White, settingsTopCenter);

    var settingsTopRight = new TextLayoutSettings(spriteFontSegoe, width, height, TextFlags.AlignTop | TextFlags.AlignRight);
    textRenderer.Draw(spriteBatch, "Aligned top right", Vector2.Zero, Color.White, settingsTopRight);

    var settingsBottomLeft = new TextLayoutSettings(spriteFontSegoe, width, height, TextFlags.AlignBottom | TextFlags.AlignLeft);
    textRenderer.Draw(spriteBatch, "Aligned bottom left", Vector2.Zero, Color.White, settingsBottomLeft);

    var settingsBottomCenter = new TextLayoutSettings(spriteFontSegoe, width, height, TextFlags.AlignBottom | TextFlags.AlignCenter);
    textRenderer.Draw(spriteBatch, "Aligned bottom center", Vector2.Zero, Color.White, settingsBottomCenter);

    var settingsBottomRight = new TextLayoutSettings(spriteFontSegoe, width, height, TextFlags.AlignBottom | TextFlags.AlignRight);
    textRenderer.Draw(spriteBatch, "Aligned bottom right", Vector2.Zero, Color.White, settingsBottomRight);
}
```

Each of the six calls to `Draw()` in `DrawAlignedText()` draw a string of text in a different part of the screen, as specified by the `TextFlags` values passed to each `TextLayoutSettings` structure that we create. The `width` and `height` variables specify the size of the area within which to align the text; this is relative to the position vector passed to `Draw()`. In this case, we're using the entire screen as our layout area, but in theory any region could be used.

## Text Formatting Commands

The `TextRenderer` class can interpret Ultraviolet's standard text formatting commands, which can be used to dynamically change the style with which a string of text is being rendered. All such commands follow the same format of `|command_name:arguments|`, with `arguments` being optional for many commands. At time of writing, the following commands are supported:

* `|c:aarrggbb|`

  Changes the color with which the text is being rendered. If `aarrggbb` is omitted, the color is reverted to the default.

* `|font:name|`

  Changes the font with which the text is being rendered. If `name` is omitted, the font is reverted to the default.

* `|b|`

  Toggles the bold style on or off.

* `|i|`

  Toggles the italic style on or off.

* `|style:name|`

  Applies the specified preset style. If `name` is omitted, the default style is restored.

* `|icon:name|`

  Renders an inline icon.

* `||`

  Renders the pipe (|) character.

Text formatting commands are embedded directly into the string which is being rendered. For example, the string `"Hello, |c:ffff0000|world|c|!"` will render `Hello, world!` with the word `world` drawn in red.

The `font`, `style`, and `icon` commands require that the names passed to these commands first be registered with the instance of `TextRenderer` that is drawing the string. In this sample, we do so in the `OnLoadingContent()` method, immediately after instantiating the `TextRenderer`.

```csharp
this.textRenderer.RegisterFont("segoe", this.spriteFontSegoe);
this.textRenderer.RegisterFont("garamond", this.spriteFontGaramond);

this.textRenderer.RegisterStyle("preset1", new TextStyle() { Color = Color.Lime, Font = "garamond", Bold = true });
this.textRenderer.RegisterStyle("preset2", new TextStyle() { Color = Color.Red, Font = "garamond", Italic = true });

var spriteOK     = this.content.Load<Sprite>(GlobalSpriteID.OK);
var spriteCancel = this.content.Load<Sprite>(GlobalSpriteID.Cancel);

this.textRenderer.RegisterIcon("ok", spriteOK[0]);
this.textRenderer.RegisterIcon("cancel", spriteCancel[0]);
```

To demonstrate these commands, we'll create a second rendering method called `DrawColoredAndStyledText()`.

```csharp
protected override void OnDrawing(UltravioletTime time)
{
    spriteBatch.Begin(SpriteSortMode.Deferred, BlendState.AlphaBlend);

    DrawAlignedText();
    DrawColoredAndStyledText();

    spriteBatch.End();

    base.OnDrawing(time);
}

private void DrawColoredAndStyledText()
{
    var window = Ultraviolet.GetPlatform().Windows.GetPrimary();
    var width  = window.ClientSize.Width;
    var height = window.ClientSize.Height;

    if (textLayoutResult.Settings.Width != width || textLayoutResult.Settings.Height != height)
    {
        const string text = 
            "Ultraviolet Formatting Commands\n" +
            "\n" +
            "||c:AARRGGBB| - Changes the color of text.\n" + 
            "|c:FFFF0000|red|c| |c:FFFF8000|orange|c| |c:FFFFFF00|yellow|c| |c:FF00FF00|green|c| |c:FF0000FF|blue|c| |c:FF6F00FF|indigo|c| |c:FFFF00FF|magenta|c|\n" +
            "\n" +
            "||font:name| - Changes the current font.\n" +
            "We can |font:segoe|transition to a completely different font|font| within a single line\n" +
            "\n" +
            "||b| and ||i| - Changes the current font style.\n" +
            "|b|bold|b| |i|italic|i| |b||i|bold italic|i||b|\n" +
            "\n" +
            "||style:name| - Changes to a preset style.\n" +
            "|style:preset1|this is preset1|style| |style:preset2|this is preset2|style|\n" +
            "\n" +
            "||icon:name| - Draws an icon in the text.\n" +
            "[|icon:ok| OK] [|icon:cancel| Cancel]";

        var settings = new TextLayoutSettings(spriteFontGaramond, width, height, TextFlags.AlignMiddle | TextFlags.AlignCenter);
        textRenderer.CalculateLayout(text, textLayoutResult, settings);
    }

    textRenderer.Draw(spriteBatch, textLayoutResult, Vector2.Zero, Color.White);
}

// ...

private readonly TextLayoutResult textLayoutResult = new TextLayoutResult();
```

Note that there is an important difference between this method and `DrawAlignedText()`. When we pass a raw string directly to `TextRenderer.Draw()`, the text rendering engine must lex the string, parse its formatting commands, and position the resulting text within the specified layout area, _every single frame_. When dealing with large or complicated strings, this can be very inefficient. Fortunately, the `TextRenderer` class allows us to cache the output of any of the text rendering engine's stages, so we can avoid unnecessary recalculations.

Using the `CalculateLayout()` method, the `DrawColoredAndStyledText()` method is caching the result of the last stage&mdash;layout&mdash;and only updating it when the size of the screen changes. We can simply pass the resulting `TextLayoutResult` object into `TextRenderer.Draw()` in the place of our raw string, allowing the rendering engine to skip the steps that we've already performed.

## Result

Running this application will display several blocks of formatted text with various layout settings.

![Sample 1](http://wiki.ultraviolet.tl/images/Sample6_Figure1.jpg)