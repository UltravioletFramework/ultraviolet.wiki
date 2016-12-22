## Overview

One of the most basic things that any application must do is handle user input. The Ultraviolet Framework supports a number of input devices and provides functionality for binding input states to specific actions through use of the `InputActionCollection` class. This sample demonstrates how to create a basic framework for input handling in an Ultraviolet application.

## Creating an Action Collection

To begin processing user input, the first thing we must do is create an action collection. This object contains all of the actions that our application can perform in response to user input, and also provides a means by which to bind those actions to particular states on an input device.

```csharp
public class GameInputActions : InputActionCollection
{
    public GameInputActions(UltravioletContext uv) : base(uv) { }
}
```

The `InputActionCollection` class derives from `UltravioletResource`, which means that it must receive an instance of `UltravioletContext` through its constructor. This is a pattern which is repeated throughout the Ultraviolet Framework.

## Defining Input Actions

An input action is any event which takes place in response to user input: move character forward, turn character, jump, and so forth. For this sample, we'll define a simple action which closes the application. We do so by adding a public property of type `InputAction` to our `GameInputActions` class&mdash;in this case, we'll call it `ExitApplication`.

```csharp
public InputAction ExitApplication
{
    get;
    private set;
}
```

We will need to register this new action with the collection. To do this, we override the `InputActionCollection` class' virtual `OnCreatingActions()` method and call the `CreateAction()` method.

```csharp
protected override void OnCreatingActions()
{
    ExitApplication = CreateAction("EXIT_APPLICATION");
 
    base.OnCreatingActions();
}
```

The string provided to `CreateAction()`&mdash;in this case, `EXIT_APPLICATION`&mdash;must uniquely identify the action. It is used when serializing input actions (as we will see later).

We must also tell the action collection what the action's default binding should be, in the event that it cannot read serialized bindings from disk (for example, when running a game for the first time). To do this, we override the `OnResetting()` method and use the `CreateKeyboardBinding()` method to set the action's primary binding.

```csharp
protected override void OnResetting()
{
    ExitApplication.Primary = CreateKeyboardBinding(Key.Escape);
 
    base.OnResetting();
}
```

This will cause the `ExitApplication` action to be invoked whenever the user presses the `Esc` key on the keyboard. 

In addition to the ''primary'' binding, each input action can also have a ''secondary'' binding. Both bindings will invoke the action when their corresponding input states are activated.

## Associating Actions with the Ultraviolet Context

We've created our input binding collection, but as of yet we have no way to access these bindings within our application code. 

We'll expose our bindings through an extension method on the `IUltravioletInput` interface:

```csharp
public static class IUltravioletInputExtensions
{
    public static GameInputActions GetActions(this IUltravioletInput @this)
    {
        return actions;
    }

    private static readonly UltravioletSingleton<GameInputActions> actions =
        InputActionCollection.CreateSingleton<GameInputActions>();
}
```

By wrapping our action collection in an instance of the `UltravioletSingleton` class, we ensure that the lifetime of our collection object corresponds to the lifetime of the Ultraviolet context. If the context is destroyed, so is our collection. If a new context is then created, a new instance of our collection will also be created.

## Responding to Actions

Now that we've provided a way to access our action collection, we can update our application logic to respond to our input actions.

In the source file that contains our `Game` class, we need to add a `using` statement which references our `Input` namespace. This will bring in the extension method we created previously.

```csharp
using UltravioletSample.Input;
```

Then we create an override of the `UltravioletApplication` class' virtual `OnUpdating()` method. Within this method, we can check to see whether our input action's corresponding input buttons have been pressed, and if so, we can respond appropriately.

```csharp
protected override void OnUpdating(UltravioletTime time)
{
    if (Ultraviolet.GetInput().GetActions().ExitApplication.IsPressed())
    {
        Exit();
    }
    base.OnUpdating(time);
}
```

Now when we run the application and press the `Esc` key on the keyboard, the application will exit.

## Serializing Actions

This sample uses our action's default input binding.  However, it is possible for an action's bindings to change during the execution of your application—for example, if you allow your users to rebind them to suit their own preferences. Because of this, we need to save our actions to disk before exiting the application, and load them again when the application starts.

We'll create two new methods in our `Game` class, `LoadInputBindings()` and `SaveInputBindings()`. These methods will employ the `GetRoamingApplicationSettingsDirectory()` method provided by `UltravioletApplication`, which provides the location of a directory where the application can save user-specific configuration data.

```csharp
protected void LoadInputBindings()
{
    var inputBindingsPath = Path.Combine(GetRoamingApplicationSettingsDirectory(), "InputBindings.xml");
    Ultraviolet.GetInput().GetActions().Load(inputBindingsPath, throwIfNotFound: false);
}
  
protected void SaveInputBindings()
{
    var inputBindingsPath = Path.Combine(GetRoamingApplicationSettingsDirectory(), "InputBindings.xml");
    Ultraviolet.GetInput().GetActions().Save(inputBindingsPath);
}
```

Note that `LoadInputBindings()` sets the `throwIfNotFound` parameter of `Load()` to `false`. This ensures that the application does not throw an exception if there is no saved input binding data.

Now that we have methods for loading and saving our input bindings, we need somewhere to call them. First, to load the bindings, we'll create an override of the `OnLoadingContent()` method.

```csharp
protected override void OnLoadingContent()
{
     LoadInputBindings();
 
     base.OnLoadingContent();
}
```

This method is where an Ultraviolet application loads its content assets, which we'll come to in a later sample. This also makes it a good place to load other files and perform any initialization steps which require the Ultraviolet context to be fully initialized.

To save the bindings, we'll override the `OnShutdown()` method. This method is called just before the Ultraviolet context is destroyed, which will happen just before the application closes.

```csharp
protected override void OnShutdown()
{
    SaveInputBindings();
  
    base.OnShutdown();
}
```

The input bindings associated with our game's input actions will now be loaded from `InputBindings.xml` whenever the application is opened, and saved to that file whenever the application is closed. You can examine the resulting file yourself after you've run the sample application at least once; on Windows, it will be saved to the path `%AppData%/TwistedLogik/Sample Application 2/InputBindings.xml`.

## Result

The resulting application will produce the same output as [[Sample 1|Creating an Ultraviolet Application]]. However, pressing the `Esc` key on the keyboard will now cause the application to exit.
