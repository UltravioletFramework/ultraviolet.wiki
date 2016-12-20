== Downloads ==
{{Downloads}}

== Navigation ==

* [[Sample Projects]]
** Previous: [[Sample 9 - Managing State with UI Screens]]
** Next [[Sample 11 - Game Pads]]

== Overview ==

Games often have to load large numbers of complicated content assets. In such cases, steps must be taken to ensure that the loading process does not cause the application to become unresponsive. Ultraviolet provides an API for ''asynchronous content loading'' which allows content to be loaded on a background thread, allowing the application to continue rendering frames in the meantime. This sample demonstrates how this API can be used to create a simple loading screen that displays an animation while assets are being loaded.

This sample will build upon the [[Sample 9 - Managing State with UI Screens|previous sample]], replacing its generic screens with more specialized loading and gameplay screens.

== The Loading Screen ==

We will again place our screen definitions in subdirectories of {{Code|Content/UI/Screens}} and our screen implementations in {{Code|UI/Screens}}. The first screen we will create is {{Code|LoadingScreen}}, which will be responsible for initializing the asynchronous loading process and rendering an animation until it completes.

As in our previous sample, our screen definitions will be very simple, as we are continuing to render our layouts manually.

''LoadingScreen.xml''

<source lang="xml">
<?xml version="1.0" encoding="utf-8" ?>
<UIPanelDefinition
  DefaultOpenTransitionDuration="250.0"
  DefaultCloseTransitionDuration="250.0">
  <Layout />
</UIPanelDefinition>
</source>

The loading screen will also make use of a new sprite, {{Code|Spinner.sprite}}, and its associated texture, {{Code|SpinnerTexture.png}}. These files are only needed by the loading screen, so we include them in the screen's content directory.

In our screen implementation, we begin by writing the constructor, which needs to load all of the assets necessary to render the loading screen.

''LoadingScreen.cs''

<source lang="csharp">
public LoadingScreen(ContentManager globalContent, UIScreenService uiScreenService)
    : base("LoadingScreen", Path.Combine("Content", "UI", "Screens", "LoadingScreen"))
{
    Contract.Require(uiScreenService, "uiScreenService");

    this.uiScreenService = uiScreenService;
    this.textRenderer    = new TextRenderer();
    this.blankTexture    = globalContent.Load<Texture2D>(GlobalTextureID.Blank);
    this.font            = globalContent.Load<SpriteFont>(GlobalFontID.SegoeUI);
    this.spinnerSprite   = Content.Load<Sprite>("Spinner");
    this.loader          = new AsynchronousContentLoader();

    this.textRenderer.RegisterIcon("spinner", spinnerSprite[0]);
}
</source>

Note that we're registering our spinner sprite with our text renderer as an inline icon. This allows us to draw the spinner and a loading message as a single block which can be centered on the screen by the text layout engine. 

We're also creating an instance of the {{Code|AsynchronousContentLoader}} class. This class, found in the {{Code|TwistedLogik.Ultraviolet.Content}} namespace, allows us to register a sequence of steps which must be performed on a background thread. The asynchronous content loader does whatever work it can on a background thread, and ensures that any work which must be done on the main Ultraviolet thread&mdash;such as the creation of OpenGL resources&mdash;is handled correctly. Our loading screen will act primarily as a wrapper around this loader object.

To that end, we'll need to create some public helper methods on {{Code|LoadingScreen}} which expose the functionality of our content loader.

<source lang="csharp">
public void SetContentManager(ContentManager content)
{
    loaderContent = content;
}

public void AddLoadingStep(Action step)
{
    loader.AddStep(step);
}

public void AddLoadingStep(Action<ContentManager> step)
{
    loader.AddStep(step);
}

public void AddLoadingStep(ContentManifest manifest)
{
    loader.AddStep(manifest);
}

public void AddLoadingDelay(Int32 milliseconds)
{
    loader.AddDelay(milliseconds);
}

// ...

private ContentManager loaderContent;
</source>

Most of these methods simply call corresponding methods on the {{Code|AsynchronousContentLoader}} object. The {{Code|SetContentManager()}} method will be used later when we activate the loading sequence; it's responsible for telling the content loader which {{Code|ContentManager}} instance should be used to load assets.

