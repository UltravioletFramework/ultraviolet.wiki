Ultraviolet and its modules rely on a number of native dependencies which are detailed below. Version numbers reflect the most recent release of the Framework.

* __Ultraviolet.BASS__

  This implementation of the audio subsystem is a wrapper around `libbass` 2.4. Additional functionality is provided by a BASS plugin, `libbass_fx` 2.4. Both libraries are available through [Un4seen Developments](http://www.un4seen.com/).
  
* __Ultraviolet.FMOD__
  
  This implementation of the audio subsystem is a wrapper around `libfmod` 1.10.03, which is available from the [FMOD website](https://www.fmod.com/).

* __Ultraviolet.SDL2__

  This module implements a number of low-level platform services and is based on an Ultraviolet-specific fork of `libSDL2` 2.0.7 which contains some minor changes for compatibility with Xamarin platforms. The original library is available at the [SDL2 website](https://libsdl.org/), and the custom fork is available on [GitHub](https://github.com/tlgkccampbell/ultraviolet-sdl2).

* __Ultraviolet.FreeType2__

  This plugin provides support for vector fonts and complex script shaping. The core functionality is provided by `libfreetype2` 2.9, available at the [FreeType website](https://www.freetype.org/), and text shaping is provided by `libharfbuzz` 1.7.6, available at the [HarfBuzz website](https://www.freedesktop.org/wiki/Software/HarfBuzz/). FreeType2 has an additional dependency on `libpng` 1.6, which can be found on the [libpng homepage](http://www.libpng.org/pub/png/libpng.html).

* __Ultraviolet.ImGuiViewProvider__

  This plugin allows user interfaces to be constructed using the Dear ImGui library. The core functionality is provided by `libcimgui` 1.65.7, which is available on [GitHub](https://github.com/cimgui/cimgui).