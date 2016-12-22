## Overview

This sample demonstrates how to use Ultraviolet's audio subsystem to load and play streaming music files in `.mp3` or `.ogg` format.

## Loading Music

Loading music files follows the same pattern as all of the content we've loaded in previous samples. We start by creating a directory under `Content`, in this case called `Songs`, and adding our music file to our project at this location. The music file used by this sample project is `Deep Haze.ogg`, made available under a Creative Commons license by Kevin MacLeod (http://incompetech.com/).

Once we've added our music file to our project, we can create an asset library class:

```csharp
public static class GlobalSongID
{
    public static readonly AssetID DeepHaze;
}
```

And add the content to our global manifest:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<ContentManifest Name="Global">
  <!-- ... -->
  <ContentGroup Name="Songs" Directory="Songs" Type="TwistedLogik.Ultraviolet.Audio.Song">
    <Asset Name="DeepHaze">Deep Haze</Asset>
  </ContentGroup>
</ContentManifest>
```

And populate our new asset library from the manifest:

```csharp
private void LoadContentManifests()
{
    // ...
    uvContent.Manifests["Global"]["Songs"].PopulateAssetLibrary(typeof(GlobalSongID));
    // ...
}
```

## Playing the Song

Music resources are represented by the `Song` class found in `TwistedLogik.Ultraviolet.Audio`. In order to _play_ music, though, you need an instance of the `SongPlayer` class. A `SongPlayer` is somewhat analogous to the `SpriteAnimationController` class we saw in [[Sample 5|Rendering Sprites]]: it encapsulates the playback state of a song and exposes functionality allowing us to manipulate that state.

We'll load our `Song` and create an instance of `SongPlayer` in `OnLoadingContent()`, as usual.

```csharp
protected override void OnLoadingContent()
{
    // ...

    this.song       = this.content.Load<Song>(GlobalSongID.DeepHaze);
    this.songPlayer = SongPlayer.Create();

    // ...
}

// ...

private Song song;
private SongPlayer songPlayer;
```

The `SongPlayer` class provides `Play()`, `Stop()`, `Pause()`, and `Resume()` methods for controlling the song's playback state. You can also use it to adjust pitch, pan, and volume, and to query for properties like the current playback position or the length of the song being played. For the purposes of this sample, we'll go ahead and tell the player to play the song immediately after loading it.

```csharp
protected override void OnLoadingContent()
{
    // ...

    this.song       = this.content.Load<Song>(GlobalSongID.DeepHaze);
    this.songPlayer = SongPlayer.Create();
    this.songPlayer.Play(this.song);

    // ...
}
```

We'll also need to call `Update()` on our player every frame to ensure that any time-dependent playback effects are correctly updated.

```csharp
protected override void OnUpdating(UltravioletTime time)
{
    songPlayer.Update(time);

    // ...
}
```

## Result

When run, the sample program will play music through the system's default audio device. The song will play once, then stop. Basic attribution and playback information is rendered to the screen using techniques described in previous sample projects.

![Figure 1](http://wiki.ultraviolet.tl/images/Sample7_Figure1.jpg)