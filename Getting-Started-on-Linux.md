This guide assumes that you will be writing code using JetBrains Rider. You can download a free, 30-day trial of Rider from [JetBrains' website](https://www.jetbrains.com/rider).

## Installing Mono

The Mono project provides [instructions for installing Mono on Linux](https://github.com/tlgkccampbell/ultraviolet/wiki/Getting-Started-on-Linux). You will most likely want to install the __mono-complete__ package.

## Creating a New Project
Now, let's create a new project. On Rider's welcome screen, click __New Solution__ to open the New Solution dialog. Select the __.NET > Console Application__ project type and make sure that the target framework is set to __.NET Framework v4.7__. 

## Configuring the Project
Though we created our project as a __Console Application__, we probably don't actually want to display the console when we run our game—at least, not most of the time. You can prevent the console window from being displayed by changing your project's properties.

In the Solution Explorer window, right-click on your project and select __Properties__ from the context menu. Changing your project's __output type__ from __Console application__ to __Windows application__ will hide the console.

## Setting up Ultraviolet
With your project configured, the next thing you'll need to do is retrieve the Ultraviolet Framework assemblies and add them as references. The easiest way to do this is through NuGet.

In the Solution Explorer window, right-click on the __References__ node beneath your project and select __Manage NuGet Packages__. This will open the Packages tool window. Use this window's search box to search for __Ultraviolet__. This will return a list of all of the Ultraviolet Framework's official NuGet packages. There's one for every Ultraviolet assembly, and in some cases it may be useful to pick and choose just the ones you want. For the purposes of this guide, though, we're going to go with the simplest solution.

Look through the search results until you find a package called __Ultraviolet.Game.Desktop__. This package contains a complete skeleton of a working Ultraviolet Framework project. Click the green plus button next to your project to install it. Doing this will automatically pull in all of the required libraries, and it will also inject two code files into your project: a new __Program.cs__ file (which will replace the one which already exists), and a file called __Game.cs__.

The __Game.cs__ file contains an example implementation of the __UltravioletApplication__ class; this is the starting point for all of your application's code. For example, the `OnUpdating()` method should contain your application's update logic, and the `OnDrawing()` method should be where you place your application's rendering logic.

At this point your project should run without any further modification. Press the __F5__ key to execute the program and you will be presented with an empty, cornflower blue window. 

You now have a complete Ultraviolet Framework application. Enjoy!