We want to begin loading as soon as the screen has been opened, which we can do by overriding the virtual {{Code|OnOpened()}} method provided by {{Code|UIScreen}}. For good measure, we'll also be sure to clean up after ourselves by overriding {{Code|OnClosing()}}.

Take note that the {{Code|OnOpened()}} and {{Code|OnClosing()}} methods also have corresponding {{Code|OnOpening()}} and {{Code|OnClosed()}} methods. {{Code|OnOpening()}} and {{Code|OnClosing()}} are called at the beginning of their respective transitions, while {{Code|OnOpened()}} and{{Code|OnClosed()}} are called at the end of those transitions.

<source lang="csharp">
protected override void OnOpened()
{
    loader.AddGarbageCollection();
    loader.Load(loaderContent);
    base.OnOpened();
}

protected override void OnClosing()
{
    loader.Reset();
    base.OnClosing();
}
</source>

In {{Code|OnOpened()}}, we add a garbage collection step to the end of our loading sequence, then call {{Code|AsynchronousContentLoader.Load()}} to spawn the background task and begin loading content. In {{Code|OnClosing()}}, we call {{Code|AsynchronousContentLoader.Reset()}} to clear out any registered loading steps and return the loader to its default state.

We can check to see whether loading is complete by querying the {{Code|IsLoaded}} property on {{Code|AsynchronousContentLoader}}, which we'll do in our screen's {{Code|OnUpdating()}} method. When loading is complete, we'll open the gameplay screen and close the loading screen.

<source lang="csharp">
protected override void OnUpdating(UltravioletTime time)
{
    // ...

    if (loader.IsLoaded)
    {
        var screen = uiScreenService.Get<GameplayScreen>();
        Screens.OpenBelow(screen, this);
        Screens.Close(this);
    }

    // ...
}
</source>

We call {{Code|Screens.OpenBelow()}} rather than {{Code|Screens.Open()}} in order to indicate that we want to open the gameplay screen immediately ''below the loading screen'', rather than on top of the screen stack, so that it can gracefully transition out of the scene.

In addition to our spinner sprite, we want to display some kind of message to the user that indicates what is currently being loaded. To accomplish this, we'll create a new helper method.

<source lang="csharp">
private void UpdateMessage(String message)
{
    this.message = "|icon:spinner|\n" + message;
}

private String message;
</source>

