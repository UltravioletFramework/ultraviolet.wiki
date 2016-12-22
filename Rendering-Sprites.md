## Overview

The bulk of any 2D game's rendering code will undoubtedly be responsible for drawing animated sprites. The Ultraviolet Framework provides built-in support for sprites via the `Sprite` and `SpriteBatch` classes. This sample will demonstrate how to load sprite data via Ultraviolet's content subsystem and efficiently render it using these classes.

## Creating a Texture Atlas

In Ultraviolet, a `Sprite` is a collection of `SpriteAnimation` objects, which are themselves collections of `SpriteFrame` objects. 

Each of a sprite's frames represents a particular image. Because we want to minimize the number of state changes in our game's rendering code, it's best if we keep all of our sprite frames on a single texture. Manually creating and updating this texture can be cumbersome, however, especially if your game contains a large number of sprites. In order to alleviate this inconvenience, Ultraviolet can automatically generate _texture atlases_ by packing individual images together onto a single, larger texture at runtime.

The images which make up the sprite used in this sample project will be stored in a new folder under `Content` called `Sprites/Textures`. Our explosion sprite is made up of 29 frames of animation, named `Explosion_01.png` through `Explosion_29.png`. We will place these files into `Sprites/Textures`, making sure to set their file properties so that they are copied to our output directory at runtime.

Then, we need to create the XML file that represents our sprite's texture atlas. We'll call it `Explosion.xml` and place it in the same folder as the image files.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<TextureAtlas>
  <Metadata>

  </Metadata>
  <Images>
    <Include>Explosion_*.png</Include>
  </Images>
</TextureAtlas>
```

The `<Metadata>` element is used to specify the texture atlas' properties, allowing us to change things like its size or the padding between its cells. For now, we will leave it blank to indicate that we want to use the defaults provided by Ultraviolet. The `<Images>` element specifies which image files will be included in this texture atlas. Here, we indicate that we want to include every file in the same folder as the texture atlas' XML file which matches the pattern `Explosion_*.png`.

At this point, we can use a `ContentManager` to load an instance of the `TextureAtlas` class from our `Explosion.xml` file. However, we won't be doing so directly; our sprite will load it for us.

## Creating a Sprite

Like texture atlases, sprites are also defined by XML files. We'll create a new file to define our explosion sprite, called `Explosion.sprite`, and place it in the root of the `Sprites` directory. 

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Sprite>
  <Animations>
    <Animation Name="Explosion">
      <Frames Atlas="Textures/Explosion" Duration="50" OriginX="50" OriginY="50">
        <Frame AtlasCell="Explosion_01" />
        <Frame AtlasCell="Explosion_02" />
        <Frame AtlasCell="Explosion_03" />
        <Frame AtlasCell="Explosion_04" />
        <Frame AtlasCell="Explosion_05" />
        <Frame AtlasCell="Explosion_06" />
        <Frame AtlasCell="Explosion_07" />
        <Frame AtlasCell="Explosion_08" />
        <Frame AtlasCell="Explosion_09" />
        <Frame AtlasCell="Explosion_10" />
        <Frame AtlasCell="Explosion_11" />
        <Frame AtlasCell="Explosion_12" />
        <Frame AtlasCell="Explosion_13" />
        <Frame AtlasCell="Explosion_14" />
        <Frame AtlasCell="Explosion_15" />
        <Frame AtlasCell="Explosion_16" />
        <Frame AtlasCell="Explosion_17" />
        <Frame AtlasCell="Explosion_18" />
        <Frame AtlasCell="Explosion_19" />
        <Frame AtlasCell="Explosion_20" />
        <Frame AtlasCell="Explosion_21" />
        <Frame AtlasCell="Explosion_22" />
        <Frame AtlasCell="Explosion_23" />
        <Frame AtlasCell="Explosion_24" />
        <Frame AtlasCell="Explosion_25" />
        <Frame AtlasCell="Explosion_26" />
        <Frame AtlasCell="Explosion_27" />
        <Frame AtlasCell="Explosion_28" />
        <Frame AtlasCell="Explosion_29" />
      </Frames>
    </Animation>
  </Animations>
</Sprite>
```

As stated before, a `Sprite` consists of multiple `SpriteAnimation`s, each of which consists of one or more `SpriteFrame`s. The structure of a sprite definition file reflects this. The `<Sprite>` root element contains a single `<Animations>` element which contains multiple `<Animation>` elements. Each `<Animation>` element contains a single `<Frames>` element which contains multiple `<Frame>` elements.

Each frame must specify the texture where it can be found, its position on that texture, and the duration for which it will be displayed before advancing to the next frame. These values are specified as attributes on the `<Frame>` element&mdash;though in fact, they can be placed on any element in the sprite definition, and will apply to all of that element's descendant frames.

Because we are using a texture atlas, the relevant attributes are:

* **Atlas**

  The asset path of the texture atlas that contains the frame.

* **AtlasCell**

  The name of the cell on the atlas that corresponds to the frame. By default, this matches the file name of the original image that was packed onto the atlas.

If we were manually creating the sprite texture, we would need to specify a different set of attributes:

* **Texture**

  The asset path of the texture that contains the frame.

* **X**

  The x-coordinate of the frame on its texture.

* **Y**

  The y-coordinate of the frame on its texture.

* **Width**

  The width of the frame on its texture.

* **Height**

  The height of the frame on its texture.

Some additional attributes apply in either case:

* **Duration**

  The length of time for which the frame is displayed before advancing to the next frame, in milliseconds.

* **OriginX**

  The x-coordinate of the cell's origin, which is the point around which the cell is positioned and rotated.

* **OriginY**

  The y-coordinate of the cell's origin, which is the point around which the cell is positioned and rotated.

