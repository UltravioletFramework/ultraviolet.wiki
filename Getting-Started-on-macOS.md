This guide assumes that you will be writing code using Visual Studio for Mac. You can acquire Visual Studio for Mac for free from Microsoft at https://www.visualstudio.com/vs/visual-studio-mac.

## Creating a New Project
First, let's create a new project. From the __File__ menu, select __New Solution...__ to open the New Project dialog. Select the __Mac > App__ category from the list on the left side of the dialog box, then select __Cocoa App__ and click __Next__.

You will then be prompted to configure your application. Enter your app's name, then change the other settings to whatever values you consider appropriate and click __Next__ to continue.

On the final pane, enter a name for your project and solution, then click __Create__ to create the project.

![New Project dialog](https://ultraviolet.tl/s/gettingStartedMac1_2.png)

## Configuring the Project
The first thing you'll want to do after creating your project is make sure that it's using the Xamarin.Mac Full Framework. You can do this by right clicking on your project in Visual Studio and selecting __Options__ from the context menu, then selecting __Build > General__ from the list on the left side of the Project Options dialog. Select the Xamarin.Mac Full target framework and click __OK__ to confirm the change.

![New Project dialog](https://ultraviolet.tl/s/gettingStartedMac3.png)

Since Ultraviolet is based on .NET Framework 4.7, you'll need to manually edit your new `*.csproj` file before your Mac application will be able to reference it. Open the project in a text editor and find the first `<PropertyGroup>` element. You'll need to add a new child to this element which specifies the target framework version, as below:

```xml
<PropertyGroup>
    <!-- other stuff... -->
    <TargetFrameworkVersion>v4.7</TargetFrameworkVersion>
</PropertyGroup>
```

Save the project file, then re-open it in Visual Studio for Mac.

## Setting up Ultraviolet
With your project configured, the next thing you'll need to do is retrieve the Ultraviolet Framework assemblies and add them as references. The easiest way to do this is through NuGet.

From Visual Studio for Mac's __Project__ menu, select __Add NuGet Packages...__ to bring up the Add Packages dialog. There's one for every Ultraviolet assembly, and in some cases it may be useful to pick and choose just the ones you want. For the purposes of this guide, though, we're going to go with the simplest solution.

![Add Packages dialog](https://ultraviolet.tl/s/gettingStartedMac2_4.png)

Use the search box at the top right of the dialog to search for the `Ultraviolet.Game.macOS` package. This package contains a complete skeleton of a working Ultraviolet Framework project. Adding it to your project will automatically pull in all of the required libraries, and it will also inject two code files into your project: a new Main.cs file (which will replace the one which already exists), and a file called Game.cs.

The Game.cs file contains an example implementation of the UltravioletApplication class; this is the starting point for all of your application's code. For example, the OnUpdating() method should contain your application's update logic, and the OnDrawing() method should be where you place your application's rendering logic.

At this point your project should run without any further modification. Press the F5 key to execute the program and you will be presented with an empty, cornflower blue window.

You now have a complete Ultraviolet Framework application. Enjoy!