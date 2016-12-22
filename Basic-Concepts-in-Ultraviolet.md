This page outlines some of the high-level concepts and abstractions found in the Ultraviolet Framework.

## The Ultraviolet Context

An Ultraviolet context represents a particular instance of the Ultraviolet Framework and all of its [subsystems](#Ultraviolet Subsystems).

Only one Ultraviolet context may exist in a process at any given time. However, it is possible to create a context, destroy it, and then create a second context. Doing so will invalidate any existing resources associated with the original context; attempting to use a resource after its context has been destroyed will result in undefined behavior.

The underlying application which creates and manages the Ultraviolet context is called the Ultraviolet host.

### Multithreading

The Ultraviolet context is explicitly not thread safe; its members should never be called from threads other than the one which instantiated the context, with the exception of the `QueueWorkItem()` and `QueueWorkItemAndWait()` methods. Calling these methods will place a task on a queue to be executed at the beginning of the next iteration of the game loop. This allows background threads to safely interact with the context by marshaling calls onto the main thread.

Some operations, such as content loading, may take place on background threads. Such threads should not be created directly, as they need to coordinate their lifespans with the Ultraviolet context.  Instead, use the `SpawnTask()` method on the context to create a new Task object.  Ultraviolet will not allow the current context to be destroyed until all outstanding tasks have completed or been canceled. Additionally, it will provide spawned tasks with a cancellation token that it will use to gracefully terminate any running tasks when the application exits.

## Ultraviolet Subsystems

Ultraviolet exposes most of its functionality through a number of independent subsystems.  These subsystems can be accessed by calling the associated method on the Ultraviolet context.

* **The platform interop subsystem**
  
  Allows interaction with the underlying platform and operating system. Accessed via `GetPlatform()`.

* **The content management subsystem**
  
  Provides a means to load content files such as textures, shaders, and music. Accessed via `GetContent()`.

* **The graphics subsystem**
  
  Provides access to the graphics device and allows for 2D and 3D rendering. Accessed via `GetGraphics()`. 

* **The audio subsystem**
  
  Allows the application to play music and sound effects. Accessed via `GetAudio()`.

* **The input subsystem**
  
  Exposes the system's input devices, such as keyboards, mice, and gamepads. Accessed via `GetInput()`. 

* **The interface subsystem**
  
  Provides state management and interface layout functionality. Accessed via `GetUI()`.

## Ultraviolet Resources

An Ultraviolet resource is any object which derives from the `UltravioletResource` class.These objects ultimately represent unmanaged resources such as textures, shaders, and geometry buffers.

Every instance of an Ultraviolet resource is associated with a particular Ultraviolet context. Resources may not be shared between contexts; attempting to do so produces undefined behavior. Wherever possible, Ultraviolet resources should be disposed prior to disposing their associated context, in order to ensure that the unmanaged resources which they encapsulate are correctly destroyed.

### Creation

Ultraviolet resources are not instantiated using the `new` operator. Instead, Ultraviolet implementations register factory methods with the Ultraviolet context which can be used to create resource instances. These factory methods can be retrieved by calling one of the `GetFactoryMethod()` methods on the `UltravioletContext` class. However, most resource classes support the following shortcut syntax:

```csharp
var instance = FooResource.Create();
```

Where `Create()` is a static method on the `FooResource` class. Calling `Create()` will retrieve the currently active Ultraviolet context, find the appropriate factory method for the type in question, and invoke that method to produce a new object instance.

### Multithreading

Certain restrictions apply to the use of Ultraviolet resources in a multithreaded context. In most cases, Ultraviolet resources should only be used from the main Ultraviolet thread (where the Ultraviolet context was instantiated).  

Conforming Ultraviolet implementations guarantee that the following operations are valid when performed on an Ultraviolet resource in a thread other than the main Ultraviolet thread:

* Creating the resource
* Disposing of the resource
* Accessing any of the resources' properties
* Accessing any other members which are explicitly documented as safe to call from background threads
* Other operations may be valid when performed in a background thread, but this is implementation-specific behavior.
