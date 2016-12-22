## Overview

A game is essentially a complex state machine consisting of multiple menus and game modes. Ultraviolet represents these states as _screens_ which live on a _screen stack_. This sample demonstrates how to define, load, and use these screens in an Ultraviolet application.

## UI Screens and the Screen Stack

All game screens in Ultraviolet are represented by the `UIScreen` class found in `TwistedLogik.Ultraviolet.UI`. The `UIScreen` class is declared as `abstract`; we must create derived classes in order to define game screens which provide the custom behavior that a given application requires. A screen can represent any self-contained bundle of game state&mdash;an options menu, a character sheet, the primary game view, etc.

Every window in an Ultraviolet application&mdash;that is, every instance of `IUltravioletWindow`&mdash;has an associated _screen stack_, represented by an instance of the `UIScreenStack` class. The screen stack is home to the window's currently "active" screens, i.e. those which are being rendered and updated. Screens that are higher in the stack are drawn above screens which are lower in the stack.  

Note that Ultraviolet's screen stacks are not stacks in the strictest sense of the word; screens can be removed and inserted out of order. However, because the screens are layered on top of one another when rendered, it is useful to consider them as a stack conceptually.

You can access Ultraviolet's screen stacks by calling the `GetScreens()` method provided by `IUltravioletUI`. Specifying an instance of `IUltravioletWindow` will return the screen stack for that window; calling it without any arguments will return the screen stack for the application's primary window, if there is one.

Screens are added to a stack by calling the stack's `Open()` method, and can be removed from the stack by calling its `Close()` method. When a screen is first opened, it is placed into a "closed" state and transitioned into an "open" state over a period of time which is specified by the screen definition. Likewise, when a screen is closed, it is transitioned from its "open" state back into a "closed" state before being removed from the stack. This allows screens to perform visual transitions as the application moves from one screen to the next. A screen's current state can be queried via its `State` property. The `IsTransitioning` property returns `true` if the screen is transitioning in either direction, and the `TransitionPosition` property returns a value from `0.0` to `1.0` indicating how close the screen is to being "open" (`1.0`) or "closed" (`0.0`).

## Screen Definitions and Content

Screen definitions are XML files specifying a screen's properties and layout (_Note: layouts are coming in a future release of Ultraviolet_). In this sample, we will be creating two different screens. Each one will get its own directory under `Content`: `UI/Screens/SampleScreen1` and `UI/Screens/SampleScreen2`. These directories will contain the screen definitions for each of our screens. Because this sample is not using Ultraviolet's UI layout engine, our screen definitions are very simple.

_SampleScreen1.xml_

```xml
<?xml version="1.0" encoding="utf-8" ?>
<UIPanelDefinition>
  <Layout />
</UIPanelDefinition>
```

_SampleScreen2.xml_

```xml
<?xml version="1.0" encoding="utf-8" ?>
<UIPanelDefinition
  DefaultOpenTransitionDuration="1000.0"
  DefaultCloseTransitionDuration="1000.0">
  <Layout />
</UIPanelDefinition>
```

The `DefaultOpenTransitionDuration` and `DefaultCloseTransitionDuration` attributes in `SampleScreen2.xml` specify the amount of time, in milliseconds, that the screen requires to transition from "closed" to "open", and from "open" to "closed", respectively. This default value can be overridden by specifying a non-null `duration` argument to `UIScreenStack.Open()` or `UIScreenStack.Close()`.

Every instance of `UIScreen` has its own `ContentManager` which can be used to load any content which is only used on that screen. In our sample, each screen uses its own font to render its text, so we'll place the relevant font files in the same directory as their respective screen definitions: `SegoeUI.xml` and `SegoeUITexture.png` in `SampleScreen1`, and `Garamond.xml` and `GaramondTexture.png` in `SampleScreen2`.

## Basic Screen Implementations

As mentioned previously, we'll need to derive from `UIScreen` to create actual instances of our screens. In order to keep things organized, we'll add a new directory to our project to hold these screen classes, `UI/Screens`.

_SampleScreen1.cs_

```csharp
public class SampleScreen1 : UIScreen
{
    public SampleScreen1()
        : base("SampleScreen1", Path.Combine("Content", "UI", "Screens", "SampleScreen1"))
    {
        IsOpaque = true;
    }
}
```

_SampleScreen2.cs_

```csharp
public class SampleScreen2 : UIScreen
{
    public SampleScreen2()
        : base("SampleScreen2", Path.Combine("Content", "UI", "Screens", "SampleScreen2"))
    {
        IsOpaque = true;
    }
}
```

The constructor for `UIScreen` has two parameters. The first is the asset path of the screen's definition file. The second is the root directory of the screen's `ContentManager`, in this case `Content/UI/Screens/SampleScreen1` and `Content/UI/Screens/SampleScreen2`. Note that the first parameter is relative to the root directory specified by the second parameter.

