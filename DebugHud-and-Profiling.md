> Profiling is a form of dynamic program analysis that measures, for example, the space (memory) or time complexity of a program, the usage of particular instructions, or the frequency and duration of function calls.  
> https://en.wikipedia.org/wiki/Profiling_%28computer_programming%29

Urho3D has an inbuilt facility for profiling and displaying the measured times. The display facility is called DebugHud.

![](http://i.imgur.com/13C2dgo.jpg)

## Using the profiler
```C++
#include <Urho3D/Core/Profiler.h>
...
URHO3D_PROFILE(CustomImageCopy);
```
The text entered into the macro is directly displayed in the profiler output. Here this "CustomImageCopy" takes on average 1.48 milliseconds. The `URHO3D_PROFILE(CustomImageCopy);` stands at the top of a function and measures how long this function takes.  
The profiler is hierarchical. Measured functions inside measured function appear indented in the DebugHud.

The Urho samples have bound the DebugHud in two different modes to F2 and F3.

## Using the DebugHud
```C++
#include <Urho3D/Engine/DebugHud.h>
...
// in a setup function (typically Start())
XMLFile* style = cache->GetResource<XMLFile>("UI/DefaultStyle.xml");
DebugHud* debugHud=engine_->CreateDebugHud();
debugHud->SetDefaultStyle(style);
...
// setting/toggling the DebugHud, for example on a key press
DebugHud* debugHud = GetSubsystem<DebugHud>();
if (debugHud->GetMode() != DEBUGHUD_SHOW_ALL)  // if not in SHOW_ALL mode
    debugHud->SetMode(DEBUGHUD_SHOW_ALL);      // set it to DEBUGHUD_SHOW_ALL
else
    debugHud->SetMode(DEBUGHUD_SHOW_NONE);     // else hide the DebugHud
```
The available modes are defined in `Urho3D/Engine/DebugHud.h` as:
```C++
static const unsigned DEBUGHUD_SHOW_NONE = 0x0;
static const unsigned DEBUGHUD_SHOW_STATS = 0x1;
static const unsigned DEBUGHUD_SHOW_MODE = 0x2;
static const unsigned DEBUGHUD_SHOW_PROFILER = 0x4;
static const unsigned DEBUGHUD_SHOW_MEMORY = 0x8;
static const unsigned DEBUGHUD_SHOW_ALL = 0x7;
static const unsigned DEBUGHUD_SHOW_ALL_MEMORY = 0xB;
```
As the numbering suggests, these modes can be combined. For example the defined ALL displays STATS, MODE and PROFILER, a 3 would show STATS and MODE.

## The modes

### DEBUGHUD_SHOW_STATS

![](http://i.imgur.com/AkBg4Md.jpg)

### DEBUGHUD_SHOW_MODE

![](http://i.imgur.com/ytHt652.jpg)

### DEBUGHUD_SHOW_PROFILER

![](http://i.imgur.com/L221OOt.jpg)

### DEBUGHUD_SHOW_MEMORY

![](http://i.imgur.com/UUk3OOW.jpg)

### DEBUGHUD_SHOW_ALL

![](http://i.imgur.com/13C2dgo.jpg)

### DEBUGHUD_SHOW_ALL_MEMORY

![](http://i.imgur.com/IoPbRKP.jpg)
