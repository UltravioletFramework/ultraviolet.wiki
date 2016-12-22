## Overview

In this sample, we'll take a look at the **Ultraviolet Presentation Foundation**. This new library, added in Ultraviolet 1.2, provides support for building complex user interfaces on top of the Ultraviolet Framework, using similar abstractions to those found in Microsoft's Windows Presentation Foundation (WPF).

## Getting Started

Our project in this sample is constructed similarly to the ones we've done previously: see in particular [[Sample 9 - Managing State with UI Screens|Managing State with UI Screens]]. UPF builds on top of Ultraviolet's built-in UI system; each `UIScreen` object now has an associated _view_ which is automatically rendered atop that screen. When UPF is registered as part of your game, these views will be instances of the `PresentationFoundationView` class.

To tell Ultraviolet to use UPF, you need to start by adding a reference to the `TwistedLogik.Ultraviolet.UI.Presentation.dll` library, which is now included in the same directory as the rest of Ultraviolet's core assemblies. Then, you need to add a line to your `OnCreatingUltravioletContext()` method:

_Game.cs_

```csharp
using TwistedLogik.Ultraviolet.UI.Presentation;

// ...

protected override UltravioletContext OnCreatingUltravioletContext()
{
    var configuration = new OpenGLUltravioletConfiguration();
    PresentationFoundation.Configure(configuration); // register UPF

    return new OpenGLUltravioletContext(this, configuration);
}
```

Calling `PresentationFoundation.Configure()` will cause UPF's factory methods to be injected into the Ultraviolet context, allowing screens to create their views.

## Content

The Presentation Foundation requires several assets in order to function correctly, which are provided as part of the sample project. The following files make up Ultraviolet's default style sheet:

* `Content` 
  * `UI`
    * `DefaultUI.png`
    * `DefaultUIBackground.png`
    * `DefaultUIFont.xml`
    * `DefaultUIStyles.uvss`

