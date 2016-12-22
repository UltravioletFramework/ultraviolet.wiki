## Overview

This sample demonstrates how to use Ultraviolet's audio subsystem to load and play sound effect files in `.wav` format.

## Loading Sound Effects

We follow the same pattern as always, creating a directory called `SoundEffects` under `Content` and adding our sample asset, `grenade.wav`.

Our new asset library is `GlobalSoundEffectID`:

```csharp
public static class GlobalSoundEffectID
{
    public static readonly AssetID Explosion;
}
```

We update our manifest accordingly:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<ContentManifest Name="Global">
  <!-- additional content here -->
  <ContentGroup Name="SoundEffects" Directory="SoundEffects" Type="TwistedLogik.Ultraviolet.Audio.SoundEffect">
    <Asset Name="Explosion">grenade</Asset>
  </ContentGroup>
</ContentManifest>
```

And we populate our new asset library from the manifest:

```csharp
private void LoadContentManifests()
{
    // ...
    uvContent.Manifests["Global"]["SoundEffects"].PopulateAssetLibrary(typeof(GlobalSoundEffectID));
    // ...
}
```

## Playing the Sound Effect

Playing sound effects is very similar to playing music. The sound effect resource itself is represented by an instance of the `SoundEffect` class, while the `SoundEffectPlayer` class is responsible for managing playback of the sound effect. However, while music is streamed from disk, sound effects are loaded entirely into memory. This makes them most suitable for short effects that are played many times.

In this sample, we'll create multiple instances of `SoundEffectPlayer` to demonstrate simultaneous sound playback on multiple channels. 

```csharp
protected override void OnLoadingContent()
{
    // ....

    for (int i = 0; i < this.soundEffectPlayers.Length; i++)
    {
        this.soundEffectPlayers[i] = SoundEffectPlayer.Create();
    }
    this.soundEffect = this.content.Load<SoundEffect>(GlobalSoundEffectID.Explosion);
  
    // ...
}

// ...

private SoundEffect soundEffect;
private readonly SoundEffectPlayer[] soundEffectPlayers = new SoundEffectPlayer[8];
```

We don't want to just play the sound effects right away, like we did with music; instead, we'll give the user some control over it by updating `OnUpdating()` to respond to keyboard input. We also need to be sure that we call `Update()` on our `SoundEffectPlayer` instances every frame, just like we did with `SongPlayer`.

```csharp
protected override void OnUpdating(UltravioletTime time)
{
    foreach (var soundEffectPlayer in soundEffectPlayers)
        soundEffectPlayer.Update(time);

    var keyboard = Ultraviolet.GetInput().GetKeyboard();

    if (keyboard.IsKeyPressed(Key.D1))
        soundEffectPlayers[0].Play(soundEffect);
    if (keyboard.IsKeyPressed(Key.D2))
        soundEffectPlayers[1].Play(soundEffect);
    if (keyboard.IsKeyPressed(Key.D3))
        soundEffectPlayers[2].Play(soundEffect);
    if (keyboard.IsKeyPressed(Key.D4))
        soundEffectPlayers[3].Play(soundEffect);
    if (keyboard.IsKeyPressed(Key.D5))
        soundEffectPlayers[4].Play(soundEffect);
    if (keyboard.IsKeyPressed(Key.D6))
        soundEffectPlayers[5].Play(soundEffect);
    if (keyboard.IsKeyPressed(Key.D7))
        soundEffectPlayers[6].Play(soundEffect);
    if (keyboard.IsKeyPressed(Key.D8))
        soundEffectPlayers[7].Play(soundEffect);

    // ...
}
```

## Result

The resulting application will play an explosion sound effect on different sound channels when number keys 1-8 are pressed by the user. Basic attribution information is rendered to the screen using techniques described in previous sample projects.

![Figure 1](http://wiki.ultraviolet.tl/images/Sample8_Figure1.jpg)