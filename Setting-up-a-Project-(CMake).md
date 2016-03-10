This tries to be a shorter and easier version of http://urho3d.github.io/documentation/1.5/_using_library.html. 

### 1. Copying and Creation of Needed Files

1.1. Copy those files and folders from Urho

* `CMake/`
* `cmake_generic.bat` (or .sh for non windows)

1.2. Copy one or more of the other `cmake_*.bat` (Windows) or `cmake_*.sh` (Unix/Linux) files from Urho, depending on the build system you want to use. If you are for example using Codeblocks copy `cmake_codeblocks.bat` / `cmake_codeblocks.sh`.

1.3. Create a `bin` folder with a `CoreData` and a `Data` folder inside. You may want to copy both from Urho to get same basic materials.

1.4. Create a `CMakeLists.txt` and fill it with:

```
# Set project name
project (SampleProject)
# Define target name
set (TARGET_NAME SampleProject)

######################################

# Set minimum version
cmake_minimum_required (VERSION 2.8.6)
if (COMMAND cmake_policy)
    cmake_policy (SET CMP0003 NEW)
    if (CMAKE_VERSION VERSION_GREATER 2.8.12 OR CMAKE_VERSION VERSION_EQUAL 2.8.12)
        # INTERFACE_LINK_LIBRARIES defines the link interface
        cmake_policy (SET CMP0022 NEW)
    endif ()
    if (CMAKE_VERSION VERSION_GREATER 3.0.0 OR CMAKE_VERSION VERSION_EQUAL 3.0.0)
        # Disallow use of the LOCATION target property - therefore we set to OLD as
        # we still need it
        cmake_policy (SET CMP0026 OLD)
        # MACOSX_RPATH is enabled by default
        cmake_policy (SET CMP0042 NEW)
    endif ()
endif ()
# Set CMake modules search path
set (CMAKE_MODULE_PATH ${CMAKE_SOURCE_DIR}/CMake/Modules)
# Include Urho3D Cmake common module
include (Urho3D-CMake-common)
# Find Urho3D library
find_package (Urho3D REQUIRED)
include_directories (${URHO3D_INCLUDE_DIRS})
# Define source files
define_source_files ()
# Setup target with resource copying
setup_main_executable ()
```
Replace SampleProject with your project name.

1.5. Create source files. CMake needs at least one .cpp file to set the linker correctly.

Your folder could now look like:

![](http://vignette2.wikia.nocookie.net/urho3d/images/f/f1/Urho_new_project.JPG/revision/latest?cb=20151214012439)

### 2. Prepare Build

**Option 1:** use a terminal and use the CMake script to generate the project build files:

![](http://vignette1.wikia.nocookie.net/urho3d/images/c/c5/Urho_new_project_prepare.JPG/revision/latest?cb=20151214014143)

You have to use the same options you used to build Urho (unless unimportant ones like "URHO3D_SAMPLES").

**Option 2:** You can also use the CMake GUI:

![](http://vignette4.wikia.nocookie.net/urho3d/images/9/94/Urho_new_project_cmake_gui.JPG/revision/latest?cb=20151214014503)

Note for Mac OS X and C++11 users: There is an issue with the default STL not fully supporting C++11. You need to switch the STL to libc++ with `-stdlib=libc++` like
```
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11 -stdlib=libc++")
```

### 3. Build

Open the created project file and build it:

![](http://vignette1.wikia.nocookie.net/urho3d/images/6/6d/Urho_new_project_build.JPG/revision/latest?cb=20151214024441)