_Ultraviolet Style Sheets (UVSS)_ is a [[CSS-like language|Ultraviolet Style Sheets]] used to set the styles of your user interface's controls. The `DefaultUIStyles.uvss` file provides default styles for all of UPF's built-in controls based on the design of [Moonify UI](http://ui-cloud.com/moonify-ui/). 

Each screen can specify a set of _local style sheets_ which only apply to that screen, and the game as a whole can specify a _global style sheet_ which applies to all screens. These style sheets are ultimately combined into a single document prior to being applied to a screen, with the global style sheet coming before the local style sheets in the resulting text, and therefore having lower precedence.

To specify our global style sheet, this sample has added a new method to the `Game` class called `LoadPresentation()`, which is called as part of `OnLoadingContent()`.

```csharp
private void LoadPresentation()
{
    var globalStyleSheet = content.Load<UvssDocument>("UI/DefaultUIStyles");
    Ultraviolet.GetUI().GetPresentationFoundation().SetGlobalStyleSheet(globalStyleSheet);
}
```

We load an instance of the `UvssDocument` class through our `ContentManager` in the normal fashion, then call the `SetGlobalStylesheet()` method of the `PresentationFoundation` class in order to set that document as our global style sheet.  Take note that the `GetPresentationFoundation()` method is an extension method that will only be available if you've included a `using` statement for the `TwistedLogik.Ultraviolet.UI.Presentation` namespace.

## Building Views

This sample has an `ExampleScreen` class which works similarly to the screens we created in [[Sample 9 - Managing State with UI Screens|Managing State with UI Screens]] and [[Sample 10 - Asynchronous Content Loading|Asynchronous Content Loading]]. Here, however, the XML file which contains the screen's panel definition is also used to build the screen's Presentation Foundation view using the [[Ultraviolet Markup Language]].

Inside of the `UIPanelDefinition` XML element, we add a new element, called `View`. This element has a single attribute, `ViewModel`, which contains the assembly-qualified type name of the view's _view model_.  You can also add your screen's local style sheets at this point by adding `<StyleSheet>` elements beneath the `<UIPanelDefinition>` element.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<UIPanelDefinition>
  <Stylesheet>MyStyles</StyleSheet> <!-- optional -->
  <View ViewModelType="UltravioletSample.UI.Screens.ExampleViewModel, UltravioletSample12">
  </View>
</UIPanelDefinition>
```

The view model is an arbitrary object which is associated the view. View elements can bind directly to the view model's properties and methods. We'll look at that in a minute.

Within the `View` element, you can specify the layout of your view by adding elements representing various panels and controls. Similarly to the Windows Presentation Foundation, UPF works by providing a set of _[[layout containers|UPF Layout Containers]]_ which are responsible for the layout of their children. In the current version of UPF, these are: `Grid`, `Canvas`, `StackPanel`, `WrapPanel`, and `DockPanel`. For the most part, they work equivalently to the ones you'll find in WPF; see the Ultraviolet reference documentation for more details.

In this sample, we create a `Grid` which fills the screen and which contains a number of buttons within its cells.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<UIPanelDefinition>
  <View ViewModelType="UltravioletSample.UI.Screens.ExampleViewModel, UltravioletSample12">

    <Image Source="#Global:Textures:DefaultUIBackground 0 0 1161 685" VerticalAlignment="Stretch" HorizontalAlignment="Stretch"/>

    <Grid VerticalAlignment="Stretch" HorizontalAlignment="Stretch">
      <Grid.ColumnDefinitions>
        <ColumnDefinition Width="128"/>
        <ColumnDefinition Width="*"/>
        <ColumnDefinition Width="128"/>
      </Grid.ColumnDefinitions>
      <Grid.RowDefinitions>
        <RowDefinition Height="128"/>
        <RowDefinition Height="*"/>
        <RowDefinition Height="128"/>
      </Grid.RowDefinitions>

      <Button Grid.Column="0" Grid.Row="0" VerticalAlignment="Stretch" HorizontalAlignment="Stretch" Click="ButtonClick">A</Button>
      <Button Grid.Column="2" Grid.Row="0" VerticalAlignment="Stretch" HorizontalAlignment="Stretch" Click="ButtonClick">B</Button>
      <Button Grid.Column="0" Grid.Row="2" VerticalAlignment="Stretch" HorizontalAlignment="Stretch" Click="ButtonClick">C</Button>
      <Button Grid.Column="2" Grid.Row="2" VerticalAlignment="Stretch" HorizontalAlignment="Stretch" Click="ButtonClick">D</Button>

      <StackPanel Grid.Column="1" Grid.Row="1" VerticalAlignment="Center" HorizontalAlignment="Center">
        <TextBlock HorizontalAlignment="Center" HorizontalContentAlignment="Center">{{Message}}</TextBlock>
        <Button HorizontalAlignment="Center" Click="Reset">Reset Message</Button>
        <Button HorizontalAlignment="Center" Click="Exit">Exit Sample</Button>
      </StackPanel>

    </Grid>
    
  </View>
</UIPanelDefinition>
```

## View Model Bindings

Our view model is a class called `ExampleViewModel`. We specify its type in our `View` definition, above; when the screen is created, we need to hand an actual instance of this type to the screen's view. We can do this by overriding the new `OnViewLoaded()` method of `Screen`.

```csharp
protected override void OnViewLoaded()
{
    View.SetViewModel(new ExampleViewModel(Ultraviolet));

    base.OnViewLoaded();
}
``` 

Having done this, our view's elements can _bind_ themselves to its properties and methods using _binding expressions_. These are (usually) distinguished by the fact that they're enclosed within double curly braces, `{{like so}}`. You can see examples of this in the above view, such as in the `TextBlock` in the middle of the screen:

```xml
<TextBlock HorizontalAlignment="Center" HorizontalContentAlignment="Center">{{Message}}</TextBlock>
```

This means that this text block will always display the value of the `Message` property on the screen's view model:

```csharp
public String Message
{
    get { return message; }
    set { message = value; }
}
```

Wherever applicable, bindings are two-way. If you have, for example, a `Boolean` property `DoTheThing` bound to an instance of the `CheckBox` element, then setting the property value will change the element's state, and changing the element's state will update the property value.

```xml
<CheckBox>{{DoTheThing}}</CheckBox>
```

Note that the above is strictly equivalent to the following, because `IsChecked` is the _default property_ of the `CheckBox` element.

```xml
<CheckBox IsChecked="{{DoTheThing}}"/>
```

You can also bind events to handlers on the view model. This is done for the buttons in the example screen:

```xml
<Button HorizontalAlignment="Center" Click="Reset">Reset Message</Button>
```

This binds the button's `Click` event to the `Reset()` method on the view model.

```csharp
public void Reset(DependencyObject element, ref RoutedEventData data)
{
    this.Message = "Hello, world!";
}
``` 

Note, first, that event bindings don't require curly braces. Also note that the method signature must match the handler required by the `Click` event.

## Result

The application displays a basic UPF view. The buttons are bound to various methods on the view model, and the message displayed in the center of the screen is bound to the view model's `Message` property.

![Figure 1](http://wiki.ultraviolet.tl/images/Sample12_Figure1.jpg)