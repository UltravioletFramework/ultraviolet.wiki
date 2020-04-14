The latest version of Ultraviolet is provided as a set of .NET Standard 2.1 libraries which are compatible with .NET Core 3.1 running on the Windows, Linux, and macOS platforms. As a prerequisite to the steps below, make sure that you have the [.NET Core 3.1 SDK](https://dotnet.microsoft.com/download) installed on your system.

## Installing the `dotnet new` Templates

Ultraviolet provides `dotnet new` templates for easily creating new projects. You can install these templates from NuGet using the `dotnet` command line tool:

`dotnet new -i Ultraviolet.Templates`

## Creating and Running a New Project

Once the templates are installed, creating a new project is simple. Run the following command:

`dotnet new uvgame -n MyProjectName --developer "My Developer Name" --application "My Application Name"`

This will generate the project structure in the `MyProjectName` directory. Two projects are created: a shared project which contains your game's code, and a .NET Core 3.1 project which can be compiled into an executable. Additional projects can be created which use the same shared code in order to support additional platforms, such as Android.

To run the project, make sure you're in the `MyProjectName` directory which you created earlier and run the following command:

`dotnet run --project MyProjectName.NETCore3\MyProjectName.NETCore3.csproj`

This will run the `MyProjectName.NETCore3` project, which should display an Ultraviolet window.
