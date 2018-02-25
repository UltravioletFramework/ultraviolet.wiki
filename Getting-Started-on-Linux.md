This guide assumes that you will be writing code using MonoDevelop.

## Installing Mono

The Mono project provides [instructions for installing Mono on Linux](https://github.com/tlgkccampbell/ultraviolet/wiki/Getting-Started-on-Linux). You will most likely want to install the __mono-complete__ package.

Once Mono is installed, use your system's package manager to install the __monodevelop__ package. MonoDevelop is a free IDE for developing .NET applications on Linux.

## Creating a New Project
Now, let's create a new project. From the __File__ menu, select __New__ and then __Solution...__ to open the New Project dialog. Select __Other > .NET__ from the list on the left side of the window, then choose __Console Project__ from the list of project types and click __Next__ to advance.

On the second panel, enter a name for your project and solution, and then click __Create__ to create the project.

## Configuring the Project
Right click on your project and select __Options__ from the context menu. First, navigate to __Build > General__ using the list on the left side of the dialog. Then change the target framework to __.NET Framework 4.7__.

## Setting up Ultraviolet
With your project configured, the next thing you'll need to do is retrieve the Ultraviolet Framework assemblies and add them as references. The easiest way to do this is through NuGet.

From MonoDevelop's __Project__ menu, select __Add NuGet Packages...__ to bring up the Add Packages dialog. There's one for every Ultraviolet assembly, and in some cases it may be useful to pick and choose just the ones you want. For the purposes of this guide, though, we're going to go with the simplest solution.

Use the search box at the top right of the dialog to search for the `Ultraviolet.Game.Desktop` package. This package contains a complete skeleton of a working Ultraviolet Framework project. Adding it to your project will automatically pull in all of the required libraries, and it will also inject two code files into your project: a new Main.cs file (which will replace the one which already exists), and a file called Game.cs.

The Game.cs file contains an example implementation of the UltravioletApplication class; this is the starting point for all of your application's code. For example, the OnUpdating() method should contain your application's update logic, and the OnDrawing() method should be where you place your application's rendering logic.

At this point your project should run without any further modification. Press the F5 key to execute the program and you will be presented with an empty, cornflower blue window.

You now have a complete Ultraviolet Framework application. Enjoy!