We also set the `IsOpaque` property of both screens to `true`. This is a performance optimization which suppresses the rendering of any screens that are below these screens on the screen stack. Since our screens are completely opaque, there's no point in wasting cycles drawing anything beneath them. Keep in mind that this optimization only kicks in for screens which have fully transitioned into their "open" state, so we can still do interesting transitions with opaque screens, as we'll see later.

## The Screen Service

For the purposes of this sample, we're going to want the user to be able to press a key in order to open the next screen. This means that the currently-open screen needs to be able to _find_ the next screen in order to open it. We could simply create an entirely new instance of whatever screen we wanted to display, but that seems needlessly inefficient. Instead, we're going to create another class in the `UI/Screens` project directory called `UIScreenService`. This service will be responsible for creating our screen instances and exposing them to any code which needs to find them.

_UIScreenService.cs_

```csharp
public sealed class UIScreenService
{
    public UIScreenService()
    {
        Register(new SampleScreen1());
        Register(new SampleScreen2());
    }

    public T Get<T>() where T : UIScreen
    {
        UIScreen screen;
        screens.TryGetValue(typeof(T), out screen);
        return (T)screen;
    }

    private void Register<T>(T instance) where T : UIScreen
    {
        screens[typeof(T)] = instance;
    }

    private readonly Dictionary<Type, UIScreen> screens = 
        new Dictionary<Type, UIScreen>();
}
```

So long as we have access to an instance of `UIScreenService`, we can simply call `Get<T>()` to retrieve the specified screen.

## Loading Screen Content

Now that we have our screen service, let's revisit our screen implementations and start loading their content files, which we'll do straight away in the screen constructors. The `Content` property exposes the screen's internal `ContentManager` instance, through which we can load screen-specific assets. If we need access to the global content manager, however, we'll have to pass it in ourselves.

To that end, let's modify our screen constructors to take two new arguments: the global content manager and the screen service. We'll also load the content assets that each screen will require.

_SampleScreen1.cs_

```csharp
public SampleScreen1(ContentManager globalContent, UIScreenService uiScreenService)
    : base("SampleScreen1", Path.Combine("Content", "UI", "Screens", "SampleScreen1"))
{
    IsOpaque = true;

    this.uiScreenService = uiScreenService;

    this.font         = Content.Load<SpriteFont>("SegoeUI");
    this.blankTexture = globalContent.Load<Texture2D>(GlobalTextureID.Blank);
    this.textRenderer = new TextRenderer();
}

private readonly UIScreenService uiScreenService;
private readonly SpriteFont font;
private readonly Texture2D blankTexture;
private readonly TextRenderer textRenderer;
```

_SampleScreen2.cs_

```csharp
public SampleScreen2(ContentManager globalContent, UIScreenService uiScreenService)
    : base("SampleScreen2", Path.Combine("Content", "UI", "Screens", "SampleScreen2"))
{
    IsOpaque = true;

    this.uiScreenService = uiScreenService;

    this.font         = Content.Load<SpriteFont>("Garamond");
    this.blankTexture = globalContent.Load<Texture2D>(GlobalTextureID.Blank);
    this.textRenderer = new TextRenderer();
}

private readonly UIScreenService uiScreenService;
private readonly SpriteFont font;
private readonly Texture2D blankTexture;
private readonly TextRenderer textRenderer;
```

`GlobalTextureID.Blank` is a 1x1 white texture used for rendering the screen backgrounds. Because it is the same across all screens, we load it from the global content manager.

Note that we're loading our screen-specific assets by path, rather than using a content manifest and an asset library. This is done to keep the sample application reasonably simple; it is entirely possible to define separate content manifests and separate asset libraries for our screens if we so wished, in exactly the same way that we do for the global content manager. 

Since we've changed our constructor signatures, we'll need to go back and change our screen service to accommodate them:

_UIScreenService.cs_

```csharp
public UIScreenService(ContentManager globalContent)
{
    Register(new SampleScreen1(globalContent, this));
    Register(new SampleScreen2(globalContent, this));
}
```

## Screen Implementations - SampleScreen1

Now that we've got our basic infrastructure in place, let's work on actually implementing our screens. For the purposes of this sample, we'll keep things simple: each screen will display a solid-color background and a single string of text. `SampleScreen1` will have a red background with text rendered in Segoe UI, and `SampleScreen2` will have a blue background with text rendered in Garamond.

We'll begin with the background. Every `UIScreen` exposes two virtual methods for custom rendering: `OnDrawingBackground()` and `OnDrawingForeground()`. To keep things simple for the purposes of this demo, we'll just draw everything in `OnDrawingForeground()`. Normally, however, you would use `OnDrawingBackground()` for things like gameplay elements and `OnDrawingForeground()` for the user interface and other overlays.

