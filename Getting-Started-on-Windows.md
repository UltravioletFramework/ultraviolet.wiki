# Getting Started with Ultraviolet (Windows)
This guide assumes that you will be writing code using Visual Studio 2017. You can acquire Visual Studio 2017 Community Edition for free from Microsoft at [https://www.visualstudio.com](https://www.visualstudio.com).

## Creating a New Project
First, let's create a new project. From the __FILE__ menu, select __New__ and then __Project...__ to open the New Project dialog. Choose __Console App (.NET Framework)__ from the list of project types, and make sure that you're targeting __.NET Framework 4.7__ or later using the dropdown list at the top of the window.

Once you've selected the appropriate project type and target framework, give your project a suitable name, then click __OK__ to create it.

![New Project dialog](https://ultraviolet.tl/s/gettingStartedWin1.png)

_NOTE: In a default installation of Visual Studio 2017, .NET Framework 4.7 may not be available as a target. If you find this to be the case, you can install the .NET Framework 4.7 Targeting Pack using the Visual Studio Installer application which comes with Visual Studio 2017._

## Configuring the Project
Though we created our project as a __Console App__, we probably don't actually want to display the console when we run our game—at least, not most of the time. You can prevent the console window from being displayed by changing your project's properties.

In the Solution Explorer window, right-click on your project and select __Properties__ from the context menu. Changing your project's __output type__ from __Console Application__ to __Windows Application__ will hide the console.

![Project Properties dialog](https://ultraviolet.tl/s/gettingStartedWin2.png)

## Setting up Ultraviolet
With your project configured, the next thing you'll need to do is retrieve the Ultraviolet Framework assemblies and add them as references. The easiest way to do this is through NuGet.

In the Solution Explorer window, right-click on the __References__ node beneath your project and select __Manage NuGet Packages__. This will open the NuGet Package Manager window. Click the __Browse__ tab and search for __Ultraviolet__. This will return a list of all of the Ultraviolet Framework's official NuGet packages. There's one for every Ultraviolet assembly, and in some cases it may be useful to pick and choose just the ones you want. For the purposes of this guide, though, we're going to go with the simplest solution.

![Manage NuGet Packages dialog](https://ultraviolet.tl/s/gettingStartedWin4.png)

Look through the search results until you find a package called __Ultraviolet.Game.Desktop__. This package contains a complete skeleton of a working Ultraviolet Framework project. Adding it to your project will automatically pull in all of the required libraries, and it will also inject two code files into your project: a new __Program.cs__ file (which will replace the one which already exists), and a file called __Game.cs__.

The __Game.cs__ file contains an example implementation of the __UltravioletApplication__ class; this is the starting point for all of your application's code. For example, the `OnUpdating()` method should contain your application's update logic, and the `OnDrawing()` method should be where you place your application's rendering logic.

At this point your project should run without any further modification. Press the __F5__ key to execute the program and you will be presented with an empty, cornflower blue window. 

You now have a complete Ultraviolet Framework application. Enjoy!