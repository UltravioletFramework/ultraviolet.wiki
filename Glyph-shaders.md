## Overview

Added in Ultraviolet Framework 1.3, glyph shaders provide a way to exercise additional control over text rendering. A glyph shader is a piece of code which is executed every time the text renderer draws a glyph of text, and which can modify that glyph's rendering parameters, such as color, scale, and so on.

## Defining Glyph Shaders

To create a new glyph shader, you must create a class which inherits from the `GlyphShader` class found in `TwistedLogik.Ultraviolet.Graphics`. This base class defines a single abstract method, `Execute()`, which is called for each glyph that is rendered.

The `Execute()` method takes three parameters:

* **`context`**

  The glyph shader context. Contains the length of the source text and the offset of the text block which is currently being rendered within that text.

* **`data`**

  The glyph data. This contains all of the rendering parameters which the glyph shader can modify.

* **`index`**

  The index of the glyph being rendered within the overall text.

The code below is an example of a glyph shader which causes glyphs to wobble up and down.

```csharp
private class RainbowGlyphShader : GlyphShader
{
    public override void Execute(ref GlyphShaderContext context, ref GlyphData data, Int32 index)
    {
        var timeoffset = (Int32)(DateTime.UtcNow.TimeOfDay.TotalMilliseconds / 50);
        data.Color = colors[(index + timeoffset) % colors.Length];
    }

    private static readonly Color[] colors = new[] { Color.Red, Color.Orange, Color.Yellow, Color.Green, Color.Blue, Color.Indigo, Color.Violet };
}
```

The code below is an example of a glyph shader which causes glyphs to rotate through the colors of the rainbow.

```csharp
private class WavyGlyphShader : GlyphShader
{
    public override void Execute(ref GlyphShaderContext context, ref GlyphData data, Int32 index)
    {
        var timeoffset = (Int32)(DateTime.UtcNow.TimeOfDay.TotalMilliseconds / 50);
        var angle = (((timeoffset + index) % 10) / 10.0) * Math.PI * 2.0;
        data.Y += (Single)Math.Cos(angle) * 4f;
    }
}
```

## Using Glyph Shaders

The `TextRenderer` class has a new `RegisterGlyphShader()` method which associates a name with a particular glyph shader instance.

```csharp
textRenderer = new TextRenderer();
textRenderer.RegisterGlyphShader("wavy", new WavyGlyphShader());
textRenderer.RegisterGlyphShader("rainbow", new RainbowGlyphShader());
```

A glyph shader can be activated by inserting the `&#124;shader&#124;` command at the appropriate position within the text.

```csharp
textRenderer.Draw(spriteBatch, "Hello, world! |shader:wavy|This is a test of |shader:rainbow|glyph shaders|shader|!", Vector2.Zero, Color.White, settings);
```

Note that glyph shaders can be nested; activating a second glyph shader while a first glyph shader is already active will cause both shaders to be active until one of them is deactivated.

## Example
![Glyph shaders example image](http://wiki.ultraviolet.tl/images/Ex_glyphshaders.gif)
