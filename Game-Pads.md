## Overview

This sample provides an overview of the functionality exposed by the `GamePadDevice` class, which represents input devices such as an Xbox 360 controller.

## Retrieving the Game Pads

Like all input devices, game pads can be accessed through the Ultraviolet input subsystem, `IUltravioletInput`. Multiple game pads can be connected at one time. Each game pad is associated with a particular player; to retrieve a particular game pad, you must pass the (zero-indexed) player index of the corresponding player to the `GetGamePadForPlayer()` method.

```csharp
var gamePad0 = uv.GetInput().GetGamePadForPlayer(0); // Player 1
var gamePad2 = uv.GetInput().GetGamePadForPlayer(2); // Player 3
```

This method will return `null` if no game pad is currently connected for the specified player.

You can also hook the `GamePadConnected` and `GamePadDisconnected` events to receive notifications when a game pad is connected or disconnected.

```csharp
uv.GetInput().GamePadConnected += OnGamePadConnected;
uv.GetInput().GamePadDisconnected += OnGamePadDisconnected;

// ...

private void OnGamePadConnected(GamePadDevice device, Int32 playerIndex)
{
    // TODO
}

private void OnGamePadDisconnected(GamePadDevice device, Int32 playerIndex)
{
    // TODO
}
```

## Buttons

Like other input devices, game pads define a collection of "buttons" with Boolean states of _Up_ and _Down_.

These buttons are:

* A
* B
* X
* Y
* Back
* Start
* Left Shoulder
* Right Shoulder
* Left Joystick 
* Right Joystick
* Guide

To query the states of these buttons, use the `IsUp()`, `IsDown()`, `IsPressed()` and `IsUnpressed()` methods on `GamePadDevice`.

## Axes

In addition to its buttons, a game pad also defines a set of _axes_ which have normalized values from -1.0 to +1.0. The values of these axes are exposed as properties on the `GamePadDevice` class.

These axes are:

* Left Trigger
* Right Trigger
* Left Joystick (X)
* Left Joystick (Y)
* Right Joystick (X)
* Right Joystick (X)

The _Left Joystick_ and _Right Joystick_ axes can also be accessed as 2-vectors using the `LeftJoystickVector` and `RightJoystickVector` properties on `GamePadDevice`.

## Result

This application displays the current state of up to four connected game pads.

![Figure 1](http://wiki.ultraviolet.tl/images/Sample11_Figure1.png)