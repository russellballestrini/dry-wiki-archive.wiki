Urho3D (http://urho3d.googlecode.com) is a lightweight, cross-platform rendering and game engine implemented in C++ and released under the MIT license. It utilizes either Direct3D9 or OpenGL for rendering (Shader Model 2 or OpenGL 2.0 required as minimum.)

## Features:
* Direct3D9 or OpenGL rendering (Shader Model 2, OpenGL 2.0 or OpenGL ES 2.0 required as minimum)
* HLSL or GLSL shaders + optional offline compilation of HLSL code
* Configurable rendering pipeline. Default implementations for forward, light pre-pass and deferred rendering
* Component based scene model
* Skeletal (with hardware skinning), vertex morph and node animation
* Automatic instancing on SM3 capable hardware
* Point, spot and directional lights
* Shadow mapping for all light types; cascaded shadow maps for directional lights
* Particle rendering
* Geomipmapped terrain
* Static and skinned decals
* Auxiliary view rendering (reflections etc.)
* Geometry, material & animation LOD
* Software rasterized occlusion culling
* Post-processing
* Task-based multithreading
* Hierarchical performance profiler
* Scene and object load/save in binary and XML format
* Keyboard, mouse, joystick and touch input (if available)
* Cross-platform support using SDL 2.0 (currently runs on Windows, Linux, Mac OS X, Android, iOS, and Raspberry Piv1.3)
* Physics using Bullet
* Scripting using AngelScript
* Alternative script interface using Luav1.3 or LuaJITnew (on Windows, Linux, Mac OS X, Android, and Raspberry Pi)
* Networking using kNet + possibility to make HTTP requestsv1.3
* Pathfinding using Recast/Detourv1.23
* Image loading using stb_image + DDS / KTX / PVR compressed texture support
* 2D and "3D" audio playback, Ogg Vorbis support using stb_vorbis + WAV format support
* TrueType font rendering using FreeType, AngelCode bitmap fonts are also supported
* Unicode string support
* Inbuilt UI system
* Scene editor and UI-layout editor implemented in script with undo & redo capabilities
* Model/scene/animation/material import from formats supported by Open Asset Import Library
* Alternative model/animation import from OGRE mesh.xml and skeleton.xml files
* Supported build tools and IDEs: Visual Studio, Xcode, Eclipse, GCC, LLVM/Clang, MinGW
* Supports both 32-bit and 64-bitv1.3 build
* Build as single external libraryv1.3 (can be linked against statically or dynamically)

***
## Getting started

For getting started, see:

* [Building Urho3D](wiki/Building-Urho3D)
* Running Urho3D player application 
* Using Urho3D as external library 
* Examples 
* Overall structure 
* Conventions 
* Editor instructions 

For further reference, see:

* Container types 
* Object types and factories 
* Subsystems 
* Events 
* Engine initialization and main loop 
* Scene model 
* Resources 
* Scripting 
* Lua scripting 
* Rendering 
* Input 
* Audio 
* Physics 
* Navigation 
* User interface 
* Serialization 
* Networking 
* Multithreading 
* Tools 
* Unicode support 
* Custom file formats 
* Coding conventions 
* Scripting API _(generated)_
* Lua Scripting API _(generated)_

For credits, copyright and licensing information, see Credits & License.

For release history and major changes, see History. 