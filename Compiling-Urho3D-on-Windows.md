# Compiling Urho3D on Windows

[Under Construction]

This is a quickstart and step by step version of http://urho3d.github.io/documentation/1.5/_building.html.  
Sometimes there are alternative methods to do something, those are marked with "Option 1: ... Option 2: ...".

### 1. Get the Urho3D Source

Option 1: Get the latest stable or one of the snapshots from https://sourceforge.net/projects/urho3d/files/Urho3D/.

Option 2: Get the newest source code as a ZIP from https://github.com/urho3d/Urho3D or directly via Git from https://github.com/urho3d/Urho3D.git.

### 2. Get CMake and Open Project

Get https://cmake.org/download/.  
Extract Urho3D if it's in an archive.

Option 1: Start "CMake GUI" and open the Urho3D folder and enter a build folder (where the CMake output goes) like this:

[IMAGE]

Option 2: Use CMake from a terminal to generate project files like this:

[IMAGE]

### 3. Open the Urho3D project files and build.

...
[IMAGES]

### 4. Create a new system variable "URHO3D_HOME"

[IMAGE]
...