```csharp
protected override void OnDrawingForeground(UltravioletTime time, SpriteBatch spriteBatch)
{
    spriteBatch.Draw(blankTexture, new RectangleF(0, 0, Width, Height), new Color(180, 0, 0));

    var settings = new TextLayoutSettings(font, Width, Height, TextFlags.AlignCenter | TextFlags.AlignMiddle);
    textRenderer.Draw(spriteBatch, "This is SampleScreen1\nPress right arrow key to open SampleScreen2", 
        Vector2.Zero, Color.White * TransitionPosition, settings);

    base.OnDrawingForeground(time, spriteBatch);
}
```

Note that we make use of `TransitionPosition` when rendering our text. This will cause our text to fade in and out as the screen opens and closes.

As the text indicates, we want the right arrow key to open `SampleScreen2`. To do this, we'll override the screen's `OnUpdating()` method.

```csharp
protected override void OnUpdating(UltravioletTime time)
{
    if (IsReadyForInput && Ultraviolet.GetInput().GetKeyboard().IsKeyPressed(Key.Right))
    {
        var screen = uiScreenService.Get<SampleScreen2>();
        Screens.Open(screen);
    }
    base.OnUpdating(time);
}
```

The `IsReadyForInput` property is `true` only when the screen is open, not transitioning, and at the top of the screen stack. We check this property to ensure that the screen doesn't try to respond to user input when it's behind another screen. If you _do_ want a screen to respond to input while it's in the background, use the `IsReadyForBackgroundInput` property instead.

Here we check to see if `Key.Right` was pressed in the previous frame, and if so, we use our screen service to retrieve `SampleScreen2` and open it. The `Screens` property on `UIScreen` returns the screen stack that currently contains the screen, so this code will always open `SampleScreen2` on the same stack that contains `SampleScreen1`.

Opening `ScreenStack2` does not close `ScreenStack1`. It will remain open in the background until it is specifically closed via `UIScreenStack.Close()`.

## Screen Implementations - SampleScreen2

The implementation of `SampleScreen2` will be very similar to that of `SampleScreen1`. Unlike `SampleScreen1`, however, which remains open for the entire lifetime of the application, `SampleScreen2` must transition between closed and open states. We'll add some logic to make this process more visually interesting.

`OnDrawingForeground()` is nearly the same as before, with one important difference:

```csharp
protected override void OnDrawingForeground(UltravioletTime time, SpriteBatch spriteBatch)
{
    var offset = GetScreenOffset();
    spriteBatch.Draw(blankTexture, new RectangleF(offset, 0, Width, Height), new Color(0, 0, 180));

    var settings = new TextLayoutSettings(font, Width, Height, TextFlags.AlignCenter | TextFlags.AlignMiddle);
    textRenderer.Draw(spriteBatch, "This is SampleScreen2\nPress left arrow key to open SampleScreen1", 
        new Vector2(offset, 0), Color.White, settings);

    base.OnDrawingForeground(time, spriteBatch);
}
```

Note the call to `GetScreenOffset()`. The return value of this method is being used to offset the position of everything on the screen along the x-axis.

```csharp
private Int32 GetScreenOffset()
{
    if (State == UIPanelState.Opening)
    {
        return Width - (Int32)(Width * Easings.EaseOutBounce(TransitionPosition));
    }
    if (State == UIPanelState.Closing)
    {
        return (Int32)(Width * Easings.EaseInSin(1.0f - TransitionPosition));
    }
    return 0;
}
```

In this method, we make use of Ultraviolet's standard easing functions to move the screen along a curve while it transitions from one state to the next. This causes the screen to "bounce" into place when it opens, and to slide out along a sine curve when it closes.

Our implementation of `OnUpdating()` is also similar to before, except that we're closing the current screen in response to a key press instead of opening a new one:

```csharp
protected override void OnUpdating(UltravioletTime time)
{
    if (IsReadyForInput && Ultraviolet.GetInput().GetKeyboard().IsKeyPressed(Key.Left))
    {
        Screens.Close(this);
    }
    base.OnUpdating(time);
}
```

## Putting it Together

With our screen implementations in place, all we have to do is load the screens and open `SampleScreen1` when the application first opens. We'll do this by modifying the `OnLoadingContent()` method in our `Game` class.

```csharp
protected override void OnLoadingContent()
{
    // ...

    var screenService = new UIScreenService(content);
    var screen        = screenService.Get<SampleScreen1>();
    Ultraviolet.GetUI().GetScreens().Open(screen, TimeSpan.Zero);

    // ...
}
```

We create an instance of `UIScreenService`, then use it to retrieve an instance of `SampleScreen1`, which we place on top of the primary window's screen stack. We specify `TimeSpan.Zero` as the transition duration because we want the screen to open immediately, regardless of what it defines as its default transition duration.

## Result

The resulting application consists of two screens. The user can transition between these screens using the left and right arrow keys on the keyboard.

![Figure 1](http://wiki.ultraviolet.tl/images/Sample9_Figure1.jpg)
![Figure 2](http://wiki.ultraviolet.tl/images/Sample9_Figure2.jpg)
