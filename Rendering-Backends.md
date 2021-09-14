* Skia
  * Flutter
  * Compose Multiplatform
  * Fast performance, cross platform
  * Provides text and path rendering
* OpenGL
  * [Sublime Text](https://www.sublimetext.com/blog/articles/hardware-accelerated-rendering)
    * They considered Skia but decided not to use it
  * Blender
  * [ImGui](https://raw.githubusercontent.com/wiki/ocornut/imgui/web/v167/v167-misc.png) (one backend)
  * Offers more performance and control
    * Also 3D support
  * Low-level, doesn't provide text or path rendering
    * Advanced features (text shaping etc) may require additional libraries
    * Could render to canvas, then feed that to OpenGL
  * But maybe difficulty is overrated for simple cases?
    * Casey Muratori's [conversation with Microsoft](https://twitter.com/cmuratori/status/1405343441651859456) on [terminal emulation](https://twitter.com/cmuratori/status/1411437902802808832?lang=en)
* WebGPU
  * Not restricted to web, has [native](https://github.com/gfx-rs/wgpu-native) [libraries](https://dawn.googlesource.com/dawn)
  * Successor to OpenGL as a cross-platform graphics API
    * Currently implemented on top of Vulkan/Metal/DirectX etc
    * All major browser vendors on board
    * Google and Mozilla providing native libraries with C APIs
  * Similar advantages / disadvantages as OpenGL, just more forward looking

### Is it necessary to choose?

Obviously, included widgets will need to access to some set of drawing primitives (DrawText/Rect/Path etc).  But is it necessary for these to be fixed instead of extensible?  It seems like the Canvas object could be an interface type that the user could replace, making it easy to port to other rendering backends in the future without modifying the internals (and certain specialized widgets, like a 3D map, could require backends with extra capabilities).