This helper method prepends the specified message with the {{Code|&#124;icon:spinner&#124;}} text formatting command, which displays our spinner sprite as an inline icon within the loading message.

With this helper method, we can modify our constructor to set a default message, and provide a new overload of {{Code|AddLoadingStep()}} which changes the message as part of our loading sequence.

<source lang="csharp">
public LoadingScreen(ContentManager globalContent, UIScreenService uiScreenService)
    : base("LoadingScreen", Path.Combine("Content", "UI", "Screens", "LoadingScreen"))
{
    // ...

    UpdateMessage(String.Empty);
}

public void AddLoadingStep(String message)
{
    loader.AddStep(() => { UpdateMessage(message); });
}
</source>

Finally, we need to render our screen, which we'll do in {{Code|OnDrawingForeground()}}, as in the previous sample.

<source lang="csharp">
protected override void OnDrawingForeground(UltravioletTime time, SpriteBatch spriteBatch)
{
    spriteBatch.Draw(blankTexture, new RectangleF(0, 0, Width, Height), Color.Black * TransitionPosition);

    var settings = new TextLayoutSettings(font, Width, Height, TextFlags.AlignCenter | TextFlags.AlignMiddle);
    textRenderer.Draw(spriteBatch, message, Vector2.Zero, Color.White * TransitionPosition, settings);

    base.OnDrawingForeground(time, spriteBatch);
}
</source>

== The Gameplay Screen ==

In this sample, {{Code|GameplayScreen}} will serve as a stand-in for the screen that, in a real game, would be responsible for rendering the user's view into the game world. This screen will require a number of content assets, and we want to be sure that they're all fully-loaded before we try to render a scene, so this screen will be loaded while the loading screen is being displayed.

We'll load our assets in the class constructor, as before...

<source lang="csharp">
public GameplayScreen(ContentManager globalContent, UIScreenService uiScreenService)
    : base("GameplayScreen", Path.Combine("Content", "UI", "Screens", "GameplayScreen"))
{
    this.uiScreenService = uiScreenService;

    this.textRenderer    = new TextRenderer();
    this.blankTexture    = globalContent.Load<Texture2D>(GlobalTextureID.Blank);
    this.photograph      = globalContent.Load<Texture2D>(GlobalTextureID.Photograph);
    this.font            = globalContent.Load<SpriteFont>(GlobalFontID.SegoeUI);
}

// ...

private readonly UIScreenService uiScreenService;
private readonly TextRenderer textRenderer;
private readonly Texture2D blankTexture;
private readonly Texture2D photograph;
private readonly SpriteFont font;
</source>

...and implement {{Code|OnDrawingBackground()}} and {{Code|OnDrawingForeground()}} in order to render our scene.

<source lang="csharp">
protected override void OnDrawingBackground(UltravioletTime time, SpriteBatch spriteBatch)
{
    spriteBatch.Draw(photograph, new RectangleF(0, 0, Width, Height), Color.White * TransitionPosition);

    base.OnDrawingBackground(time, spriteBatch);
}

protected override void OnDrawingForeground(UltravioletTime time, SpriteBatch spriteBatch)
{
    spriteBatch.Draw(blankTexture, new RectangleF(64, 64, Width - 128, Height - 128), Color.Black * 0.75f * TransitionPosition);

    var settings = new TextLayoutSettings(font, Width, Height, TextFlags.AlignCenter | TextFlags.AlignMiddle);
    textRenderer.Draw(spriteBatch, "Welcome to the game!", Vector2.Zero, Color.White * TransitionPosition, settings);

    base.OnDrawingForeground(time, spriteBatch);
}
</source>

== Updating the Screen Service ==

The last step is to modify our {{Code|UIScreenService}} class. Previously, it loaded all of our application's screens in its constructor. Now, we want to split this up so that our screens are loaded in two steps.

We need to load the loading screen itself before we can load anything else, so we keep that in the class constructor.

<source lang="csharp">
public UIScreenService(ContentManager globalContent)
{
    this.globalContent = globalContent;

    Register(new LoadingScreen(globalContent, this));
}
</source>

Everything else&mdash;in this case, the {{Code|GameplayScreen}} class&mdash;needs to be loaded as a separate step which can be invoked by the loading screen.

<source lang="csharp">
public void Load()
{
    Register(new GameplayScreen(globalContent, this));
}
</source>

Now all that's left is to update the code where we create our screen service and open the game's first screen.

<source lang="csharp">
protected override void OnLoadingContent()
{
    // ...

    var screenService = new UIScreenService(content);
    var screen        = screenService.Get<LoadingScreen>();

    screen.SetContentManager(this.content);
    screen.AddLoadingStep("Loading, please wait...");
    screen.AddLoadingStep(Ultraviolet.GetContent().Manifests["Global"]);
    screen.AddLoadingDelay(2500);
    screen.AddLoadingStep("Loading interface...");
    screen.AddLoadingStep(screenService.Load);
    screen.AddLoadingDelay(2500);
    screen.AddLoadingStep("Reticulating splines...");
    screen.AddLoadingDelay(2500);

    // ...
}
</source>

We create our {{Code|UIScreenService}} instance, which immediately loads the {{Code|LoadingScreen}} class. We use the service to retrieve our {{Code|LoadingScreen}} instance, then set up a number of loading steps that will be executed once the screen is opened. The first loading step pre-loads and caches everything in the global content manifest. The second step, labeled {{Code|"Loading interface..."}}, invokes our new {{Code|Load()}} method on {{Code|UIScreenService}}. This sample also adds some long delays using the {{Code|AddLoadingDelay()}} method to ensure that the loading screen sticks around long enough to be seen.

== Result ==

The application will display a loading screen while it loads its content assets. Once loading is complete, the loading screen will close and the game will transition into a gameplay-ready state.

[[File:Sample10_Figure1.jpg|Figure 1]][[File:Sample10_Figure2.jpg|Figure 2]]