Now that we've created our sprite definition, we can load it as an instance of the `Sprite` class using a `ContentManager`. First, we'll begin by creating an asset library for our sprites, called `GlobalSpriteID`.

```csharp
public static class GlobalSpriteID
{
    public static readonly AssetID Explosion;
}
```

We'll also need to add it to our content manifest:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<ContentManifest Name="Global">
  <ContentGroup Name="Sprites" Directory="Sprites" Type="TwistedLogik.Ultraviolet.Graphics.Graphics2D.Sprite">
    <Asset Name="Explosion">Explosion</Asset>
  </ContentGroup>
</ContentManifest>
```

And don't forget to populate the asset library.

```csharp
private void LoadContentManifests()
{
    var uvContent = Ultraviolet.GetContent();

    var contentManifestFiles = this.content.GetAssetFilePathsInDirectory("Manifests");
    uvContent.Manifests.Load(contentManifestFiles);

    uvContent.Manifests["Global"]["Sprites"].PopulateAssetLibrary(typeof(GlobalSpriteID));
}
```

## Loading and Updating the Sprite

In `OnLoadingContent()`, we can now load an instance of our explosion sprite. We'll also create a couple of other classes to help us render the sprite a bit later.

```csharp
protected override void OnLoadingContent()
{
    // ...

    this.sprite = this.content.Load<Sprite>(GlobalSpriteID.Explosion);
    this.spriteBatch = SpriteBatch.Create();

    this.controller1 = new SpriteAnimationController();
    this.controller2 = new SpriteAnimationController();
    this.controller3 = new SpriteAnimationController();
    this.controller4 = new SpriteAnimationController();

    // ...
}

// ...
private Sprite sprite;
private SpriteBatch spriteBatch;
private SpriteAnimationController controller1;
private SpriteAnimationController controller2;
private SpriteAnimationController controller3;
private SpriteAnimationController controller4;
```

The `SpriteAnimationController` class is responsible for managing the playback state of a particular instance of an animation. The same animation can be played by multiple controllers, and each controller can be at a different point in the animation. 

In addition to the controllers we create in `OnLoadingContent()`, every instance of `SpriteAnimation` also has a _default_ or _global_ controller available through its `Controller` property. You can use this controller to render the animation if you don't need to maintain multiple copies of its state. 

Because the state of an animation controller changes with time, we need to call its `Update()` method every frame. We'll do this by modifying `OnUpdating()` in our `Game` class.

```csharp
protected override void OnUpdating(UltravioletTime time)
{
    this.sprite.Update(time);

    if (time.TotalTime.TotalMilliseconds > 250 && !controller1.IsPlaying)
    {
        controller1.PlayAnimation(sprite["Explosion"]);
    }
    if (time.TotalTime.TotalMilliseconds > 500 && !controller2.IsPlaying)
    {
        controller2.PlayAnimation(sprite["Explosion"]);
    }
    if (time.TotalTime.TotalMilliseconds > 750 && !controller3.IsPlaying)
    {
        controller3.PlayAnimation(sprite["Explosion"]);
    }
    if (time.TotalTime.TotalMilliseconds > 1000 && !controller4.IsPlaying)
    {
        controller4.PlayAnimation(sprite["Explosion"]);
    }

    controller1.Update(time);
    controller2.Update(time);
    controller3.Update(time);
    controller4.Update(time);

    // ...
}
```

There are several things going on in this code:

1. We call `Update()` on our `Sprite` object. This updates the global animation controller for all of the sprite's animations.
2. We call `PlayAnimation()` on each of our four animation controllers, at 250, 500, 750, and 1000 milliseconds of total elapsed time, respectively. We indicate that we want to play the animation called `"Explosion"`, which corresponds to the value of the `Name` attribute on the `<Animation>` element of our sprite definition. 
3. We call `Update()` on our `SpriteAnimationController` objects. This moves the currently-playing animation forward.

## Rendering the Sprite

The final step is to update `OnDrawing()` to render our sprites to the screen. This is done using the `SpriteBatch` class that we instantiated earlier. `SpriteBatch` is responsible for aggregating many sprites into a single geometry buffer, allowing large numbers of sprites to be uploaded to the graphics device quickly and efficiently. 

```csharp
protected override void OnDrawing(UltravioletTime time)
{
    spriteBatch.Begin(SpriteSortMode.Deferred, BlendState.AlphaBlend);

    spriteBatch.DrawSprite(this.sprite["Explosion"].Controller, new Vector2(32, 32));            
    spriteBatch.DrawSprite(controller1, new Vector2(132, 32));
    spriteBatch.DrawSprite(controller2, new Vector2(232, 32));
    spriteBatch.DrawSprite(controller3, new Vector2(332, 32));
    spriteBatch.DrawSprite(controller4, new Vector2(432, 32));
            
    spriteBatch.End();
}
```

We start by beginning a new sprite batch. The `SpriteSortMode.Deferred` flag indicates that nothing should be sent to the graphics device until `SpriteBatch.End()` is called, and that sprites should be uploaded to the device in the same order that we draw them in our code. The second parameter, `BlendState.AlphaBlend`, indicates that we should use basic alpha blending when the batch is drawn.

Subsequently we call `DrawSprite()` five times, once for each of our animation controllers, including the sprite's global controller. Each call adds a new sprite to the batch using the current state of the specified controller.

Finally, we finish the batch by calling `SpriteBatch.End()`. This uploads the batch to the graphics device and renders it to the screen.

## Result

Running this sample application will render five instances of our explosion animation to the screen: the one governed by the sprite's global controller, and the four governed by the controllers we created manually. Each animation will be offset from the previous animation by 250 milliseconds of playback time.

![Figure 1](http://wiki.ultraviolet.tl/images/Sample5_Figure1.jpg)